# Outage Simulation, BGP Behavior, and Performance Testing

# Outage Simulation, OSPF/BGP Behavior, and Performance Testing

This document covers the outage simulations performed in the lab.  
It includes:

- Multiple failure scenarios (routing and switching)
- How the network behaved during each failure
- OSPF and BGP reactions
- iperf3 performance testing before and during outages
- Packet captures taken during the events
- LibreNMS alerting and visibility
- Lessons learned

These tests were my first intentional attempts to break both the routing and switching planes to see how the network actually responds and recovers.

--------------------

## Outage Scenarios Overview

I ran two main categories of outages:

1. **Routing-focused outage**
   - Shutting down R1
   - Observing how R2 and R3 behaved
   - Watching OSPF and BGP reconverge

2. **Switching-focused outage**
   - Shutting down Open vSwitch (OVS)
   - Breaking VLAN connectivity and internal switching
   - Observing how the routers reacted when the switching fabric disappeared and then came back

The goal:

- See how routing protocols behave when a router disappears
- See how routing behaves when the switching plane fails
- Capture traffic during both events
- Measure performance impact using iperf3
- Validate monitoring alerts in LibreNMS
- Confirm that the network converges correctly after each failure

--------------------

## Files and Captures Used

The following files were collected during the outage tests:

- [Outage Wireshark Capture](../captures/Network%20Outage/Network_Outage_Sim.pcapng)
- [BGP Behavior for Router 2](../captures/Network%20Outage/BGP%20Summary%20R2.txt)
- [BGP Behavior for Router 3](../captures/Network%20Outage/BGP%20Summary%20R3.txt)
- [Iperf3 Capture on Router 3](../captures/Network%20Outage/Iperf3_Outage_R3.txt)
- ![R1 Node Failure Link Capture](../captures/Overall%20Lab%20Screenshots/R1-R2_Link_Outage_in_LibreNMS.png)

These files document:

- Packet-level behavior
- Routing table changes
- BGP session state
- Performance degradation
- Monitoring alerts

--------------------

## Baseline Performance (Before Outages)

iperf3 was used to establish a baseline between R3 and the Monitoring VM.

Baseline results showed:

- Stable throughput
- No packet loss
- Consistent performance

This provided a reference point for comparison during the outages.

---------------------

## Scenario 1 - Routing Outage (R1 Shutdown)

In this test, I shut down **Router 1 (R1)** to see how the rest of the network would react.

### What I did

- Powered down or shut down R1 in the lab
- Left R2, R3, OPNsense, and OVS running
- Observed OSPF and BGP behavior on R2 and R3
- Captured traffic and checked BGP summaries

### OSPF Behavior

When R1 went down:

- OSPF Hellos from R1 stopped
- Dead timers expired on R2 and R3
- Adjacencies with R1 moved to Down state
- LSAs were updated and flooded

This caused a brief interruption in traffic to any networks that were reachable only through R1.

### BGP Behavior

BGP expected behavior:

- BGP sessions between R1 and its neighbors drop
- R2 and R3 maintain their BGP relationship
- Routes learned from R1 withdrawn
- The network converges around the missing router

The BGP summary files captured the exact state transitions:

- [Router 2's BGP Summary](../captures/Network%20Outage/BGP%20Summary%20R2.txt)
- [Router 3's BGP Summary](../captures/Network%20Outage/BGP%20Summary%20R3.txt)

I believe the BGP relationship between R2 and R3 was active but never established. However, R1 and R2 had a BGP relationship. 

### Recovery

When R1 was brought back online:

- OSPF adjacencies reformed
- BGP sessions re-established
- Routes were re-advertised
- Traffic paths returned to normal

This scenario showed how the network reacts when a router disappears and then returns.

--------------------

## Scenario 2 - Switching Outage (Open vSwitch Shutdown)

In this test, I focused on the **switching plane** instead of the routers.

I wanted to see what happens when the switching plane (Open vSwitch) goes down and then comes back.

### What I did

- Shut down Open vSwitch (OVS)
   - This effectively broke VLAN connectivity and internal switching
   - Routers remained powered on, but their Layer 2 connectivity was disrupted
- Observed OSPF and BGP behavior during the switching outage
- Captured traffic and monitored performance

### Effects on the Network

When OVS went down:

- Router interfaces stopped passing traffic
- OSPF Hellos coming through
- OSPF adjacencies dropped 
- BGP sessions over those paths went down
- From the routers' perspectives, it looked like link or neighbor failures. However, the routers themselves were still up

This scenario was different from shutting down R1 because:

- The routers were alive
- The switching underneath them was broken
- The failure was at Layer 2, not at the router itself

### OSPF and BGP Behavior

- OSPF adjacencies over OpenVSwitch (OVS)-connected links went Down
- BGP sessions over those same paths dropped
- Any routes dependent on those adjacencies dissolved
- Once OVS was restored, Hellos resumed, adjacencies reformed, and BGP sessions came back

This showed how much routing depends on the underlying switching infrastructure.

--------------------

## Performance Impact (iperf3 During Outages)

The iperf3 outage test (especially from R3) showed:

- Throughput drops during both routing and switching outages
- Temporary packet loss
- Recovery after routing and switching convergence

Results were saved in:

- [Router 3 Iperf3 Outage Capture](../captures/Network%20Outage/Iperf3_Outage_R3.txt)

This demonstrated how routing instability (OSPF/BGP) and switching failures (OVS) both impact real traffic.

-------------------

## Monitoring and Alerting

LibreNMS detected the outages and link issues.

Screenshot used:

- ![R1-R2 Link Outage Capture](../captures/Overall%20Lab%20Screenshots/R1-R2_Link_Outage_in_LibreNMS.png)

LibreNMS provided:

- Link down alerts
- Device reachability warnings
- Latency spikes
- Interface status changes

This validated that monitoring was functioning correctly and that outages were visible.

--------------------

## Outage Recovery

In both scenarios (R1 shutdown and OVS shutdown):

- OSPF adjacencies reformed after connectivity was restored
- BGP sessions re-established
- Traffic returned to normal
- iperf3 performance stabilized
- LibreNMS cleared active alerts automatically once the network healed

This confirmed that the routing protocols and monitoring tools behaved as expected.

--------------------

## Outage Validation Summary

The outage simulations demonstrated:

- How routing protocols detect and react to router failures
- How routing behaves when the switching fails underneath it
- How long convergence takes in each scenario (not explicitly captured in this lab)
- How performance is impacted during instability
- How monitoring tools visualize outages and recovery
- How packet captures reveal protocol behavior at a more detailed level

Breaking both the routing plane (R1) and the switching plane (OVS) gave me a much deeper understanding of how networks fail and recover in different ways. I was very interested in the different effects of breaking those 2 planes. 

--------------------

## Lessons learned

1. Outages are the best teachers. Smae as fighting through broken configurations 
   Intentionally breaking both routers and switches made the theory of OSPF/BGP and VLANs more real.

2. Routing depends on switching  
   When OVS went down, the routers were fine, but their adjacencies and sessions still died.

3. Monitoring is helpful and essential
   LibreNMS made it obvious when and where things broke.

4. Packet captures tell behavior 
   Wireshark showed exactly how OSPF and BGP behaved during each failure.

5. Performance testing matters  
   iperf3 revealed the real impact on user traffic, not just plane changes. 

6. Different failures look similar from certain views
   Whether a router goes down or the switch underneath it fails, OSPF and BGP see "neighbor lost" but understanding the why matters.

--------------------

## End of outage documentation

This completes the outage simulation documentation for the project.

