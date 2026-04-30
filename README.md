# Proxmox Multi-Tenant VXLAN/EVPN/BGP Reference

A reference template for a multi-tenant lab on a 3-node Proxmox cluster using VXLAN data plane, EVPN control plane (FRR/BGP). Each tenant gets a fully isolated L2 bridge with all 4094 VLANs available.

---

## Architecture

```text
-------------------------------------------------------------------
|                    Proxmox Cluster (3 nodes)                    |
|                                                                 |
|  ---------------------------  ---------------------------       |
|  |  vxnet1 (VNI 10010)     |  |  vxnet2 (VNI 10020)     |       |
|  |  bridge-vids 2-4094     |  |  bridge-vids 2-4094     |       |
|  |  └---- Tenant-1 VMs     |  |  └---- Tenant-2 VMs     |       |
|  ---------------------------  ---------------------------       |
|                                                                 |
|           BGP EVPN Control Plane (FRR, iBGP AS 65000)           |
|           Underlay: VLAN (10.20.0.0/24)                         |
-------------------------------------------------------------------
```

### Key Design Decisions

- **VXLAN data plane** - tenant bridges are stretched across nodes via VXLAN tunnels.
- **EVPN BGP control plane** - FRR replaces flood-and-learn. MAC/IP reachability is distributed via BGP Type-2/3 routes. No static remote IPs, no multicast required.
- **No SDN subnets** - Proxmox SDN zones are not used for IP management. Each tenant deploys their own virtual router VM to handle DHCP, routing, and firewall.
- **VM NIC in trunk mode** - VMs attach to tenant bridges with no VLAN tag set on the host side, so the guest OS receives raw 802.1q frames and can create VLAN sub-interfaces (eth0.10, eth0.20, etc.) freely.

---

## IP / VNI Addressing Scheme

Adjust these ranges to fit your environment. Keep them consistent across all nodes.

| Parameter       | Node 1        | Node 2        | Node 3        |
| --------------- | ------------- | ------------- | ------------- |
| Management IP   | 10.7.0.11/24  | 10.7.0.12/24  | 10.7.0.13/24  |
| Ceph Public IP  | 10.10.0.11/24 | 10.10.0.12/24 | 10.10.0.13/24 |
| Ceph Cluster IP | 10.20.0.11/24 | 10.20.0.12/24 | 10.20.0.13/24 |
| VXLAN underlay  | vmbr1.20      | vmbr1.20      | vmbr1.20      |
| BGP AS          | 65000         | 65000         | 65000         |
| BGP Router-ID   | 10.20.0.11    | 10.20.0.12    | 10.20.0.13    |

| Parameter     | Tenant 1      | Tenant 2      | Tenant N      |
| ------------- | ------------- | ------------- | ------------- |
| L2VNI         | 10010         | 10020         | 100N0         |
| L3VNI         | 10001         | 20001         | N0001         |
| VRF name      | vrf-t1        | vrf-t2        | vrf-tN        |
| VRF table     | 100           | 200           | N00           |
| Route-target  | 65000:10001   | 65000:20001   | 65000:N0001   |
| RD (per node) | <node-ip>:100 | <node-ip>:200 | <node-ip>:N00 |

> **Rule:** L3VNI must not collide with any L2VNI and must be identical on all nodes for the same tenant.

---

## MTU Stack

VXLAN adds 50 bytes of overhead over the physical MTU. Set MTU consistently at every layer or you will get silent fragmentation.

```
Physical NICs (eth1g, eth25g)    9000
  vmbr0, vmbr1 bridges           9000
    vmbr1.20 underlay VLAN       9000
      vxlan_* interfaces         8950   <-- physical (9000) - VXLAN overhead (50)
        vxnet* bridges            8950
          Guest vRouter NICs      8950
            Guest VM/CT NICs      8950
              VLAN sub-ifaces     8946   <-- 8950 - 802.1q tag (4)
```

---

## Step 1 - Physical Network Interfaces

Configure `/etc/network/interfaces` on **each node**. Only the IP addresses change per node.

