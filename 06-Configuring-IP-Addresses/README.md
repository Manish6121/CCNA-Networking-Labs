# CCNA Lab 06 – Configuring IP Addresses

## Overview
This lab focuses on configuring IPv4 addresses on router interfaces and end devices using Cisco Packet Tracer.

## Objectives
- Configure IPv4 addresses on router interfaces
- Understand subnet masks and network addressing
- Configure PC IP addresses and default gateways
- Enable router interfaces
- Verify network connectivity between LANs

## Network Addressing

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| R1 | G0/0 | 15.255.255.254 | 255.0.0.0 |
| R1 | G0/1 | 182.98.255.254 | 255.255.0.0 |
| R1 | G0/2 | 201.191.20.254 | 255.255.255.0 |
| PC1 | FastEthernet0 | 15.0.0.1 | 255.0.0.0 |
| PC2 | FastEthernet0 | 182.98.0.1 | 255.255.0.0 |
| PC3 | FastEthernet0 | 201.191.20.1 | 255.255.255.0 |

## Commands Used

```text
interface gigabitEthernet0/0
description Connected to SW1 - LAN 15.0.0.0
ip address 15.255.255.254 255.0.0.0
no shutdown
```

```text
show ip interface brief
copy running-config startup-config
```

## Key Learning
- IPv4 addressing and subnet masks
- Router interface configuration
- Default gateway configuration
- Inter-LAN communication
- Connectivity testing using ping

## Verification
Connectivity was tested using ping between PCs in different LANs.

## Tools
- Cisco Packet Tracer
- Cisco IOS CLI

## Lab Files
- Packet Tracer project: `06-Configuring-IP-Addresses.pkt`
- Screenshots: `Screenshots/`

## Progress
CCNA hands-on networking practice.
