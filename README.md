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


*Ref 2:L2 Switch as Pure Layer 2

Removed L3 IPs from VLANs  to avoid dual‑router conflicts:

<img width="234" height="58" alt="Aruba" src="https://github.com/user-attachments/assets/e6dbb3db-ef2a-41f9-9d12-2df8bcc2ad08" />

Configured trunking:
• 	Port 24 → Tagged for all VLANs (uplink to ASA)
• 	Access ports → Untagged in their respective VLANs