```
# Loopback
auto lo
iface lo inet loopback

# 1Gb NIC - Management
auto eth1g
iface eth1g inet manual
        mtu 9000

auto vmbr0
iface vmbr0 inet manual
        bridge-ports eth1g
        bridge-stp off
        bridge-fd 0
        bridge-vlan-aware yes
        bridge-vids 7
        bridge-pvid 4094
        mtu 9000
        post-up bridge vlan del dev vmbr0 vid 1 self || true
        post-up bridge vlan add dev vmbr0 vid 4094 pvid untagged self || true

# Management VLAN 7
auto vmbr0.7
iface vmbr0.7 inet static
        address 10.7.0.11/24          # change per node: .11 .12 .13
        gateway 10.7.0.1
        mtu 1500

# 2.5Gb NIC - Storage/Cluster/VXLAN underlay
auto eth25g
iface eth25g inet manual
        mtu 9000

auto vmbr1
iface vmbr1 inet manual
        bridge-ports eth25g
        bridge-stp off
        bridge-fd 0
        bridge-vlan-aware yes
        bridge-vids 10 12 20
        bridge-pvid 4094
        mtu 9000
        post-up bridge vlan del dev vmbr1 vid 1 self || true
        post-up bridge vlan add dev vmbr1 vid 4094 pvid untagged self || true

# Ceph Public - VLAN 10
auto vmbr1.10
iface vmbr1.10 inet static
        address 10.10.0.11/24         # change per node
        mtu 9000

# Ceph Cluster + VXLAN underlay - VLAN 20
auto vmbr1.20
iface vmbr1.20 inet static
        address 10.20.0.11/24         # change per node
        mtu 9000
```

---

## Step 2 - SDN Interfaces (VXLAN + VRF + Bridges)

Create `/etc/network/interfaces.d/sdn` on **each node**. Only `vxlan-local-tunnelip` changes per node.

> **Warning:** If you use the Proxmox SDN UI and click Apply, it will regenerate this file. Either manage it manually or ensure your SDN zone config in the UI matches exactly.

```
# ---- VRF instances ----

auto vrf-t1
iface vrf-t1
        vrf-table 100

auto vrf-t2
iface vrf-t2
        vrf-table 200

# ---- L3VNI VXLAN interfaces (one per tenant/VRF) ----

auto vxlan-l3-t1
iface vxlan-l3-t1
        vxlan-id 10001
        vxlan-local-tunnelip 10.20.0.11    # change per node
        vxlan-learning off
        vxlan-port 4789
        mtu 8950

auto vxlan-l3-t2
iface vxlan-l3-t2
        vxlan-id 20001
        vxlan-local-tunnelip 10.20.0.11    # change per node
        vxlan-learning off
        vxlan-port 4789
        mtu 8950

# ---- L3VNI bridges (enslaved to VRF, no VMs attach here) ----

auto brl3-t1
iface brl3-t1
        bridge_ports vxlan-l3-t1
        bridge_stp off
        bridge_fd 0
        mtu 8950
        vrf vrf-t1

auto brl3-t2
iface brl3-t2
        bridge_ports vxlan-l3-t2
        bridge_stp off
        bridge_fd 0
        mtu 8950
        vrf vrf-t2

# ---- L2VNI VXLAN interfaces (one per tenant) ----

auto vxlan_vxnet1
iface vxlan_vxnet1
        vxlan-id 10010
        vxlan-local-tunnelip 10.20.0.11    # change per node
        vxlan-learning off
        vxlan-port 4789
        mtu 8950

auto vxlan_vxnet2
iface vxlan_vxnet2
        vxlan-id 10020
        vxlan-local-tunnelip 10.20.0.11    # change per node
        vxlan-learning off
        vxlan-port 4789
        mtu 8950

# ---- L2 tenant bridges (VMs attach here) ----
# No tag= on VM NICs - bridge is trunk, VMs handle their own VLANs

auto vxnet1
iface vxnet1
        bridge_ports vxlan_vxnet1
        bridge_stp off
        bridge_fd 0
        bridge-vlan-aware yes
        bridge-vids 2-4094
        mtu 8950
        alias Tenant-1

auto vxnet2
iface vxnet2
        bridge_ports vxlan_vxnet2
        bridge_stp off
        bridge_fd 0
        bridge-vlan-aware yes
        bridge-vids 2-4094
        mtu 8950
        alias Tenant-2
```

Apply on all nodes:

```bash
ifreload -a

# Verify VRFs and bridges came up
ip vrf show
ip link show master vrf-t1
ip link show master vrf-t2
ip link show type vxlan
```

---

## Step 3 - Install FRR (Skip if Running proxmox9)

Run on **all nodes**:

```bash
curl -s https://deb.frrouting.org/frr/keys.gpg \
  | tee /usr/share/keyrings/frrouting.gpg > /dev/null

echo "deb [signed-by=/usr/share/keyrings/frrouting.gpg] \
  https://deb.frrouting.org/frr $(lsb_release -s -c) frr-stable" \
  > /etc/apt/sources.list.d/frr.list

apt update && apt install -y frr frr-pythontools

sed -i 's/bgpd=no/bgpd=yes/' /etc/frr/daemons
sed -i 's/zebra=no/zebra=yes/' /etc/frr/daemons

systemctl enable --now frr
```

---

## Step 4 - FRR Configuration

Write `/etc/frr/frr.conf` on each node. The structure is identical - only `router-id`, `neighbor` IPs, and `rd` values change per node.

### Node 1 (`10.20.0.11`) - `/etc/frr/frr.conf`

