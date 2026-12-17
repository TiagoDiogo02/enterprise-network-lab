# Enterprise Network Lab

## Project Overview

This project focuses on the design, implementation and configuration of an enterprise network using Cisco Packet Tracer.

The simulated network represents a fictional company divided into three departments and a dedicated server network. Its architecture uses VLAN segmentation to improve network organization, manage broadcast domains and support security policies.

## Network Departments

| Department | VLAN ID | Network Address | Default Gateway |
|---|---:|---|---|
| Administration | 10 | 192.168.10.0/26 | 192.168.10.1 |
| Engineering | 20 | 192.168.10.64/26 | 192.168.10.65 |
| Human Resources | 30 | 192.168.10.128/26 | 192.168.10.129 |
| Servers | 40 | 192.168.10.192/28 | 192.168.10.193 |

## Network Infrastructure

The simulated infrastructure includes:

- 1 Enterprise Router
- 1 ISP Router
- 2 Network Switches
- 6 Client PCs
- 1 Server

## Technologies and Concepts

- IPv4 Addressing and Subnetting
- Virtual Local Area Networks (VLANs)
- IEEE 802.1Q Trunking
- Router-on-a-Stick
- Inter-VLAN Routing
- Dynamic Host Configuration Protocol (DHCP)
- Domain Name System (DNS)
- Access Control Lists (ACLs)
- Network Address Translation (NAT)

## Repository Structure


enterprise-network-lab/
├── configs/          # Router and switch configurations
├── docs/             # Technical documentation
├── packet-tracer/    # Cisco Packet Tracer project files
├── screenshots/      # Network diagrams and test evidence
├── README.md
└── project-description.txt


## Project Status

**Status: In Progress**

| Component | Status |
|---|---|
| Network planning and IP addressing | Completed |
| Physical topology | Completed |
| VLAN configuration | Completed |
| 802.1Q trunk configuration | Completed |
| Inter-VLAN routing | Completed |
| Static IP configuration | Completed |
| Connectivity testing | Initial tests completed |
| ACL configuration | Planned |
| DHCP configuration | Planned |
| DNS configuration | Planned |
| NAT and Internet connectivity | Planned |

## Documentation

The technical report is available in [`docs/technical-report.docx`](docs/technical-report.docx).

## Simulation

The Cisco Packet Tracer project is available in [`packet-tracer/enterprise-network.pkt`](packet-tracer/enterprise-network.pkt).