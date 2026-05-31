# Enterprise-Network-Segmentation-ASA-Firewall-Integration-Lab

## Objective

This project had for  the design, configuration, and troubleshooting of a multi‑VLAN enterprise network using:
• 	Cisco ASA Firewall (core router & security boundary)
• 	Layer 2 access switching
• 	Windows endpoint (client device)
• 	ISP uplink (external connectivity)
The goal was to build a realistic enterprise environment with:
• 	Inter‑VLAN routing
• Active Directory domain services
• SIEM and security monitoring
• Virtualized infrastructure (Proxmox)
• Segmented Wi‑Fi networks
• Administrative access with least‑privilege
• Firewall‑centric routing and inspection (Cisco ASA)
• 	End‑to‑end troubleshooting and validation
This environment is designed to simulate a real SOC‑ready infrastructure while supporting hands‑on cybersecurity, networking, and systems administration practice.

### Skills Learned

**Networking
- VLAN design & segmentation
- 802.1Q trunking
- Inter‑VLAN routing
- Static routing
- ARP analysis
- DHCP design
  
**Firewall & Security
- ASA performs all inter‑VLAN routing
- ACLs enforce strict east‑west traffic control
- Admin VLAN  is the only network allowed to manage the ASA
- Management VLAN is reserved for infrastructure devices
- Server VLAN  hosts all critical services and logs

This ensures:
- Only the admin workstation can reach management networks
- Other devices in VLAN200 cannot access internal subnets
- Internet access remains available

  
**Proxmox Virtualization Layer

Design Goals
- Isolate hypervisor management from VM traffic
- Provide clean L2 networks for AD, SIEM, and lab workloads
- Support realistic enterprise segmentation
  
Implementation
- vmbr0 → Management (xxx.0/24)
- vmbr1 → Server/VM Network (xxxx/24)
- No IP assigned to VM bridge (vmbr1) to keep Proxmox isolated
- ASA provides gateway + routing for all VM networks

 Security Monitoring (SIEM) Capabilities
Collects logs from:
- Windows Server (AD DS)
- Proxmox host
- Firewall (ASA)
- Endpoints
 Supports:
- Syslog ingestion
- Windows Event Forwarding
- Network security monitoring
- Alerting and correlation
This creates a realistic SOC environment for detection engineering and incident response practice.

### Tools Used
- Cisco ASA CLI to configure the device and create rules and Vlans
- L2 Switch CLI to configure the device and create rules and tagged ports
- Windows CMD to test connectivies between devices
- Packet-tracer to troubleshoot dropping packets
- ARP inspection
- VLAN and trunk verification


## Steps

*Ref 1: Network Diagram*

<img width="605" height="478" alt="Digram for Port Folio" src="https://github.com/user-attachments/assets/683f8721-1ba8-416e-9fa2-197ef1451336" />



*Ref 2:L2 Switch as Pure Layer 2

Removed L3 IPs from VLANs  to avoid dual‑router conflicts:

<img width="234" height="58" alt="Aruba" src="https://github.com/user-attachments/assets/e6dbb3db-ef2a-41f9-9d12-2df8bcc2ad08" />

Configured trunking:
• 	Port 24 → Tagged for all VLANs (uplink to ASA)
• 	Access ports → Untagged in their respective VLANs



