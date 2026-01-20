# Routing, Switching, VLANs, and BGP Foundation

This document covers the routing and switching of my first home lab project. It includes:

- The initial OSPF routing domain
- VLAN segmentation using Open vSwitch
- Management plane design
- Wireshark packet validation
- The original BGP plan
- Why BGP initially failed
- How BGP eventually worked after upgrading VyOS
- What I learned along the way

This was my first time building a multi-router topology from scratch, so my focus was doing it with clarity, correctness, and documenting the real engineering process. That includes the parts that didn't initially work. 

--------------------

## Topology diagrams

### Initial topology

![Initial Topology](../diagrams/day1-topology.drawio.png)

Initial Setup Problems:

- Ethernet switch for routing that wasn't compatible for VLANs
- Put the routers on one large broadcast domain which missed a key piece: router-to-router hops

### Final topology

![Final Topology](../diagrams/Project%201%20Final%20Topology.drawio.png)

The final version includes:

- Three VyOS routers
- Open vSwitch for VLAN tagging
- OPNsense as the management gateway
- Monitoring VM and OpenVAS VM on VLAN 10
- DMZ added as a security zone (covered in dmz_security.md)


-------------------

## Routing plane - OSPF Area 0

The routing plane uses a simple but realistic design:

- R1, R2, and R3 interconnected through transit networks using /30 links
- All routers participate in OSPF Area 0
- Loopbacks are advertised for router ID stability

### OSPF networks on R1

    set protocols ospf area 0 network '10.0.0.0/30'
    set protocols ospf area 0 network '1.1.1.1/32'
    set protocols ospf parameters router-id '1.1.1.1'

### Validation

I captured OSPF Hellos and LSAs using Wireshark:

- ../captures/Wireshark/R1-R2Transit.pcapng
- ../captures/Wireshark/R2-R3Transit.pcapng

These captures confirmed:

- OSPF adjacency formation
- Router IDs
- Hello intervals
- DR/BDR election behavior
- Note: DR/BDR formed full adjacencies with all neighbors

Seeing the packets on the wire helped me understand how OSPF behaves "under the hood" or beyond configuration syntax.

--------------------

## Switching plane - VLANs via Open vSwitch

Open vSwitch (OVS) handled all VLAN tagging and trunking.

### VLANs

- VLAN 10 - Management
- VLAN 20 - Data

### R1 VLAN interfaces

    set interfaces ethernet eth0 vif 10 address '192.168.10.11/24'
    set interfaces ethernet eth0 vif 20 address '192.168.20.11/24'

### Wireshark validation

I captured tagged frames on the OVS trunk:

- ../captures/Wireshark/VLAN-Trunk-all-routers.pcapng

This was meant to show:

- 802.1Q tags
- Correct VLAN IDs
- Untagged versus tagged behavior

This was my first time validating VLANs at the packet level, and it was helpful for understanding the concepts.

---------------------

## Management plane - OPNsense and VLAN 10

OPNsense acted as the management gateway for all routers and VMs. I had to encroach on the virtualization layer because my virtual machines act as customers -scanning and monitoring- to devices in the GNS3 topology.

### Management subnet

- 192.168.10.0/24
- OPNsense LAN: 192.168.10.1
- R1: 192.168.10.11
- R2: 192.168.10.22
- R3: 192.168.10.33
- Monitoring VM: 192.168.10.101
- OpenVAS VM: 192.168.10.102
- Host tools (not depicted in diagram): 192.168.10.2

This gave me a clean separation between:

- Routing plane (OSPF)
- Switching plane (VLANs)
- Management plane (SSH, monitoring, scanning)

--------------------

## Planned BGP integration (initial attempt)

My original plan was to add eBGP between the routers:

- R1 ASN: 65001
- R2 ASN: 65002
- R3 ASN: 65003
- Over the existing OSPF transit links
- Advertising loopbacks into BGP

