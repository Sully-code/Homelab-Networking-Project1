# Automation, Ansible, and CI/CD Integration

This document covers the automation work completed in the lab.  
It includes:

- Ansible installation and setup
- Inventory creation
- SSH key configuration
- Playbook execution
- CI/CD pipeline setup on the Monitoring VM
- Lessons learned

This was my first time using Ansible in a real network environment, so the focus here is on clarity and documenting the workflow that made automation possible.

--------------------

## Automation Architecture Overview

Automation was performed from the Monitoring VM (NetworkingSetupUbuntu), which hosted:

- Ansible
- CI/CD pipeline scripts
- SSH keys for router access

The automation target devices included:

- R1, R2, R3 (VyOS)
- Monitoring VM (localhost)

VyOS didn't originally support SSH due to a bug in the rolling release, but after upgrading to VyOS 1.5 Q2 Stream, SSH worked correctly and automation became possible.

--------------------

## Ansible Inventory

The inventory file defined the hosts and groups used for automation.

- [Inventory file](../configs/Ansible/inventory.ini)

This allowed Ansible to target:

- All routers at once
- Individual routers
- Local tasks on the Monitoring VM

--------------------

## SSH Key Setup

SSH keys were generated on the Monitoring VM:

    ssh-keygen -t ed25519

The public key was copied to each device once SSH became available:

    ssh-copy-id vyos@192.168.10.11
    ssh-copy-id vyos@192.168.10.22
    ssh-copy-id vyos@192.168.10.33

This enabled passwordless automation.

--------------------

## Ansible Playbook Example

The first working playbook was a simple ping test to verify connectivity and SSH access.

Screenshot used:

- ![Ping-Test Playbook](../captures/Ansible%20Test/Ansible%20Playbook%20Ping-Test%20Capture%20.png)

Running the playbook:

    ansible-playbook ping-test.yml

This confirmed:

- SSH connectivity
- Inventory correctness
- Ansible was functioning end-to-end

Other playbooks are referenced in this file: 
[Ansible Playbook Overview](../captures/Ansible%20Test/Ansible%20Playbook%20Overview.txt)

--------------------

## CI/CD Pipeline Setup

A lightweight CI/CD workflow was created on the Monitoring VM to target the nginx web service in the DMZ. This script could be ran to push html updates directly to the web service through building the latest Docker image. 

I used a simple script called deploy_dmz_web.sh which used these steps: 

- Build latest Docker image
- Stopped eisting container (if running)
- Remove existing container (if exists)
- Started the new container on macvlan network
- Conducted a health check

This created a basic but functional automation pipeline similar to what is used in real network engineering environments.

--------------------

## Automation Validation Summary

Automation provided:

- Consistent execution of tasks
- Centralized configuration management
- Repeatable testing
- A foundation for future playbooks and tests (endless possibilities)

Even with limited device support, Ansible was great to work with. I can see how it can save time when it comes to any size topology. 

--------------------

## Lessons learned

1. SSH is the foundation of automation  
   Without SSH, Ansible cannot function. Upgrading VyOS fixed this and ended the headache. 

2. Inventory structure matters  
   Grouping devices correctly makes automation easier. Good categorization is good for most anything though. 

3. Start small  
   A simple ping playbook is the best way to validate the setup.

4. CI/CD applies to networking  
   Pipelines are not just for developers. They can be very helpful for network engineers too.

5. Automation grows with the network  
   As the lab expands, so will the playbooks and workflows. Nevertheless, I understand it's impact no matter the size of the lab. 

--------------------

## Next document

Continue to docs/outage.md for the outage simulation, iperf3 testing, and failure analysis.
