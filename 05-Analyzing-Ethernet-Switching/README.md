# Lab 05 – Analyzing Ethernet Switching

## Overview
This lab explores how Ethernet switches learn MAC addresses and forward frames within a LAN using Cisco Packet Tracer.

## Topology
- 2 × Cisco 2960 Switches (SW1 and SW2)
- 4 × PCs
- Ethernet connections between PCs and switches
- Inter-switch connection

## Objectives
- Observe ARP and ICMP traffic in Simulation Mode
- Understand dynamic MAC address learning
- Examine MAC address tables on SW1 and SW2
- Identify locally learned and remotely learned MAC addresses
- Clear dynamic MAC address table entries

## Concepts Learned

### MAC Address Learning
A switch learns the source MAC address of an incoming Ethernet frame and associates it with the port where the frame was received.

### MAC Address Table
The switch uses its MAC address table to determine the outgoing port for a known destination MAC address.

### Unknown Unicast and Broadcast Forwarding
When the destination MAC address is not known, the switch floods the frame through other ports in the same VLAN. ARP requests are broadcast to discover a device's MAC address.

## Verification
The MAC address tables were inspected using:

```text
show mac address-table
```

Dynamic MAC address entries were cleared using:

```text
clear mac address-table dynamic
```

## Screenshots
See the `screenshots` folder for the topology, Simulation Mode events, MAC address tables, and cleared table evidence.

## Tools
Cisco Packet Tracer

## Learning Source
Jeremy’s IT Lab – Ethernet LAN Switching
