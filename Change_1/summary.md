# Change 1 Summary  
Routed Access Expansion, VLAN Refinement, DMZ Stabilization, and Monitoring Integration

This document summarizes the first major update to the home lab project.  
Change 1 focused on expanding the routed access layer, stabilizing VLANs, integrating a functional DMZ behind OPNsense, correcting routing behavior, and validating the entire environment with monitoring and security scanning.

This phase was not a straight line. A lot of the design evolved as I ran into problems, broke things, fixed them, and learned what the network actually needed. The end result is a working and more realistic network.

Final Topology
![Project1Change1](diagrams/Project1Change1.png)
---

## 1. Router-on-a-Stick Expansion and OVS Integration

When I added PCs to the topology, I realized the router-on-a-stick design needed to be fully built out. Each VyOS router now connects to an Open vSwitch (OVS) acting as an access switch for VLAN20.

Two PCs were added behind each OVS. VLAN20 tagging is handled by the OVS, while VLAN30 remains directly on the router for management. I also altered my IP scheme for the VLANs to reinforce segmentation. 

I discovered that one OVS port (eth1/port2) was non-functional. After comparing MACs and packet captures, switching to eth3/port4 finally fixed the issue.

Since the router-to-WAN path does not require VLAN tagging, I replaced the WAN-side OVS with a normal Ethernet switch.

This created a stable routed access layer with proper segmentation.

### R1 OVS FDB Table (Switch CAM Table Equivalent)
![R1 OVS1 FDB Table](captures/Overall%20Lab%20Screenshots/R1OVS1_FDB_Table_br0.png)

---

## 2. VLAN20 and VLAN30 Stabilization

### VLAN20 (User Network)
Each router now hosts its own VLAN20 subnet, advertised via OSPF.  
DHCP was validated on all routers.

### Example: R3 DHCP Server
![R3 DHCP Server](captures/Overall%20Lab%20Screenshots/R3_DHCPServer.png)

### VLAN30 (Management Plane)
A dedicated management VLAN was deployed across all routers.  
Each router received a unique /24 management subnet, and VLAN30 was added to OSPF.

SNMP was enabled on VLAN30 for monitoring.  
SSH was also enabled on each router.

### Routers in LibreNMS (VLAN30 Reachability)
![Routers VLAN30 in LibreNMS](captures/Overall%20Lab%20Screenshots/RoutersVLAN30_in_LibreNMS.png)

---

## 3. DMZ Integration and the Macvlan Fix

The DMZ originally lived on 172.16.50.0/24, the same subnet as the macvlan parent interface.  
This caused ARP conflicts and bypassed OPNsense entirely.

I moved the DMZ to 172.16.60.0/24, expecting OPNsense to route between the two networks.  
That was the wrong thought process because OPNsense's NIC was still physically on 172.16.50.0.

### The Real Fix
I needed to remove the host VM's (NetworkingSetupUbuntu) IP from the macvlan parent NIC while leaving the NIC UP.

This prevents the host from

- ARPing  
- Routing  
- Responding  
- Competing with the container  

while still allowing macvlan to function.

This made the DMZ container the only "real" host on that network.

### DMZ Connectivity Fix (Promiscuous Mode + tcpdump Discovery)
![DMZ TCPDump Promiscuous Mode Fix](captures/Overall%20Lab%20Screenshots/DMZ_TCPDumpPromiscuousModeSolutionForDMZConnectivity.png)

### DMZ Web Server Operational
![DMZ Web Server Operational](captures/Overall%20Lab%20Screenshots/DMZ_Web_Server_Operational.png)

---

## 4. Routing Adjustments

Because R1 is the single exit point from the OSPF domain, OPNsense was configured with static routes for all internal networks (VLAN20 and VLAN30), pointing to R1.

R1 and R2 also received static routes pointing internet-bound traffic toward OPNsense. I intially thought to point their traffic towards R1, but realized that would be making R1 a mini-Firewall, and I didn't set it up to operate that way - only as a gateway. 

This ensured proper return path routing.

### Router-to-Router Connectivity Validation
![R1 Router to Router Pings](captures/Overall%20Lab%20Screenshots/R1_RoutertoRouterPings.png)
![R2 Router to Router Pings](captures/Overall%20Lab%20Screenshots/R2_RoutertoRouterPings.png)
![R3 Router to Router Pings](captures/Overall%20Lab%20Screenshots/R3_RoutertoRouterPings.png)

---

## 5. Firewall Policy and Rule Order

A DMZ-appropriate security posture was implemented:

- VLAN20 > DMZ: Only specific services allowed  
- VLAN30 > DMZ: SNMP and ICMP allowed  
- DMZ > LAN/VLAN20/VLAN30: Blocked   

Outbound NAT was configured for LAN, VLAN20, and DMZ.

### LAN Firewall Rules
![LAN Firewall Rules](captures/Overall%20Lab%20Screenshots/LAN_Firewall_Rules.png)

### WAN Firewall Rules
![WAN Firewall Rules](captures/Overall%20Lab%20Screenshots/WAN_Firewall_Rules.png)

### DMZ Firewall Rules
![DMZ Firewall Rules](captures/Overall%20Lab%20Screenshots/DMZ_Firewall_Rules.png)

### NAT Outbound Rules
![NAT Outbound Rules](captures/Overall%20Lab%20Screenshots/NAT_Outbound_Rules.png)

---

## 6. Monitoring Integration 

(Referenced Earlier)

LibreNMS was configured to monitor all routers via VLAN30.  
Router hostnames were updated so they appear as separate devices.

SSH access was validated.

I did attempt to monitor the DMZ, but it could only connect to the internet when in promiscuous mode. This mode only activated when I had TCPDump actively listening on that NIC. After installing SNMP, the container still was too minimal to monitor. Instead of building a custom container that worked, I bypassed monitoring the DMZ. 

### SSH Validation Example
![SSH into R2 Validation](captures/Overall%20Lab%20Screenshots/SSH_into_R2_Validation.png)

---

## 7. Validation: ARP, DHCP, and End-to-End Connectivity

### R1 ARP Table
![R1 ARP Table](captures/Overall%20Lab%20Screenshots/R1_ARPTable.png)

### R2 ARP Table
![R2 ARP Table](captures/Overall%20Lab%20Screenshots/R2_ARPTable.png)

Connectivity was validated across all routers and PCs.

---

## 8. Security Scanning

OpenVAS was used to scan all routers and the DMZ.  
All findings were low severity.

### OpenVAS Scan Report
![OpenVAS Scan Reports](captures/Security%20Scans/OpenVAS_Scan_Reports.png)

---

## 9. Result

The network now has:

- Clean, consistent VLAN20 user segments  
- A dedicated management plane (VLAN30)  
- A properly routed and isolated DMZ  
- Correct firewall boundaries  
- A single controlled gateway (R1) between OSPF and OPNsense  
- Full monitoring visibility  
- Verified end-to-end connectivity  
- Low-severity security posture  

This completes Change 1. Other screenshots and the router and OVS configurations not referenced in this document are available within the Change_1/ folder. 

## 10. Next Steps

My initial next thought was to realistically utilize BGP by adding another WAN.