```
frr version 9.1
frr defaults traditional
hostname node1
log syslog informational
service integrated-vtysh-config

! ---- VRF L3VNI binding ----
vrf vrf-t1
 vni 10001
!
vrf vrf-t2
 vni 20001
!

! ---- Global BGP - EVPN control plane ----
router bgp 65000
  bgp router-id 10.20.0.11
  bgp log-neighbor-changes
  no bgp default ipv4-unicast

  neighbor 10.20.0.12 remote-as 65000
  neighbor 10.20.0.12 description node2
  neighbor 10.20.0.12 update-source vmbr1.20

  neighbor 10.20.0.13 remote-as 65000
  neighbor 10.20.0.13 description node3
  neighbor 10.20.0.13 update-source vmbr1.20

  address-family l2vpn evpn
    neighbor 10.20.0.12 activate
    neighbor 10.20.0.13 activate
    advertise-all-vni
    advertise-svi-ip
  exit-address-family
!

! ---- VRF BGP instance - Tenant 1 ----
router bgp 65000 vrf vrf-t1
  bgp router-id 10.20.0.11
  address-family l2vpn evpn
    advertise ipv4 unicast
    rd 10.20.0.11:100
    route-target import 65000:10001
    route-target export 65000:10001
  exit-address-family
!

! ---- VRF BGP instance - Tenant 2 ----
router bgp 65000 vrf vrf-t2
  bgp router-id 10.20.0.11
  address-family l2vpn evpn
    advertise ipv4 unicast
    rd 10.20.0.11:200
    route-target import 65000:20001
    route-target export 65000:20001
  exit-address-family
!
```

### Node 2 (`10.20.0.12`) - changes from Node 1

```
hostname node2
! BGP router-id and update-source
bgp router-id 10.20.0.12
! Neighbors point to .11 and .13
neighbor 10.20.0.11 ...
neighbor 10.20.0.13 ...
! RD per VRF
rd 10.20.0.12:100    (vrf-t1)
rd 10.20.0.12:200    (vrf-t2)
! route-targets stay the same - must match all nodes
```

### Node 3 (`10.20.0.13`) - changes from Node 1

```
hostname node3
bgp router-id 10.20.0.13
neighbor 10.20.0.11 ...
neighbor 10.20.0.12 ...
rd 10.20.0.13:100    (vrf-t1)
rd 10.20.0.13:200    (vrf-t2)
```

Reload FRR after writing config:

```bash
systemctl restart frr
# or reload without dropping sessions:
vtysh -c "write memory"
```

---

## Step 5 - Verification

### BGP session state

```bash
vtysh -c "show bgp summary"
# All neighbors: state = Established, PfxRcd > 0
```

### VNI table - L2 and L3 VNIs per tenant

```bash
vtysh -c "show bgp l2vpn evpn vni"
# Expected:
# VNI   Type  RD                  Import RT     Export RT     Tenant VRF
# 10010 L2    10.20.0.11:10010    65000:10010   65000:10010   vrf-t1
# 10020 L2    10.20.0.11:10020    65000:10020   65000:10020   vrf-t2
# 10001 L3    10.20.0.11:100      65000:10001   65000:10001   vrf-t1
# 20001 L3    10.20.0.11:200      65000:20001   65000:20001   vrf-t2
```

### VRF binding in zebra

```bash
vtysh -c "show vrf vni"
# VRF     VNI    VxLAN IF       L3-SVI
# vrf-t1  10001  vxlan-l3-t1   brl3-t1
# vrf-t2  20001  vxlan-l3-t2   brl3-t2
```

### EVPN routes

```bash
vtysh -c "show bgp l2vpn evpn route"
# Type-3 = VTEP announcements (one per node per VNI)
# Type-2 = MAC/IP routes (appear once VMs are running)

vtysh -c "show bgp vrf vrf-t1 l2vpn evpn route"
vtysh -c "show bgp vrf vrf-t2 l2vpn evpn route"
```

### Kernel FDB - remote MACs installed by BGP

```bash
bridge fdb show dev vxlan_vxnet1 | grep -v "00:00:00:00:00:00"
# Remote MACs show dst = remote VTEP IP
```

### Per-VRF routing tables

```bash
ip route show vrf vrf-t1
ip route show vrf vrf-t2

# Execute commands inside a VRF
ip vrf exec vrf-t1 ping <tenant-1-vm-ip>
ip vrf exec vrf-t2 ping <tenant-2-vm-ip>
```

### VTEP reachability

```bash
vtysh -c "show evpn vtep"
```

### MTU sanity check (run between VMs on different nodes)

```bash
# Inside a VM - payload 8900 + 28 byte ICMP/IP header = 8928 < 8950 MTU
ping -M do -s 8900 <vm-on-other-node-ip>
```

---

## Adding a Tenant

