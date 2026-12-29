# Enterprise-Network-Segmentation-ASA-Firewall-Integration-Lab

## Objective

This project demonstrates the design, implementation, and validation of a segmented enterprise network using Cisco ASA firewall technology and Cisco switching infrastructure.
The architecture uses VLAN segmentation, centralized inter-VLAN routing, and firewall access control policies to restrict unauthorized communication between network segments.
The project applies Zero Trust security principles, including least-privilege network access, restricted administrative access, and limiting lateral movement.
The network provides connectivity for a separate Proxmox virtualization environment hosting Active Directory, security monitoring, and cybersecurity testing workloads.

## Network Security Architecture
<img width="1536" height="1024" alt="Designer" src="https://github.com/user-attachments/assets/9b4e8089-c03d-47c3-99b9-887b14226128" />

### Architecture Overview

This architecture demonstrates enterprise network segmentation
using a Cisco ASA firewall and Cisco switch stack.

The Cisco ASA provides centralized inter-VLAN routing and
enforces access control policies between network segments.

The Cisco switch stack operates at Layer 2, providing VLAN-based
connectivity to physical and virtual infrastructure.

An 802.1Q trunk connects the Cisco ASA to the switch stack,
using VLAN 99 as the native VLAN.

The network is segmented into four primary security zones:

- VLAN 90: Servers and infrastructure services
- VLAN 99: Infrastructure management
- VLAN 170: Security testing environment
- VLAN 200: User workstations

The Proxmox virtualization environment connects through
a VLAN trunk, allowing virtual machines to participate
in their assigned network segments.

### Security Design Principles

The architecture supports Zero Trust principles through:

- Network segmentation
- Least-privilege network access
- Restricted infrastructure management
- Firewall-controlled inter-VLAN communication
- Reduced opportunities for lateral movement

All inter-VLAN traffic is routed through the Cisco ASA,
where configured firewall policies determine which
communications are permitted or denied.


### VLAN Design

| VLAN    |Purpose                       |
|---------|------------------------------|
|90       | Servers                      |
|99       | Infrastructure Management    |
|170      | Security Testing / Kali      |
|200      | users Workstations           |

### Cisco ASA Configuration
- VLAN subinterfaces
- 802.1Q trunking
- Inter-VLAN routing
- Access Control Lists
- Firewall inspection
- Management access restrictions

### Cisco Switch Stack
- Layer 2 switching
- VLAN configuration
- Trunk ports
- Access ports
- Switch stack management
- Connectivity verification

## Firewall & Security Policies

The Cisco ASA acts as the central security
enforcement point for inter-VLAN communication.

Implemented security controls include:

- Firewall-controlled inter-VLAN routing
- Access Control Lists (ACLs)
- Restricted administrative access
- Segmentation between user and server networks
- Isolation of security testing environments
- Controlled access to infrastructure management

These controls reduce unauthorized access
and limit potential lateral movement.

## Security Validation

The following tests are used to validate
network segmentation and firewall enforcement.

| Test | Expected Result | Actual Result |
|------|-----------------|---------------|
| VLAN 200 → VLAN 90 | Denied unless authorized only admin computer | successful |
| VLAN 99 → ASA Management | Authorized access only | successful |
| VLAN 170 → VLAN 90 | Restricted by ACL | successful |
| VLAN 200 → Internet | Allowed | successful |
| ASA Packet-Tracer | Matches configured policy | successful |



This ensures:
- Only the admin workstation can reach management networks
- Other devices in VLAN200 cannot access internal subnets
- Internet access remains available


### Tools Used
- Cisco ASA CLI to configure the device and create rules and Vlans
- L2 Switch CLI to configure the device and create rules and tagged ports
- Windows CMD to test connectivies between devices
- Packet-tracer to troubleshoot dropping packets
- ARP inspection
- VLAN and trunk verification


*Ref 1: Network Diagram*





