# DMZ Firewall Policy

## Overview

This document describes the firewall behavior for the DMZ network used in the lab environment.

- **DMZ subnet:** 172.16.50.0/24
- **LAN subnet:** 192.168.10.0/24
- **DMZ gateway:** OPNsense (172.16.50.1)
- **DMZ host:** Monitoring VM (172.16.50.10)
- **DMZ service:** nginx container (172.16.50.20)

## Policy Summary

- **DMZ to LAN:** Blocked at the Monitoring VM using nftables (DOCKER-USER chain).
- **DMZ to WAN:** Allowed via NAT on the Monitoring VM.
- **DMZ to DMZ:** Allowed within 172.16.50.0/24.
- **LAN to DMZ:** Allowed only via OPNsense; no direct routing via the Monitoring VM.
- **Containers:** Docker DMZ containers are isolated from the LAN using explicit DROP rules.

## Implementation Details

The following nftables rules are applied on the Monitoring VM:

- Drop DMZ to LAN traffic:
  - `ip saddr 172.16.50.0/24 ip daddr 192.168.10.0/24 drop`

These rules are installed in the `DOCKER-USER` chain (via iptables-nft) so they apply to container traffic before Docker's own forwarding rules.

## Adding Persistence

The nftables ruleset is saved to:

- `/etc/nftables.conf`

and loaded at boot via:

- `systemctl enable nftables`
