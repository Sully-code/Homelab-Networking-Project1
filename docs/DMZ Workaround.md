# DMZ Container Connectivity Workaround (macvlan inside VirtualBox VM)
===================================================================

## Problem Summary
---------------
When the DMZ web container was moved to a macvlan network, both OPNsense and 
the Monitoring VM lost connectivity to the container. Pings failed, iperf3 
failed, and the container became unreachable.

##The Root Cause
----------
macvlan networks isolate the container from the host. Inside a VirtualBox VM, the VM cannot communicate with the macvlan network at all. As a result, the container was placed on a separate L2 broadcast domain that neither OPNsense nor the Monitoring VM could reach.

The Solution: macvlan "bridge" workaround
-------------------------------------
To restore connectivity, a macvlan bridge interface was created inside the Monitoring VM. This allows the VM to participate in the macvlan L2 domain and forward traffic correctly.

## Commands used:

    sudo ip link add macvlan_host link enp0s8 type macvlan mode bridge
    sudo ip addr add 172.16.60.5/24 dev macvlan_host
    sudo ip link set macvlan_host up

### A new macvlan Docker network was then created:

    sudo docker network create -d macvlan \
      --subnet=172.16.60.0/24 \
      --gateway=172.16.60.1 \
      -o parent=enp0s8 \
      dmz_net

### The DMZ container was recreated on this network:

    sudo docker run -d \
      --name dmz_web \
      --network dmz_net \
      --ip 172.16.60.20 \
      --restart unless-stopped \
      nginx

## The Outcome
-------
- Monitoring VM can ping the container.
- OPNsense can ping the container.
- iperf3 works through OPNsense.
- The container behaves like a proper DMZ host.
- No additional VMs were required.
- RAM usage remains minimal (I was beginning to run low).

This workaround is required whenever macvlan is used inside a VirtualBox VM. Next time, I believe VMware may be the optimal solution. 
