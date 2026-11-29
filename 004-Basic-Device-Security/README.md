# Lab 04 – Basic Device Security

## Overview
This lab demonstrates basic security configuration on a Cisco router and switch using Cisco Packet Tracer.

## Devices Used
- Cisco 1941 Router (R1)
- Cisco 2960 Switch (SW1)
- 2 PCs

## Objectives
- Configure device hostnames
- Configure enable passwords and enable secret
- Enable password encryption
- Configure console and VTY line passwords
- Verify the running configuration
- Save the configuration to startup-config

## Security Configuration
The router and switch were configured with:
- Hostnames: R1 and SW1
- Enable password
- Enable secret
- `service password-encryption`
- Console and VTY login passwords

## Verification
The configurations were checked using `show running-config` and saved using:

```text
copy running-config startup-config
```

Both devices displayed the `[OK]` save confirmation.

## Screenshots
See the screenshots in the `screenshots` folder.

## Tools
Cisco Packet Tracer

## Learning Source
Jeremy’s IT Lab – Basic Device Security