1. Pick a new L2VNI, L3VNI, VRF table, and route-target following the numbering scheme above.
2. Add VRF, VXLAN, and bridge stanzas to `/etc/network/interfaces.d/sdn` on all nodes.
3. Add `vrf vrf-tN` + `vni` stanza to `/etc/frr/frr.conf` on all nodes.
4. Add `router bgp 65000 vrf vrf-tN` stanza on all nodes.
5. Run `ifreload -a` and `vtysh -c "write memory"` on all nodes.
6. No BGP sessions need to restart - the new VNI is advertised automatically via `advertise-all-vni`.

---

## Adding a Node

1. Configure physical interfaces and SDN file identically to existing nodes (update IPs).
2. Install and configure FRR - add BGP neighbors to all existing nodes pointing at the new node, and add existing nodes as neighbors in the new node's config.
3. The new node's VNIs self-advertise via BGP and existing nodes learn its VTEPs automatically. No changes needed to existing VM configs.

---

## VM Deployment

VMs must be QEMU (not LXC) to create VLAN sub-interfaces inside. Attach to the tenant bridge with **no tag** - the bridge handles trunking, the guest handles VLAN tagging.

```bash
# Create a VM on tenant 1's bridge (trunk mode - no tag=)
qm create 1001 --name t1-vm1 --memory 1024 --cores 2 \
  --net0 virtio,bridge=vxnet1,firewall=0,mtu=8950 \
  --ostype l26 --machine q35

# Create a VM on tenant 2's bridge
qm create 2001 --name t2-vm1 --memory 1024 --cores 2 \
  --net0 virtio,bridge=vxnet2,firewall=0,mtu=8950 \
  --ostype l26 --machine q35
```

Inside the guest, load the VLAN module and create sub-interfaces:

```bash
# One-time setup
modprobe 8021q
echo "8021q" >> /etc/modules

# Set trunk interface MTU - no IP assigned here
ip link set eth0 mtu 8950 up

# Create VLAN sub-interfaces
ip link add link eth0 name eth0.10 type vlan id 10
ip link set eth0.10 mtu 8946 up
ip addr add 192.168.10.2/24 dev eth0.10

ip link add link eth0 name eth0.20 type vlan id 20
ip link set eth0.20 mtu 8946 up
ip addr add 192.168.20.2/24 dev eth0.20
```

Make persistent in `/etc/network/interfaces` (Debian):

```conf
auto eth0
iface eth0 inet manual
    mtu 8950
    pre-up ip link set eth0 mtu 8950 || true

auto eth0.10
iface eth0.10 inet static
    address 192.168.10.2/24
    mtu 8946

auto eth0.20
iface eth0.20 inet static
    address 192.168.20.2/24
    mtu 8946
```

---

## EVPN Route Type Reference

| Type | Name                    | Purpose                              |
| ---- | ----------------------- | ------------------------------------ |
| 1    | Ethernet Auto-Discovery | Fast convergence, multihoming        |
| 2    | MAC/IP Advertisement    | VM MAC + optional IP per VNI         |
| 3    | Inclusive Multicast     | VTEP membership announcement per VNI |
| 4    | Ethernet Segment        | Multihoming designated forwarder     |
| 5    | IP Prefix               | L3 routes (active with L3VNI)        |

For this L2+VRF setup, Type-2 and Type-3 are the primary routes. Type-5 becomes active when the tenant vRouter advertises prefixes into BGP.

---

## Common Issues

**BGP sessions not establishing**

- Confirm `vmbr1.20` has the correct IP on each node
- Check FRR is running: `systemctl status frr`
- Check neighbor reachability: `ping -I vmbr1.20 10.20.0.12`

**VNI not appearing in `show bgp l2vpn evpn vni`**

- Confirm `vxlan-learning off` is set on the VXLAN interface
- Confirm `advertise-all-vni` is in the EVPN address-family
- Check the VXLAN interface is up: `ip link show type vxlan`

**L3VNI not binding to VRF**

- Confirm `vrf vrf-tN` + `vni NNNNN` stanza exists in `/etc/frr/frr.conf`
- Confirm `brl3-tN` bridge has `vrf vrf-tN` in the interfaces file
- Check with `vtysh -c "show vrf vni"`

**VM traffic not crossing nodes**

- Check FDB for remote MACs: `bridge fdb show dev vxlan_vxnet1`
- Confirm Type-2 EVPN routes exist: `vtysh -c "show bgp l2vpn evpn route type 2"`
- Run `tcpdump -i vmbr1.20 udp port 4789` to confirm VXLAN packets are flowing

**Silent fragmentation / poor performance**

- Audit MTU at every layer with `ip link show`
- Test with: `ping -M do -s 8900 <remote-vm>`
- Set MTU inside guest with `ip link set eth0 mtu 8950`
