# Monitoring, Visibility, and Documentation

This document covers the monitoring and operational visibility components of the lab.  
It includes:

- LibreNMS monitoring and dashboards
- Device inventory and interface visibility
- Syslog forwarding from OPNsense
- NetBox documentation and why it was not used long-term
- How monitoring tied the entire lab together
- Lessons learned

This phase helped me understand how real networks are observed, measured, and documented. It was hectic at times, but I'm glad I learned the importance of it. 

--------------------

## Monitoring Architecture Overview

The Monitoring VM (NetworkingSetupUbuntu) hosted:

- LibreNMS
- NetBox (initially)
- Ansible
- iperf3 server

Monitored devices included:

- OPNsense (SNMP + syslog)
- OpenVAS VM
- GNS3 VM
- Monitoring VM (monitored itself)
- Host PC (ICMP reachability)
- VyOS routers

I was hoping to create a realistic operations environment. 

--------------------

## LibreNMS Dashboards

Screenshots used:

LibreNMS Dashboard
- ![LibreNMS Dashboard](../captures/Overall%20Lab%20Screenshots/Dashboard_in_LibreNMS.png)

All Devices Monitored
- ![All Devices Monitored](../captures/Overall%20Lab%20Screenshots/Monitored%20Devices_in_LibreNMS.png)

Router 3's Ports
- ![Router 3 Ports](../captures/Overall%20Lab%20Screenshots/Router3_Ports_in_LibreNMS.png)

Router 1's Alert History
- ![Router 1 Alert History](../captures/Overall%20Lab%20Screenshots/Router1_AlertHistory_in_LibreNMS.png)

OPNsense's ARP Table
- ![OPNsense ARP Table](../captures/Overall%20Lab%20Screenshots/OPNsense_ARPTable_in_LibreNMS.png)

LibreNMS provided:

- CPU and memory graphs
- Interface throughput
- Device availability
- ARP tables
- Alert history
- Device inventory

In the absence of Netbox, this made LibreNMS the operational "source of truth" for the lab. 

--------------------

## Device Inventory and Interface Visibility

LibreNMS automatically discovered:

- Interfaces
- MAC addresses
- IP addresses
- ARP entries
- Device types

Examples:

- Router 3 interface list
- OPNsense ARP table
- All monitored devices in a single view

This gave me a clear picture of the network and saved time in the absence of netbox documentation. 

--------------------

## Syslog Integration

OPNsense was configured to forward syslog to LibreNMS:

- Target: Monitoring VM
- Protocol: UDP
- Port: 514
- Facility: ALL
- Level: INFO

At the time of documentation:

- Syslog was enabled
- Messages had not yet populated

I did not revist syslog to make sure it was configured or functioned correctly, but I do understand the importance. It was a matter of running short on time. 

--------------------

## NetBox Modeling

Screenshot used:

- ![Netbox-LibreNMS Plugin Preparation](../captures/Overall%20Lab%20Screenshots/Netbox-LibreNMS_Integration_Prep.png)

NetBox was originally deployed to model:

- Devices
- Interfaces
- IP addresses
- VLANs
- Cables
- Roles and device types

I modeled:

- R1, R2, R3 (VyOS)
- OPNsense
- Monitoring VM
- OpenVAS VM
- GNS3 VM
- Host PC
- OVS switch
- GNS3 unmanaged switch (later deleted)

### Why NetBox was not used long-term

The NetBox volume was deleted accidentally, but this turned out to be a learning moment.

I realized:

- NetBox is a source of truth, not a monitoring tool
- LibreNMS does not automatically populate NetBox
- The NetBox-LibreNMS plugin requires a specific order
- Maintaining NetBox requires discipline and consistency

LibreNMS became my operational source of truth in the absence of Netbox. I do understand LibreNMS does not really replace Netbox as a true source of truth, but I accepted the risk as I ran short on time. 

--------------------

## Monitoring Validation Summary

Monitoring provided:

- Real-time visibility into device health
- Interface throughput and errors
- Alerts during outages and changing device statuses 
- ARP and MAC-level visibility
- A central place to observe the entire lab

LibreNMS delivered meaningful operational insight and was an easy tool to use. It's also helpful to see how hard my PC is being pushed as this lab uses all of the RAM available. 

--------------------

## Lessons learned

1. Monitoring is more than SNMP  
   ICMP, syslog, dashboards, and documentation all contribute to visibility even if some devices can't be monitored with SNMP. 

2. NetBox is a source of truth, not a monitoring tool  
   I originally expected automatic population, but learned that NetBox is meant for modeling, not discovery. This helped me understand the true purposes and differences between tools. 

3. LibreNMS alerting is powerful  
   The SQL-like rule system gives precise control. I also want to highlight that the default rules provided are amazing. 

4. Syslog is essential  
   I understand it complements SNMP and helps during outages or security events. I will practice setting it up in my next labs. 

5. Documentation and monitoring must grow together  
   As the network evolves, both tools must be updated in parallel. One being left behind is a nightmare to avoid and a lot of time added to the lab. 

--------------------

## Next document

Continue to docs/automation.md for Ansible automation, inventory, and CI/CD integration.
