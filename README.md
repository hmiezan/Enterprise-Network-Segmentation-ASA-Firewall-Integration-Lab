# Enterprise-Network-Segmentation-ASA-Firewall-Integration-Lab

## Objective

This project had for  the design, configuration, and troubleshooting of a multi‑VLAN enterprise network using:
• 	Cisco ASA Firewall (core router & security boundary)
• 	Aruba 2530 Switch (Layer 2 access switching)
• 	Windows endpoint (client device)
• 	ISP uplink (external connectivity)
The goal was to build a realistic enterprise environment with:
• 	Inter‑VLAN routing
• 	Firewall segmentation
• 	Management VLAN
• 	User VLANs
• 	Server VLAN
• 	Wi‑Fi integration
• 	NAT to the Internet
• 	End‑to‑end troubleshooting and validation
This lab mirrors real‑world enterprise architectures and showcases advanced troubleshooting, routing logic, and firewall policy design

### Skills Learned

**Networking
- VLAN design & segmentation
- 802.1Q trunking
- Inter‑VLAN routing
- Static routing
- ARP analysis
- DHCP design
  
**Firewall & Security
- Cisco ASA configuration
- NAT (PAT)
- Security levels
- Same-security traffic rules
- ACL design
- Network isolation (Wi‑Fi, servers, users)
  
**Professional Skills
- Documentation
- Enterprise architecture thinking
- Clean, scalable design


### Tools Used
- Cisco ASA CLI to configure the device and create rules and Vlans
- Aruba CLI to configure the device and create rules and tagged ports
- Windows CMD to test connectivies between devices
- Packet-tracer to troubleshoot dropping packets
- ARP inspection
- VLAN and trunk verification


## Steps

*Ref 1: Network Diagram*

<img width="829" height="793" alt="Public" src="https://github.com/user-attachments/assets/29375586-682b-4241-aba4-e4fd664feb6c" />




*Ref 2: Vlan configuration on the ASA

<img width="683" height="278" alt="vlans" src="https://github.com/user-attachments/assets/722d88f2-b51e-4913-bb05-47ce49a359cc" />


This allowed the ASA to perform inter‑VLAN routing and enforce security policies.


*Ref 3:Create a dedicated management VLAN used ONLY for: Managing the ASA, Managing the Aruba switch,Managing servers/VMs,Out‑of‑band access, Monitoring/SIEM tools (Security Onion, Wazuh, etc.)

This  will keeps management traffic isolated from user VLANs, guest VLANs, and attack simulations for future.

<img width="601" height="367" alt="ASA" src="https://github.com/user-attachments/assets/634f294c-a7c1-4e36-9bc7-fef8052def04" />

Allow ASDM/HTTPS/SSH from management VLAN

<img width="330" height="59" alt="99" src="https://github.com/user-attachments/assets/351375c8-8bd6-424e-8cee-4c754a5d545c" />











*Ref 4: Aruba Switch as Pure Layer 2

Removed L3 IPs from VLANs 99/200/210/212 to avoid dual‑router conflicts:

<img width="234" height="58" alt="Aruba" src="https://github.com/user-attachments/assets/e6dbb3db-ef2a-41f9-9d12-2df8bcc2ad08" />

Configured trunking:
• 	Port 24 → Tagged for all VLANs (uplink to ASA)
• 	Access ports → Untagged in their respective VLANs

*Ref 5 :Added NAT for internal networks and allow internet on Vlans

<img width="348" height="71" alt="Nat" src="https://github.com/user-attachments/assets/657eba63-81f5-46fc-89f1-043a27b93daa" />


