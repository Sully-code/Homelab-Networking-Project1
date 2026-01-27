# Home Lab Networking Project

This repository documents my end-to-end home lab networking project.  
It includes routing, switching, VLANs, security, monitoring, automation, and outage simulation.

The goal of this project was to build a realistic, multi-router network environment from scratch, learn how routing protocols behave, implement segmentation and security, deploy monitoring tools, automate tasks, and observe how networks fail and recover.

This was my first major networking project, and the documentation reflects the real engineering process (including the parts that did not initially work).

---------------------

## Project Overview

The lab consists of:

- Three VyOS routers (R1, R2, R3)
- OPNsense firewall
- Open vSwitch for VLANs
- Monitoring VM (LibreNMS, NetBox, Ansible, iperf3)
- OpenVAS vulnerability scanner
- DMZ network with nginx container
- Host PC
- Outage simulation environment

The project evolved over time as I learned more, fixed issues, and expanded the design.

--------------------

## Topology Diagrams

### Initial topology

![Initial Topology](diagrams/day1-topology.drawio.png)

### Final topology

![Final Topology](diagrams/Project%201%20Final%20Topology.drawio.png)

The final topology includes:

- OSPF and BGP routing
- VLAN 10 (Management) and VLAN 20 (Data)
- DMZ network (172.16.60.0/24)
- Monitoring and scanning systems
- Segmentation enforced by OPNsense

--------------------

## Documentation Structure

All detailed documentation is stored in the `docs/` folder.

### Routing and Switching

`docs/routing.md`

Covers:

- OSPF configuration and validation
- VLANs and Open vSwitch
- Management network
- Initial BGP failure
- Successful BGP implementation after VyOS upgrade
- Router configuration snippets
- Lessons learned

### DMZ and Security

`docs/dmz_security.md`

Covers:

- DMZ creation using Docker macvlan
- nginx deployment
- OPNsense firewall rules
- Nmap scans
- OpenVAS vulnerability scanning
- Segmentation validation
- Lessons learned

### Monitoring and Visibility

`docs/monitoring.md`

Covers:

- LibreNMS dashboards
- Device inventory
- ARP and interface visibility
- Syslog forwarding
- NetBox documentation (or more accurately: mishap)
- Lessons learned

### Automation and CI/CD

`docs/automation.md`

Covers:

- Ansible installation
- Inventory creation
- SSH key setup
- Playbook execution
- CI/CD script
- Playbook Overview
- Lessons learned

### Outage Simulation

`docs/outage.md`

Covers:

- R1 node outage
- OSV (switch) node outage
- OSPF and BGP behavior
- iperf3 performance impact
- Packet captures
- LibreNMS alerting
- Lessons learned

--------------------

## Technologies Used

Routing:
- OSPF
- BGP
- Loopback routing
- /30 transit networks

Switching:
- VLANs (802.1Q)
- Open vSwitch (OVS)
- Trunk and access port configuration

Firewalling and Security:
- OPNsense firewall
- DMZ segmentation
- Stateful firewall rules
- Nmap scanning
- OpenVAS vulnerability scanning

Monitoring and Visibility:
- LibreNMS
- ICMP monitoring
- SNMP (where supported)
- Syslog forwarding
- Interface and ARP visibility

Automation:
- Ansible
- SSH key-based authentication
- Inventory grouping
- Playbook execution
- CI/CD script

Virtualization and Simulation:
- GNS3
- Docker (macvlan networking)
- VirtualBox / VM-based appliances
- Containerized nginx server

Performance and Analysis:
- iperf3 throughput testing
- Wireshark packet captures
- Outage simulation and convergence analysis

Documentation and Modeling:
- Markdown documentation
- NetBox (initial modeling/documentation)
- Topology diagrams (draw.io)

## Captures and Screenshots

All captures and screenshots are stored in the `captures/` folder.

Structure:

- Wireshark captures  
  `captures/Wireshark/*.pcapng`

- Security scans  
  `captures/Security Scans/*.txt`

- Overall lab screenshots  
  `captures/Overall Lab Screenshots/*.png`

- Outage simulation files  
  `captures/Network Outage/*`

- Ansible test  
  `captures/Ansible Test/*`

These files support the documentation and provide packet-level and visual evidence of how the network behaved.

--------------------

## Configurations

Router configurations are stored in:

~/configs/R1/
~/configs/R2/
~/configs/R3/


Example:

- `configs/R1/running-config.txt`

These were used for routing, VLANs, BGP, and management access.

--------------------

## Skills Demonstrated

This project demonstrates:

- Routing protocols (OSPF, BGP)
- VLANs and trunking
- Firewalling and segmentation
- Vulnerability scanning
- Monitoring and alerting
- Automation with Ansible
- CI/CD concepts
- Packet capture analysis
- Outage simulation and recovery
- Documentation and topology design

--------------------

## Lessons Learned

1. Real networks rarely work perfectly the first time  
   BGP failing due to a VyOS bug taught me hard lessons. It also taught me to do some homework first on which versions I'm using (validate assumptions). 

2. Monitoring is essential and fun to look at
   LibreNMS made outages and performance issues visible.

3. Segmentation matters  
   The DMZ and firewall rules prevented lateral movement. I understand the importance of this as I wanted to expose my network to public internet to show it worked but grew weary as I did security scans and learned more about segmentation and isolation. 

4. Automation grows with the network  
   Even small playbooks improve consistency.

5. Packet captures tell the truth  
   Wireshark was the most valuable troubleshooting tool. It's nice to have it built into GNS3. 

6. Documentation is part of engineering  
   Writing everything down made the project repeatable and understandable. I'm still sad to have lost my Netbox volume, but I understand the importance of having that source of truth. 

---

## How to Navigate This Repository

- Start with the diagrams in the root folder.
- Read the main README (this file) for the overview.
- Dive into the `docs/` folder for detailed explanations.
- Explore the `captures/` folder to see packet captures and screenshots.
- Review the `configs/` folder to understand router configuration.

---

## Project Change Log

This project is being developed in phases. Each change folder will contain its own summary, diagrams, and validation screenshots as I iterate. 

- [Change 1](Change_1/summary.md): Routed access expansion, VLAN refinement, DMZ stabilization, monitoring integration, and a full topology update.

---

## End of README

This README provides the high-level overview.  
All deep-dive details are in the `docs/` folder.

Note: Copilot AI was very helpful to me in this first learning experience. We guided eachother throughout the lab. This not only kept me realistic in my design but also, provided me an opportunity to teach, explain directions I wanted to take with the lab, and provide correction on faulty understanding or misunderstood directions pertaining to detailed configurations and setup. In a sense, it was more helpful for my learning that Copilot isn't perfect. 

It was a fight, but I've enjoyed building this lab from the ground up ever since going to pick up this new PC. Enjoy!
