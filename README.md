# Enterprise Multi-Site Network Design: Inspire IT Solutions

![Course](https://img.shields.io/badge/Course-CSC%20465%3A%20Data%20Communication%20%26%20Computer%20Networks-00599C?style=flat-square)
![Simulator](https://img.shields.io/badge/Simulation-Cisco%20Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-3--Tier%20Hierarchical%20%26%20Collapsed%20Core-2EA44F?style=flat-square)
![Security](https://img.shields.io/badge/Security-IPsec%20VPN%20%7C%20SSL%20VPN%20%7C%20ACLs%20%7C%20WPA3-D73A49?style=flat-square)

A production-oriented enterprise network architecture and simulation designed for **Inspire IT Solutions**, a mid-sized software engineering firm operating across **Dhaka Headquarters**, **Chattogram Branch Office**, and a **distributed remote engineering team** in Bangladesh.

---

## 📋 Table of Contents
- [Project Overview](#-project-overview)
- [Organizational Requirements & Constraints](#-organizational-requirements--constraints)
- [Network Architecture & Hardware Inventory](#-network-architecture--hardware-inventory)
- [IP Addressing & Subnetting Plan (VLSM & IPv6)](#-ip-addressing--subnetting-plan-vlsm--ipv6)
- [Inter-Office WAN & VPN Architecture](#-inter-office-wan--vpn-architecture)
- [Security Hardening & Access Control](#-security-hardening--access-control)
- [Wireless LAN (WLAN) Design](#-wireless-lan-wlan-design)
- [QoS Optimization & Telemetry](#-qos-optimization--telemetry)
- [Simulation Verification & Diagnostic Tests](#-simulation-verification--diagnostic-tests)
- [Engineering Knowledge Profile (KPA) Mapping](#-engineering-knowledge-profile-kpa-mapping)
- [Repository Structure](#-repository-structure)
- [Author & Academic Information](#-author--academic-information)

---

## 🎯 Project Overview

Modern software organizations require isolated broadcast domains, deterministic bandwidth allocation, and encrypted wide-area communication rather than flat, unsegmented local networks. This project delivers a complete end-to-end networking blueprint covering physical/logical topology design, Variable Length Subnet Masking (VLSM), IPv6 dual-stack readiness, Site-to-Site IPsec tunnels, Remote Access SSL VPN gateways, stateful ACL firewalls, enterprise wireless segmentation, and Class-Based Weighted Fair Queuing (CBWFQ).

* **Interactive Topology Diagram:** [View on Lucidchart](https://lucid.app/lucidchart/5812536b-1e8c-47ea-b60f-5fec269e592f/edit?invitationId=inv_436c4496-539e-48d8-bd87-4c4686097a27&page=0_0#)

---

## 🏢 Organizational Requirements & Constraints

The infrastructure is engineered to satisfy the operational requirements of two corporate hubs and remote personnel, incorporating a **mandatory 20% capacity buffer** across every department to support two years of projected scaling:

| Location | Department / Zone | Base Devices | 2-Year Target (+20%) | Primary Function |
| :--- | :--- | :---: | :---: | :--- |
| **Dhaka (HQ)** | Administrative Department | 20 | 24 | Executive & administrative workstations |
| **Dhaka (HQ)** | Development Department | 50 | 60 | High-throughput software engineering nodes |
| **Dhaka (HQ)** | Testing Department | 30 | 36 | Isolated QA & testing execution environments |
| **Dhaka (HQ)** | Central Data Center | Servers | Scalable | Code repositories, build engines, & shared apps |
| **Chattogram** | Sales & Marketing | 20 | 24 | Client acquisition & digital asset management |
| **Chattogram** | Customer Support | 30 | 36 | High-concurrency external helpdesk operations |
| **Chattogram** | Local Storage Array | NAS | Scalable | On-premise snapshots & localized branch data |
| **Remote (BD)** | Distributed Developers | 10 | 12+ | External remote access to Dhaka Data Center |

---

## 🏗️ Network Architecture & Hardware Inventory

### Topographical Design
* **Dhaka Headquarters (Three-Tier Hierarchical Campus LAN):**
  * **Core Layer:** High-speed, low-latency packet switching across the enterprise spine with minimal packet-inspection overhead.
  * **Distribution Layer:** Handles inter-VLAN routing, ACL policy enforcement, QoS markings, and path redundancy.
  * **Access Layer:** Connects end-user workstations and wireless access points while enforcing IEEE 802.1Q VLAN tagging and Layer 2 port security.
* **Chattogram Branch Office (Collapsed Core/Distribution Layout):** A cost-optimized architecture combining core and distribution functions on multi-layer switching hardware while maintaining full departmental fault isolation.

### Enterprise Hardware Inventory
* **Edge Gateway Routers (`Cisco ISR 4331/K9`):** Deployed at Dhaka and Chattogram perimeters for WAN termination, stateful ACL filtering, and hardware-accelerated IPsec encryption.
* **Core/Distribution Switches (`Cisco Catalyst 3650-24TS-E`):** Multi-layer switches performing line-rate Layer 3 inter-VLAN routing.
* **Access Layer Switches (`Cisco Catalyst 2960 Plus`):** Managed Layer 2 switches supporting 802.1Q trunking and sticky MAC address security.
* **Enterprise Wireless (`Cisco Aironet 1852i APs` & `WLC 3504`):** Ceiling-mounted dual-band access points managed centrally to separate internal staff and guest traffic.

---

## 🌐 IP Addressing & Subnetting Plan (VLSM & IPv6)

### IPv4 VLSM Allocation (`192.168.12.0/24` Base & Data Center Block)
Variable Length Subnet Masking (VLSM) eliminates address wastage while accommodating the 20% two-year expansion requirement:

| Site | Department / Segment | VLAN | Base Hosts | Required (+20%) | Subnet Mask | Usable Hosts | Assigned Network / Range |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Dhaka HQ** | Development | VLAN 20 | 50 | 60 | `/26` | 62 | `192.168.12.0/26` (`192.168.12.1 – .62`) |
| **Dhaka HQ** | Testing (QA) | VLAN 30 | 30 | 36 | `/26` | 62 | `192.168.12.64/26` (`192.168.12.65 – .126`) |
| **Chattogram** | Customer Support | VLAN 60 | 30 | 36 | `/26` | 62 | `192.168.12.128/26` (`192.168.12.129 – .190`) |
| **Dhaka HQ** | Administration | VLAN 10 | 20 | 24 | `/27` | 30 | `192.168.12.192/27` (`192.168.12.193 – .222`) |
| **Chattogram** | Sales & Marketing | VLAN 50 | 20 | 24 | `/27` | 30 | `192.168.12.224/27` (`192.168.12.225 – .254`) |
| **Dhaka HQ** | Central Data Center | VLAN 40 | Servers | — | `/28` | 14 | `192.168.13.0/28` (`192.168.13.1 – .14`) |
| **Chattogram** | Local Storage Array | VLAN 65 | NAS | — | `/29` | 6 | `192.168.13.16/29` (`192.168.13.17 – .22`) |
| **Remote** | SSL VPN Client Pool | — | 10 | 12+ | `/24` | 254 | `10.10.12.0/24` (Dynamic Pool) |

### Companion IPv6 Structural Strategy (`2001:DB8:INSPIRE::/48`)
To ensure seamless long-term migration without structural rewrites, a dual-stack `/64` per-VLAN plan is mapped across both sites:
* **Dhaka Internal Block (`2001:DB8:INSPIRE:0000::/52`):**
  * Administration (VLAN 10): `2001:DB8:INSPIRE:0010::/64`
  * Development (VLAN 20): `2001:DB8:INSPIRE:0020::/64`
  * Testing (VLAN 30): `2001:DB8:INSPIRE:0030::/64`
  * Central Data Center (VLAN 40): `2001:DB8:INSPIRE:0040::/64`
* **Chattogram Internal Block (`2001:DB8:INSPIRE:1000::/52`):**
  * Sales & Marketing (VLAN 50): `2001:DB8:INSPIRE:1050::/64`
  * Customer Support (VLAN 60): `2001:DB8:INSPIRE:1060::/64`
  * Local Storage Array (VLAN 65): `2001:DB8:INSPIRE:1065::/64`
* **Universal Guest Wireless (`VLAN 70`):** `2001:DB8:INSPIRE:7000::/64`

---

## 🔗 Inter-Office WAN & VPN Architecture

After evaluating Dedicated Point-to-Point Leased Lines and MPLS against cost, scalability, and ISP redundancy criteria, **Site-to-Site IPsec VPN over Business Broadband** was selected to connect Dhaka and Chattogram.

* **ISAKMP Phase 1 Policy:**
  * **Encryption:** AES-256
  * **Integrity Hash:** SHA-256
  * **Authentication:** Pre-Shared Secret Keys (PSK)
  * **Key Exchange:** Diffie-Hellman Group 14 (2048-bit)
  * **SA Lifetime:** `86,400` seconds (24 hours)
* **IPsec Phase 2 Transform Set:**
  * **Protocol & Cipher:** Encapsulating Security Payload (`esp-aes` + `esp-sha256-hmac`)
  * **Crypto ACL:** Intercepts inter-office subnet traffic between Dhaka and Chattogram and routes it exclusively through the encrypted WAN tunnel.

---

## 🛡️ Security Hardening & Access Control

### 1. Data Center Edge Firewall (Extended ACLs)
Extended Access Control Lists on the Dhaka gateway restrict access to the core server subnet (`192.168.13.0/28`), allowing Administration and Development workstations while blocking Testing and Guest subnets:

```ios
ip access-list extended DATA_CENTER_FIREWALL
 remark Permitting Admin workstation access
 permit ip 192.168.12.192 0.0.0.31 192.168.13.0 0.0.0.15
 remark Permitting Development engineering access
 permit ip 192.168.12.0 0.0.0.63 192.168.13.0 0.0.0.15
 remark Denying Testing and guest domains from server access
 deny ip any 192.168.13.0 0.0.0.15
 remark Permitting all other standard cross-site and outbound traffic
 permit ip any any
exit

interface GigabitEthernet0/0/0.40
 ip access-group DATA_CENTER_FIREWALL out
exit