### R1 BGP config (initial version)

    set protocols bgp system-as '65001'
    set protocols bgp neighbor 10.0.0.2 remote-as '65002'
    set protocols bgp neighbor 10.0.0.2 address-family ipv4-unicast
    set protocols bgp address-family ipv4-unicast network 1.1.1.1/32

### What went wrong

On the VyOS rolling build I was using:

- BGP stayed stuck in Idle
- No TCP SYN packets were sent to port 179
- FRR logs showed no session attempts
- OSPF worked perfectly, so it was not a connectivity issue

This turned out to be a bug in that specific rolling snapshot. That causes a headache and sometimes hours of wasted time, but wrestling with these problems is a great learning experience. 

### What I learned from the failed attempt

- BGP relies on TCP; if you do not see SYN packets, the session is not even starting
- OSPF and BGP are completely independent. Learning the difference between these and seeing them as overlays really helped. 
- Rolling releases can break routing daemons. This is very unfortunate to learn when you're trying to set everything up for the first time. 
- Documenting failures is part of real engineering

--------------------

## Successful BGP implementation (after upgrading VyOS)

Later in the project, I replaced the routers with VyOS 1.5 Q2 Stream, and that resolved the BGP issues:

- BGP sessions formed correctly
- SSH worked reliably
- I could capture BGP OPEN and KEEPALIVE packets

### R1 BGP config (working version)

The configuration on R1 stayed the same; the version change fixed the behavior.

    set protocols bgp system-as '65001'
    set protocols bgp neighbor 10.0.0.2 remote-as '65002'
    set protocols bgp neighbor 10.0.0.2 address-family ipv4-unicast
    set protocols bgp address-family ipv4-unicast network 1.1.1.1/32

### Validation

I confirmed BGP was working by:

- Running "show ip bgp summary"
- Capturing BGP OPEN and KEEPALIVE packets
- Verifying loopback reachability across ASNs

This completed the routing design I originally planned.

--------------------

## Router 1 config snippet

From configs/R1/running-config.txt:

    set interfaces ethernet eth0 hw-id '0c:3c:a9:4c:00:00'
    set interfaces ethernet eth0 offload gro
    set interfaces ethernet eth0 vif 10 address '192.168.10.11/24'
    set interfaces ethernet eth0 vif 20 address '192.168.20.11/24'
    set interfaces ethernet eth1 address '10.0.0.1/30'
    set interfaces ethernet eth1 hw-id '0c:3c:a9:4c:00:01'
    set interfaces ethernet eth1 offload gro
    set interfaces ethernet eth2 hw-id '0c:3c:a9:4c:00:02'
    set interfaces ethernet eth2 offload gro
    set interfaces loopback lo address '1.1.1.1/32'
    set protocols bgp address-family ipv4-unicast network 1.1.1.1/32
    set protocols bgp neighbor 10.0.0.2 address-family ipv4-unicast
    set protocols bgp neighbor 10.0.0.2 remote-as '65002'
    set protocols bgp system-as '65001'
    set protocols ospf area 0 network '10.0.0.0/30'
    set protocols ospf area 0 network '1.1.1.1/32'
    set protocols ospf parameters router-id '1.1.1.1'

--------------------

## Lessons learned

1. OSPF is predictable; BGP is not  
   OSPF came up quickly and behaved as expected. BGP forced me to think about TCP, session states, and platform bugs.

2. VLANs make more sense when you see the tags  
   Capturing 802.1Q tags in Wireshark made VLAN behavior much easier to understand.

3. Versioning matters  
   Upgrading VyOS fixed BGP and SSH issues without changing the configuration.

4. Documentation is part of engineering  
   Saving configs, diagrams, and packet captures made troubleshooting and later explanation much easier. It's also helpful to export Netbox data here and there. I lost my whole Netbox volume. 

--------------------

## Next document 

Continue to docs/dmz_security.md for the DMZ, firewall rules, Nmap scans, and OpenVAS results.
