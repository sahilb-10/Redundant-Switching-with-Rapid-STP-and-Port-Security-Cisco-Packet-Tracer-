# Redundant Switching with Rapid STP and Port Security (Cisco Packet Tracer)

A three-switch network simulated in Cisco Packet Tracer. The switches are cabled in a loop for redundancy, Rapid Spanning Tree Protocol prevents switching loops and recovers from a link failure, and port security blocks an unknown device from using an access port.

## Business scenario

An office wants:

1. Redundant links between switches so one cable failure does not take the network down
2. No switching loops, even though the switches are wired in a triangle
3. Wall ports that only accept the device that is meant to be there
4. Unused ports disabled

## Topology

![Topology](screenshots/topology.png)

| Device | Model | Hostname | Role |
|---|---|---|---|
| Switch | Cisco 2960-24TT | SW1 | Root bridge |
| Switch | Cisco 2960-24TT | SW2 | Access switch (PC-A) |
| Switch | Cisco 2960-24TT | SW3 | Access switch (PC-B) |
| PC | PC-PT | PC-A | Office user on SW2 |
| PC | PC-PT | PC-B | Office user on SW3 |
| PC | PC-PT | PC-ROGUE | Unauthorized device used for the security test |

## Links and addressing

| Link | Ports |
|---|---|
| SW1 - SW2 | SW1 Fa0/1 to SW2 Fa0/1 |
| SW2 - SW3 | SW2 Fa0/2 to SW3 Fa0/2 |
| SW1 - SW3 | SW1 Fa0/2 to SW3 Fa0/1 |
| PC-A | SW2 Fa0/3 |
| PC-B | SW3 Fa0/3 |

| Device | IP Address | Mask |
|---|---|---|
| PC-A | 192.168.1.10 | 255.255.255.0 |
| PC-B | 192.168.1.11 | 255.255.255.0 |
| PC-ROGUE | 192.168.1.99 | 255.255.255.0 |

## Configuration

### SW1 (root bridge)

```
enable
configure terminal
hostname SW1
spanning-tree mode rapid-pvst
spanning-tree vlan 1 priority 4096
interface range fastEthernet 0/3 - 24
shutdown
exit
interface range gigabitEthernet 0/1 - 2
shutdown
end
write memory
```

### SW2

```
enable
configure terminal
hostname SW2
spanning-tree mode rapid-pvst
interface fastEthernet 0/3
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
spanning-tree portfast
spanning-tree bpduguard enable
exit
interface range fastEthernet 0/4 - 24
shutdown
exit
interface range gigabitEthernet 0/1 - 2
shutdown
end
write memory
```

### SW3

```
enable
configure terminal
hostname SW3
spanning-tree mode rapid-pvst
interface fastEthernet 0/3
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
spanning-tree portfast
spanning-tree bpduguard enable
exit
interface range fastEthernet 0/4 - 24
shutdown
exit
interface range gigabitEthernet 0/1 - 2
shutdown
end
write memory
```

## Verification

| Test | Where | Expected result |
|---|---|---|
| `show spanning-tree` | SW1 | "This bridge is the root" |
| `show spanning-tree` | SW2 and SW3 | One port in the Altn/BLK state, which breaks the loop |
| `ping 192.168.1.11` | PC-A | Replies from PC-B |
| `show port-security interface fastEthernet 0/3` | SW2 | One secure sticky MAC address learned for PC-A |

> Note: the first ping in Packet Tracer can time out while ARP resolves. Repeat it to get the real result.

## STP failover test

1. On PC-A, start a continuous ping: `ping -t 192.168.1.11`
2. On SW1, shut down one inter-switch link:

   ```
   configure terminal
   interface fastEthernet 0/1
   shutdown
   end
   ```

3. A few pings may time out, then replies resume as the previously blocked port starts forwarding.
4. Run `show spanning-tree` on SW2 and SW3 to see the new port roles.
5. Restore the link with `no shutdown` on SW1 Fa0/1.

## Port security test

1. Disconnect PC-A from SW2 Fa0/3 and connect PC-ROGUE to that port.
2. From PC-ROGUE, ping 192.168.1.11.
3. The port goes down. `show port-security interface fastEthernet 0/3` on SW2 reports a secure-shutdown state, and `show interfaces fastEthernet 0/3` reports err-disabled.
4. Restore with PC-A reconnected, then on SW2:

   ```
   configure terminal
   interface fastEthernet 0/3
   shutdown
   no shutdown
   end
   ```

## What this project demonstrates

- Rapid Spanning Tree (rapid-pvst) with a manually chosen root bridge
- How STP blocks one link in a redundant loop and reconverges after a failure
- Port security with sticky MAC learning and shutdown on violation
- PortFast and BPDU Guard on access ports
- Shutting down unused ports
- Verification with `show spanning-tree`, `show port-security`, and `ping`

## Repository contents

```
.
├── README.md
├── STP_PortSecurity.pkt     # Packet Tracer file
└── screenshots/
    ├── topology.png
    ├── stp-sw1.png
    ├── stp-sw2.png
    ├── stp-sw3.png
    ├── ping-pca-pcb.png
    ├── port-security-learned.png
    ├── stp-after-failover.png
    ├── rogue-port-shutdown.png
    └── port-security-violation.png
```

## Tools

Cisco Packet Tracer

## Author

Sahil Bhandari
