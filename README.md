# Office-Network-Upgrade

## Overview

The configuration of an office Local Area Network (LAN) using a network switch in Cisco Packet Tracer.

Three computers are connected to a central switch to enable communication and resource sharing within the same network.

## Network Configuration

| Device | IP Address  | Subnet Mask   |
| ------ | ----------- | ------------- |
| PC0    | 192.168.1.2 | 255.255.255.0 |
| PC1    | 192.168.1.3 | 255.255.255.0 |
| PC2    | 192.168.1.4 | 255.255.255.0 |

## Tools Used

- Cisco Packet Tracer

## Implementation

1. Open Cisco Packet Tracer.
2. Add one 2960 switch to the workspace.
3. Add three PCs (PC0, PC1, and PC2).
4. Connect all three PCs to the switch using Copper Straight-Through cables.
5. Click PC0 and navigate to **Desktop → IP Configuration**.
6. Select Static IP Configuration.
7. Assign IP address `192.168.1.2` and subnet mask `255.255.255.0`.
8. Configure PC1 with IP address `192.168.1.3` and subnet mask `255.255.255.0`.
9. Configure PC2 with IP address `192.168.1.4` and subnet mask `255.255.255.0`.
10. Verify that all PCs are connected to the switch.
11. Open the Command Prompt on PC0.
12. Enter the `ipconfig` command to check the IP configuration.
13. Use the `ping` command to test communication between the connected PCs.

## Testing

Check the IP configuration:

```bash
ipconfig
```

Test connectivity between PC0 and PC1:

```bash
ping 192.168.1.3
```

Test connectivity between PC0 and PC2:

```bash
ping 192.168.1.4
```

## Expected Output

- All three PCs are successfully connected to the switch.
- Each PC is assigned a unique static IP address.
- All devices belong to the same LAN.
- Successful ping responses verify communication between the PCs.

## Project File

Download the `.pkt` file from this repository and open it using Cisco Packet Tracer.

##
