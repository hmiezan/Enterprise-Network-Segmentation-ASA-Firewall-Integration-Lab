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
The Cisco ASA serves as the central routing and security enforcement point for the lab environment.

The firewall was configured to provide:

- VLAN subinterfaces: Logical interfaces supporting segmented networks.
- 802.1Q trunking: Connectivity between the Cisco ASA and Cisco switch stack, using native VLAN 99.
- Inter-VLAN routing: Centralized routing between VLANs 90, 99, 170, and 200.
- Access Control Lists: Rules controlling authorized communication between network segments.
- Firewall inspection: Stateful inspection of permitted traffic.
- Management restrictions: Administrative access restricted to authorized systems.

Technical validation:
Commands used to investigate and verify the configuration:
- show interface ip brief
- show route
- show access-list
- show running-config access-group
- packet-tracer input <interface> tcp <source-ip> X.X.X.X <destination-ip> 443

### Cisco Switch Stack
The Cisco switch stack provides Layer 2 connectivity between the Cisco ASA firewall, Proxmox virtualization environment, physical servers, and user workstations.
The switching infrastructure supports:

- VLAN configuration: Logical separation of network segments.
- 802.1Q trunking: Transporting multiple VLANs between network devices.
- Access ports: Assigning endpoint devices to designated VLANs.
- Native VLAN: VLAN 99 configured on the ASA uplink.
- Switch stack management: Centralized management of the stacked switches.
- Connectivity validation: Verification of VLAN membership and trunk operation.

Technical validation:
- show vlan brief
- show interfaces trunk
- show interfaces status
- show switch
- show mac address-table

## Firewall & Security Policies

The network architecture follows a security-focused design in which communication between VLANs is controlled by Cisco ASA firewall policies.

Security controls include:

- Network segmentation :	Separate systems according to their functions
- Firewall ACLs: Restrict unauthorized inter-VLAN communication
- Management restrictions :	Limit administrative access
- Server network protection :	Control access to critical infrastructure
- Security testing isolation : Restrict communication from the Kali testing environment
- Traffic inspection	: Monitor and control permitted connections

Zero Trust Alignment

These controls support three important security principles:

- Least Privilege: Permit only necessary network communication.
- Assume Breach: Limit lateral movement between network segments.
- Verify Explicitly: Support controlled access, with identity verification provided by complementary authentication systems.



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


### Lessons Learned

This project gave me valuable hands-on experience in network
segmentation, Cisco ASA firewall configuration, and troubleshooting.

One of my biggest challenges was understanding how Layer 2
switching and Layer 3 routing work together. I learned how
to properly configure VLAN trunking, resolve routing conflicts,
and use firewall ACLs to control communication between networks.

More importantly, this lab helped me develop a stronger
security mindset by applying Zero Trust principles such as
least privilege, network isolation, and controlled access.





