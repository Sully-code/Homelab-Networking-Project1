# DMZ, Firewall Rules, Nmap Scans, and OpenVAS Security Analysis

This document covers the security and segmentation work completed in the lab.  
It includes:

- The creation of a DMZ network using Docker macvlan
- Deployment of an nginx web server inside the DMZ
- OPNsense firewall rules controlling access
- Nmap scanning of routers and VMs
- OpenVAS vulnerability scanning
- Security validation and lessons learned

This was my first time building a DMZ from scratch, so the focus here is clarity and documenting the real process, including the troubleshooting and verification steps.

--------------------

## DMZ Architecture Overview

The DMZ was added after the core routing and switching were already stable.  
It serves as an isolated zone for hosting public-facing or semi-public services.

Key points:

- The DMZ is implemented using a Docker macvlan network.
- The DMZ subnet is 172.16.60.0/24.
- OPNsense has a dedicated DMZ interface.
- A containerized nginx server lives inside the DMZ.
- Firewall rules strictly control access between LAN, DMZ, and WAN.

The DMZ is shown in the final topology diagram:

![Final Topology](../diagrams/Project%201%20Final%20Topology.drawio.png)

--------------------

## DMZ Network Creation (macvlan)

The DMZ network was created on the Monitoring VM using Docker macvlan.  
This allowed the container to appear as a separate host on the network.
Previously, the DMZ network was on the same network but a different L2 segment than the dual-homed virtual machine (monitoring VM). This caused the monitoring VM to try to speak directly with the DMZ without going through OPNsense first. This took a couple of minutes to figure out and caused me to move the DMZ network to 172.16.60.0/24 rather than 172.16.50.0/24. 

Below is the exact configuration used:

    sudo docker network create -d macvlan \
      --subnet=172.16.60.0/24 \
      --gateway=172.16.60.1 \
      --ip-range=172.16.60.128/25 \
      -o parent=enp0s8 \
      dmz_net

This created:

- Subnet: 172.16.60.0/24
- Gateway: 172.16.60.1 (OPNsense DMZ interface)
- Container IP pool: 172.16.60.128-172.16.60.254
- Parent NIC: enp0s8

--------------------

## DMZ Web Server Deployment

A nginx container was deployed inside the DMZ:

    sudo docker run -d \
      --name dmz_web \
      --network dmz_net \
      --ip 172.16.60.20 \
      --restart unless-stopped \
      nginx

This gave the DMZ a real service to test firewall rules and to practice offering a service. I eventually used it as a public-facing web server, but I didn't have a device on the OPNsense WAN gateway network to test it. Providing this service also taught me the importance of using a debug container with the proper tools rather than installing those tools in my production container, expanding the attack surface. 

--------------------

## OPNsense DMZ Interface and Firewall Rules

Screenshots used:

DMZ Interface
- ![DMZ Interface](../captures/Overall%20Lab%20Screenshots/Dashboard_in_OPNsense.png)

DMZ Firewall Rules
- ![DMZ Firewall Rules](../captures/Overall%20Lab%20Screenshots/DMZ_Firewall_Rules.png)

The OPNsense DMZ interface was configured with:

- IP: 172.16.60.1/24
- Interface name: DMZ
- Upstream gateway: none (local segment)

### Firewall Rules Summary

The DMZ rules followed a classic security model:

1. Allow LAN to DMZ (for management and testing)
2. Allow DMZ to WAN (for updates)
3. Block DMZ to LAN (prevent lateral movement)
4. Allow ICMP for monitoring
5. Allow HTTP to the nginx container

This created a realistic segmentation boundary.

--------------------

## Nmap Scanning

Nmap was used to validate exposure and segmentation.

Files referenced:

- [Router 1 Stealth Scan](../captures/Security%20Scans/192.168.10.11_syn.txt)
- [Router 2 OS Scan](../captures/Security%20Scans/192.168.10.22_os.txt)
- [Router 2 Stealth Scan](../captures/Security%20Scans/192.168.10.22_syn.txt)

### Router 1 SYN Scan (example)

The SYN scan of R1 showed:

- Only expected ports were open
- No unexpected services exposed
- ICMP reachable
- SSH was unavailable until VyOS was upgraded

This validated that the management network was not overexposed.

### Router 2 OS and SYN Scans

Router 2 scanning:

- OS fingerprinting
- Service detection
- SYN scan

This helped confirm:

- Correct OS identification
- No unnecessary services running
- Correct Firewall behavior

--------------------

## OpenVAS Vulnerability Scanning

Screenshots used:

OpenVAS Dashboard
- ![OpenVAS Dashboard](../captures/Overall%20Lab%20Screenshots/Dashboard_in_OpenVAS.png)

Scan Reports
- ![Scan Reports](../captures/Overall%20Lab%20Screenshots/VM-Router2_ScanReport_in_OpenVAS.png)

OpenVAS was used to scan:

- All VMs
- Router 2

### Key Findings

- Router 2 had minimal exposure 
- VMs showed typical low/medium findings

One key validation I could have done was confirming the DMZ and LAN separation was functioning correctly.

--------------------

## Security Validation Summary

The DMZ and security work demonstrated:

- Proper segmentation between LAN, DMZ, and WAN
- Controlled exposure of services
- Accurate firewall rule behavior
- Realistic security setup

The combination of macvlan, OPNsense, and scanning tools provided a strong learning experience in practical network security.

--------------------

## Lessons learned

1. Segmentation is essential  
   The DMZ taught me about how isolating services reduces risk. This also helped me understand what types of services are not fully trusted in a network. 

2. Firewall rules must be tested, not assumed  
   Nmap, iperf3, and pinging helped me confirm connectivity throughout. 

3. macvlan is powerful but tricky  
   It behaves like a real NIC, which was great for my setup. Previously, I didn't use macvlan and my routing suffered. 

4. Vulnerability scanning adds real-world context  
   Seeing actual findings helped reinforce why segmentation matters. Seeing so many CVEs on my network scared my enough to not want to expose anything to my real NIC. 

5. Documentation matters  
   Screenshots, configs, and scan results made the security story clear. After mistakenly deleting my Netbox volume, I'm happy to have had other tools that could help build the story. 

--------------------

## Next document

Continue to docs/monitoring.md for LibreNMS, NetBox, syslog, and operational visibility.
