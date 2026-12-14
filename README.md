# Enterprise Multi-Site Network Design – Inspire IT Solutions

![Course](https://img.shields.io/badge/Course-CSC%20465%3A%20Data%20Communication%20%26%20Computer%20Networks-00599C?style=flat-square)
![Simulation](https://img.shields.io/badge/Simulation-Cisco%20Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-3--Tier%20Hierarchical%20%26%20Collapsed%20Core-2EA44F?style=flat-square)
![Security](https://img.shields.io/badge/Security-IPsec%20VPN%20%7C%20SSL%20VPN%20%7C%20ACLs%20%7C%20WPA3-D73A49?style=flat-square)

A comprehensive enterprise network design and Cisco Packet Tracer simulation developed for **Inspire IT Solutions**, a mid-sized software engineering company operating across three environments: **Dhaka Headquarters, Chattogram Branch Office, and a distributed remote engineering team** in Bangladesh.

The project focuses on designing a secure, scalable, reliable, and high-performance enterprise network using hierarchical network architecture, VLSM subnetting, IPv4/IPv6 dual-stack planning, site-to-site IPsec VPN, remote-access VPN, VLAN segmentation, access control policies, and Quality of Service (QoS).

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Project Objectives](#-project-objectives)
- [Organizational Requirements](#-organizational-requirements)
- [Network Architecture](#-network-architecture)
- [Hardware and Infrastructure Inventory](#-hardware-and-infrastructure-inventory)
- [IP Addressing and Subnetting Plan](#-ip-addressing-and-subnetting-plan)
  - [IPv4 VLSM Allocation](#1-ipv4-vlsm-allocation)
  - [IPv6 Addressing Strategy](#2-ipv6-addressing-strategy)
- [Inter-Office WAN and VPN Architecture](#-inter-office-wan-and-vpn-architecture)
- [Network Security and Access Control](#-network-security-and-access-control)
- [Quality of Service](#-quality-of-service-qos)
- [Network Topology Diagram](#-network-topology-diagram)
- [Simulation Environment](#-simulation-environment)
- [Key Features](#-key-features)

---

## 🎯 Project Overview

Modern enterprise environments require structured network segmentation, efficient IP address allocation, secure inter-office communication, and reliable access to centralized resources.

This project presents an enterprise-grade network infrastructure blueprint for Inspire IT Solutions, connecting its headquarters, branch office, and remote workforce through a secure and scalable network architecture.

The proposed infrastructure incorporates:

- Three-tier hierarchical campus network architecture at Dhaka HQ.
- Collapsed-core architecture at the Chattogram branch.
- VLAN-based departmental network segmentation.
- Variable Length Subnet Masking (VLSM) for efficient IPv4 allocation.
- IPv6 dual-stack addressing strategy for future scalability.
- Site-to-site IPsec VPN for encrypted inter-office communication.
- Remote-access VPN architecture for distributed employees.
- Extended Access Control Lists (ACLs) for network traffic filtering.
- Enterprise wireless network segmentation.
- Class-Based Weighted Fair Queuing (CBWFQ) for traffic prioritization.
- A mandatory 20% capacity buffer for projected departmental growth.

**Project Goal:** Design a secure, manageable, and scalable multi-site enterprise network that supports current business operations while accommodating future infrastructure expansion.

---

## 🎯 Project Objectives

The primary objectives of this project are:

1. Design a hierarchical and modular network infrastructure for multiple corporate locations.
2. Implement logical network segmentation to isolate departmental traffic.
3. Apply VLSM subnetting to optimize IPv4 address utilization.
4. Develop an IPv6 addressing strategy to support future network migration.
5. Establish secure communication between Dhaka and Chattogram using IPsec VPN.
6. Design remote-access connectivity for distributed engineering employees.
7. Implement ACL-based access restrictions to protect critical enterprise resources.
8. Improve network performance through traffic prioritization and QoS policies.
9. Provide a scalable architecture capable of supporting future organizational growth.

---

## 🏢 Organizational Requirements

The proposed infrastructure supports two physical office locations and a distributed remote engineering workforce.

A **20% growth allowance** is incorporated into the departmental host requirements to accommodate anticipated expansion over the next two years.

### Departmental Capacity Planning

| Location | Department / Network Zone | Current Devices | Projected Capacity (+20%) | Primary Function |
|---|---|---:|---:|---|
| Dhaka HQ | Administration | 20 | 24 | Executive and administrative operations |
| Dhaka HQ | Development | 50 | 60 | Software engineering and development |
| Dhaka HQ | Testing (QA) | 30 | 36 | Quality assurance and testing environments |
| Dhaka HQ | Central Data Center | Servers | Scalable | Code repositories, build systems, and shared applications |
| Chattogram | Sales & Marketing | 20 | 24 | Client acquisition and marketing operations |
| Chattogram | Customer Support | 30 | 36 | Customer service and helpdesk operations |
| Chattogram | Local Storage Array | NAS | Scalable | Localized data storage and backup |
| Remote (Bangladesh) | Distributed Developers | 10 | 12+ | Secure remote access to corporate resources |

---

## 🏗️ Network Architecture

The network follows a modular architecture designed to balance performance, scalability, security, and infrastructure cost.

### 1. Dhaka Headquarters – Three-Tier Hierarchical Architecture

The headquarters implements a traditional three-tier enterprise campus architecture.

**Core Layer**
- Provides high-speed connectivity between distribution switches.
- Handles enterprise backbone traffic.
- Ensures reliable and efficient inter-network communication.
- Supports redundant paths to improve availability.

**Distribution Layer**
- Performs inter-VLAN routing.
- Enforces departmental ACL policies.
- Implements QoS classification and traffic prioritization.
- Provides routing policies and network boundary control.

**Access Layer**
- Connects employee workstations, printers, and wireless access points.
- Implements IEEE 802.1Q VLAN trunking.
- Enforces Layer 2 security and port-security policies.
- Provides departmental network connectivity.

### 2. Chattogram Branch – Collapsed Core Architecture

The Chattogram branch adopts a collapsed core/distribution architecture to reduce hardware and operational costs.

Core and distribution functionalities are consolidated into multilayer switching infrastructure while maintaining logical departmental separation through VLANs.

This architecture provides:
- Inter-VLAN routing.
- Departmental traffic isolation.
- ACL-based access control.
- Connectivity to local storage infrastructure.
- Secure communication with Dhaka HQ.

---

## 🖥️ Hardware and Infrastructure Inventory

The following Cisco networking equipment forms the proposed infrastructure.

| Device | Model | Primary Responsibility |
|---|---|---|
| Edge Gateway Router | Cisco ISR 4331/K9 | WAN connectivity, VPN termination, and perimeter traffic control |
| Core/Distribution Switch | Cisco Catalyst 3650-24TS-E | Layer 3 routing and enterprise network aggregation |
| Access Switch | Cisco Catalyst 2960 Plus | End-device connectivity and Layer 2 switching |
| Wireless Access Point | Cisco Aironet 1852i | Enterprise wireless connectivity |
| Wireless LAN Controller | Cisco WLC 3504 | Centralized wireless management |

**Infrastructure Design Considerations:**
- Layer 3 switching for efficient inter-VLAN communication.
- Managed Layer 2 access switching.
- Centralized wireless management.
- Secure WAN connectivity between corporate sites.
- Expandable infrastructure to accommodate additional users and devices.

---

## 🌐 IP Addressing and Subnetting Plan

An organized IP addressing strategy is essential for maintaining network scalability, efficient routing, and logical segmentation.

The project uses IPv4 VLSM subnetting alongside a structured IPv6 dual-stack addressing plan.

### 1. IPv4 VLSM Allocation

**Primary IPv4 Address Block:** `192.168.12.0/24`

VLSM is applied to allocate appropriately sized subnets based on departmental host requirements, including the mandatory 20% expansion buffer.

#### Departmental IPv4 Allocation

| Site | Department | VLAN | Required Hosts | Subnet | Usable Hosts | Network Address |
|---|---|---:|---:|---|---:|---|
| Dhaka HQ | Development | 20 | 60 | /26 | 62 | `192.168.12.0/26` |
| Dhaka HQ | Testing (QA) | 30 | 36 | /26 | 62 | `192.168.12.64/26` |
| Chattogram | Customer Support | 60 | 36 | /26 | 62 | `192.168.12.128/26` |
| Dhaka HQ | Administration | 10 | 24 | /27 | 30 | `192.168.12.192/27` |
| Chattogram | Sales & Marketing | 50 | 24 | /27 | 30 | `192.168.12.224/27` |
| Dhaka HQ | Central Data Center | 40 | Scalable | /28 | 14 | `192.168.13.0/28` |
| Chattogram | Local Storage Array | 65 | Scalable | /29 | 6 | `192.168.13.16/29` |
| Remote | SSL VPN Client Pool | — | 12+ | /24 | 254 | `10.10.12.0/24` |

#### IPv4 Subnet Details

| Network | Subnet Mask | Usable IP Range | Broadcast Address |
|---|---|---|---|
| `192.168.12.0/26` | `255.255.255.192` | `.1 – .62` | `.63` |
| `192.168.12.64/26` | `255.255.255.192` | `.65 – .126` | `.127` |
| `192.168.12.128/26` | `255.255.255.192` | `.129 – .190` | `.191` |
| `192.168.12.192/27` | `255.255.255.224` | `.193 – .222` | `.223` |
| `192.168.12.224/27` | `255.255.255.224` | `.225 – .254` | `.255` |

**Additional Infrastructure Subnets:**

- Data Center: `192.168.13.0/28`
- Chattogram NAS: `192.168.13.16/29`
- Remote VPN Pool: `10.10.12.0/24`

> **Note:** The departmental allocations use the `192.168.12.0/24` block, while the Data Center and NAS networks use an additional `192.168.13.0/24` address block.

### 2. IPv6 Addressing Strategy

To support future network expansion and IPv6 migration, a structured dual-stack addressing strategy is proposed.

**IPv6 Prefix:** `2001:DB8:INSPIRE::/48` (documentation placeholder; replace with an assigned production prefix).

Each VLAN receives a dedicated `/64` subnet.

#### Dhaka Headquarters – IPv6 Allocation

| Department | VLAN | IPv6 Prefix |
|---|---:|---|
| Administration | 10 | `2001:DB8:INSPIRE:0010::/64` |
| Development | 20 | `2001:DB8:INSPIRE:0020::/64` |
| Testing (QA) | 30 | `2001:DB8:INSPIRE:0030::/64` |
| Central Data Center | 40 | `2001:DB8:INSPIRE:0040::/64` |

#### Chattogram Branch – IPv6 Allocation

| Department | VLAN | IPv6 Prefix |
|---|---:|---|
| Sales & Marketing | 50 | `2001:DB8:INSPIRE:1050::/64` |
| Customer Support | 60 | `2001:DB8:INSPIRE:1060::/64` |
| Local Storage Array | 65 | `2001:DB8:INSPIRE:1065::/64` |

#### Wireless Network – IPv6 Allocation

| Network | VLAN | IPv6 Prefix |
|---|---:|---|
| Guest Wireless | 70 | `2001:DB8:INSPIRE:7000::/64` |

---

## 🔗 Inter-Office WAN and VPN Architecture

Secure connectivity between Dhaka Headquarters and the Chattogram branch is essential for accessing centralized enterprise applications, development resources, and shared infrastructure.

### WAN Connectivity Selection

Three WAN connectivity options were considered:

- Dedicated Point-to-Point Leased Lines.
- Multiprotocol Label Switching (MPLS).
- Site-to-Site IPsec VPN over business broadband.

**Selected Approach: Site-to-Site IPsec VPN over Business Broadband**

This approach provides encrypted inter-office communication while reducing recurring connectivity costs and allowing flexibility in ISP selection.

### Site-to-Site IPsec VPN Configuration

#### Phase 1 – IKE/ISAKMP Parameters

| Parameter | Configuration |
|---|---|
| Encryption Algorithm | AES-256 |
| Integrity Algorithm | SHA-256 |
| Authentication | Pre-Shared Key (PSK) |
| Diffie-Hellman Group | Group 14 (2048-bit) |
| Security Association Lifetime | 86,400 seconds |

#### Phase 2 – IPsec Parameters

| Parameter | Configuration |
|---|---|
| Protocol | ESP |
| Encryption | AES |
| Integrity | SHA-256 HMAC |
| Traffic Selection | Crypto ACL |
| Tunnel Purpose | Secure inter-office communication |

The crypto ACL identifies the internal network traffic that must be protected by the IPsec tunnel.

### Remote-Access VPN

A dedicated remote-access VPN architecture is planned for distributed engineering employees.

- Dynamic VPN client address allocation.
- Dedicated VPN address pool: `10.10.12.0/24`.
- Encrypted remote communication.
- Controlled access to authorized corporate resources.
- Restricted access based on organizational security policies.

**Security Note:** SSL VPN implementation depends on the capabilities of the selected VPN gateway and simulation environment.

---

## 🛡️ Network Security and Access Control

Security is implemented through network segmentation, traffic filtering, controlled resource access, and secure communication channels.

### 1. Data Center Access Control – Extended ACL

The Central Data Center contains critical enterprise resources, including code repositories, build systems, and shared applications.

Access is restricted to authorized Administration and Development networks, while Testing and Guest networks are denied access.

**Security Policy:**

| Source Network | Destination | Access Policy |
|---|---|---|
| Administration (VLAN 10) | Data Center (VLAN 40) | Permit |
| Development (VLAN 20) | Data Center (VLAN 40) | Permit |
| Testing (VLAN 30) | Data Center (VLAN 40) | Deny |
| Guest (VLAN 70) | Data Center (VLAN 40) | Deny |
| Other Networks | Data Center (VLAN 40) | Deny by default |

#### Cisco IOS ACL Configuration

```ios
ip access-list extended DATA_CENTER_FIREWALL

 remark Permit Administration network access
 permit ip 192.168.12.192 0.0.0.31 192.168.13.0 0.0.0.15

 remark Permit Development network access
 permit ip 192.168.12.0 0.0.0.63 192.168.13.0 0.0.0.15

 remark Deny all other traffic destined for Data Center
 deny ip any 192.168.13.0 0.0.0.15

 remark Permit other traffic not destined for Data Center
 permit ip any any

exit

interface GigabitEthernet0/0/0.40
 ip access-group DATA_CENTER_FIREWALL out
exit
```

**ACL Implementation Notes:**
- The ACL is applied outbound on the Data Center VLAN subinterface.
- Administration and Development networks are explicitly authorized.
- All other sources are denied access to the specified Data Center subnet.
- Traffic destined for other networks is permitted by the final ACL entry.

### 2. VLAN-Based Network Segmentation

Separate VLANs are assigned to organizational departments to isolate broadcast domains and improve traffic management.

| VLAN ID | Department / Network | Location |
|---:|---|---|
| 10 | Administration | Dhaka HQ |
| 20 | Development | Dhaka HQ |
| 30 | Testing (QA) | Dhaka HQ |
| 40 | Central Data Center | Dhaka HQ |
| 50 | Sales & Marketing | Chattogram |
| 60 | Customer Support | Chattogram |
| 65 | Local Storage Array | Chattogram |
| 70 | Guest Wireless | Both Sites |

### 3. Wireless Network Security

The enterprise wireless infrastructure uses centrally managed Cisco Aironet access points and a Wireless LAN Controller.

Security considerations include:

- Separate corporate and guest wireless networks.
- VLAN-based wireless traffic isolation.
- WPA3 security where supported by the selected hardware.
- Centralized access point management.
- Restricted guest access to internal corporate resources.

**Implementation Note:** Actual WPA3 support must be verified against the selected AP and controller software versions.

---

## ⚡ Quality of Service (QoS)

Quality of Service is incorporated to prioritize business-critical network traffic and improve bandwidth utilization.

The proposed architecture uses **Class-Based Weighted Fair Queuing (CBWFQ)** to allocate bandwidth according to application requirements.

### QoS Traffic Classification

| Traffic Category | Priority | Example Applications |
|---|---|---|
| Critical Business Traffic | High | Enterprise applications and business-critical services |
| Voice and Video | High | VoIP and video conferencing |
| Development Traffic | Medium–High | Code repositories and development tools |
| General Office Traffic | Medium | Email and administrative applications |
| Guest Internet Traffic | Low | Guest browsing and non-business traffic |

The QoS policy aims to:
- Reduce latency for time-sensitive applications.
- Allocate bandwidth according to business priorities.
- Prevent non-critical traffic from consuming excessive bandwidth.
- Improve overall network performance during congestion.

---

## 🗺️ Network Topology Diagram

The logical and physical network topology illustrates the proposed connectivity between headquarters, the branch office, and remote employees.

**Interactive Network Topology:**

[View Inspire IT Solutions Network Topology on Lucidchart](https://lucid.app/lucidchart/5812536b-1e8c-47ea-b60f-5fec269e592f/edit?invitationId=inv_436c4496-539e-48d8-bd87-4c4686097a27&page=0_0#)

The topology demonstrates:
- Three-tier network architecture at Dhaka HQ.
- Collapsed-core network architecture at Chattogram.
- Departmental VLAN segmentation.
- Centralized Data Center connectivity.
- Inter-office IPsec VPN connectivity.
- Remote-access VPN connectivity.

---

## 🧪 Simulation Environment

The network design is developed and evaluated using Cisco Packet Tracer.

**Primary Simulation Platform:** Cisco Packet Tracer

The simulation environment is intended to demonstrate and validate the proposed network architecture, device connectivity, addressing, VLAN configuration, routing, and access control.

### Planned Configuration and Validation Areas

- VLAN creation and assignment.
- Inter-VLAN routing.
- IPv4 addressing and VLSM implementation.
- IPv6 addressing configuration.
- 802.1Q trunk configuration.
- Static or dynamic routing, as implemented.
- ACL-based traffic filtering.
- Site-to-site IPsec VPN configuration, subject to simulator support.
- End-to-end connectivity testing.
- QoS policy configuration, subject to device and simulator support.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| Multi-Site Connectivity | Connects Dhaka HQ and Chattogram branch |
| Hierarchical Architecture | Three-tier campus architecture at headquarters |
| Collapsed Core | Cost-efficient branch network architecture |
| VLAN Segmentation | Logical isolation of departmental networks |
| VLSM Subnetting | Efficient IPv4 address allocation |
| IPv6 Dual Stack | Structured IPv6 addressing for future expansion |
| Site-to-Site VPN | Encrypted communication between corporate locations |
| Remote-Access VPN | Secure remote connectivity for distributed developers |
| Extended ACLs | Controlled access to critical Data Center resources |
| Wireless Segmentation | Separate corporate and guest wireless traffic |
| QoS | Prioritization of business-critical network traffic |
| Scalability | 20% departmental capacity buffer for future growth |

---

**Project:** Enterprise Multi-Site Network Design – Inspire IT Solutions  
**Course:** CSC 465 – Data Communication & Computer Networks  
**Simulation Platform:** Cisco Packet Tracer  
**Network Architecture:** Three-Tier Hierarchical & Collapsed Core  
**Primary Technologies:** VLAN, VLSM, IPv4, IPv6, IPsec VPN, SSL VPN, ACL, QoS, WPA3

