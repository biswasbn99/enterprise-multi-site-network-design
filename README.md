# Inspire IT Solutions: Enterprise Multi-Site Network Design

![Course](https://img.shields.io/badge/Course-CSC%20465-00599C?style=flat-square)
![Simulation](https://img.shields.io/badge/Simulation-Cisco%20Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-3--Tier%20%7C%20Collapsed%20Core-2EA44F?style=flat-square)
![Security](https://img.shields.io/badge/Security-IPsec%20VPN%20%7C%20SSL%20VPN%20%7C%20ACLs%20%7C%20WPA3-D73A49?style=flat-square)

A secure, scalable multi-site enterprise network design and Cisco Packet Tracer simulation for **Inspire IT Solutions**, a mid-sized software company with a Dhaka headquarters, a Chattogram branch office, and a distributed remote engineering team across Bangladesh.

**Course:** CSC 465: Data Communication & Computer Networks
**Platform:** Cisco Packet Tracer

---

## Table of Contents

1. [Overview](#overview)
2. [Objectives](#objectives)
3. [Capacity Planning](#capacity-planning)
4. [Network Architecture](#network-architecture)
5. [Hardware Inventory](#hardware-inventory)
6. [IP Addressing](#ip-addressing)
7. [WAN and VPN Design](#wan-and-vpn-design)
8. [Security and Access Control](#security-and-access-control)
9. [Quality of Service](#quality-of-service)
10. [Topology Diagram](#topology-diagram)
11. [Simulation and Validation](#simulation-and-validation)
12. [Design Notes and Open Items](#design-notes-and-open-items)
13. [Key Features](#key-features)

---

## Overview

The design connects headquarters, a branch office, and remote staff through a segmented, secure, and expandable network. It combines:

- A three-tier hierarchical campus network at Dhaka HQ
- A collapsed-core design at the Chattogram branch
- VLAN-based departmental segmentation
- IPv4 VLSM subnetting with a 20% growth buffer
- An IPv6 dual-stack addressing plan
- Site-to-site IPsec VPN between the two offices
- Remote-access VPN for distributed developers
- Extended ACLs protecting the data center
- Segmented corporate and guest wireless
- CBWFQ-based Quality of Service

**Goal:** a manageable network that supports current operations and absorbs about two years of growth.

## Objectives

1. Build a hierarchical, modular network for multiple locations.
2. Isolate departmental traffic with VLANs.
3. Use VLSM to make efficient use of IPv4 space.
4. Define an IPv6 plan for future migration.
5. Secure Dhaka to Chattogram traffic with IPsec VPN.
6. Provide secure remote access for distributed engineers.
7. Restrict access to critical resources with ACLs.
8. Prioritize traffic with QoS.
9. Leave room for organizational growth.

## Capacity Planning

Each department's host count includes a **20% growth allowance**.

| Location | Zone | Current | Planned (+20%) | Function |
|---|---|---:|---:|---|
| Dhaka HQ | Administration | 20 | 24 | Executive and administrative operations |
| Dhaka HQ | Development | 50 | 60 | Software engineering |
| Dhaka HQ | Testing (QA) | 30 | 36 | QA and test environments |
| Dhaka HQ | Central Data Center | Servers | Scalable | Code repositories, build systems, shared apps |
| Chattogram | Sales & Marketing | 20 | 24 | Client acquisition and marketing |
| Chattogram | Customer Support | 30 | 36 | Helpdesk and customer service |
| Chattogram | Local Storage Array | NAS | Scalable | Local storage and backup |
| Remote | Distributed Developers | 10 | 12+ | Secure access to corporate resources |

## Network Architecture

### Dhaka HQ: Three-Tier Hierarchy

| Layer | Responsibilities |
|---|---|
| **Core** | High-speed backbone between distribution switches; redundant paths for availability |
| **Distribution** | Inter-VLAN routing, departmental ACLs, QoS classification, routing policy and boundary control |
| **Access** | Endpoint, printer, and AP connectivity; 802.1Q trunking; port security and Layer 2 protections |

### Chattogram: Collapsed Core

Core and distribution roles are merged into multilayer switching to reduce hardware and operating cost, while VLANs keep departments logically separate. The branch provides inter-VLAN routing, traffic isolation, ACL control, local storage access, and a secure path to Dhaka HQ.

## Hardware Inventory

| Device | Model | Role |
|---|---|---|
| Edge Gateway Router | Cisco ISR 4331/K9 | WAN, VPN termination, perimeter control |
| Core/Distribution Switch | Cisco Catalyst 3650-24TS-E | Layer 3 routing and aggregation |
| Access Switch | Cisco Catalyst 2960 Plus | Endpoint connectivity, Layer 2 switching |
| Wireless Access Point | Cisco Aironet 1852i | Enterprise Wi-Fi |
| Wireless LAN Controller | Cisco WLC 3504 | Centralized wireless management |

## IP Addressing

### IPv4 VLSM Allocation

**Primary block:** `192.168.12.0/24`, with a supplementary block `192.168.13.0/24` for infrastructure subnets. The primary block is fully consumed by the five departmental subnets, which is why the Data Center and NAS use the second block.

| Site | Department | VLAN | Required Hosts | Prefix | Usable Hosts | Network |
|---|---|---:|---:|---|---:|---|
| Dhaka HQ | Development | 20 | 60 | /26 | 62 | `192.168.12.0/26` |
| Dhaka HQ | Testing (QA) | 30 | 36 | /26 | 62 | `192.168.12.64/26` |
| Chattogram | Customer Support | 60 | 36 | /26 | 62 | `192.168.12.128/26` |
| Dhaka HQ | Administration | 10 | 24 | /27 | 30 | `192.168.12.192/27` |
| Chattogram | Sales & Marketing | 50 | 24 | /27 | 30 | `192.168.12.224/27` |
| Dhaka HQ | Central Data Center | 40 | Scalable | /28 | 14 | `192.168.13.0/28` |
| Chattogram | Local Storage Array | 65 | Scalable | /29 | 6 | `192.168.13.16/29` |
| Remote | SSL VPN Client Pool | n/a | 12+ | /24 | 254 | `10.10.12.0/24` |

### Subnet Details

| Network | Mask | Usable Range | Broadcast |
|---|---|---|---|
| `192.168.12.0/26` | 255.255.255.192 | .1 – .62 | .63 |
| `192.168.12.64/26` | 255.255.255.192 | .65 – .126 | .127 |
| `192.168.12.128/26` | 255.255.255.192 | .129 – .190 | .191 |
| `192.168.12.192/27` | 255.255.255.224 | .193 – .222 | .223 |
| `192.168.12.224/27` | 255.255.255.224 | .225 – .254 | .255 |
| `192.168.13.0/28` | 255.255.255.240 | .1 – .14 | .15 |
| `192.168.13.16/29` | 255.255.255.248 | .17 – .22 | .23 |

### IPv6 Addressing

**Prefix:** `2001:DB8:12::/48` (documentation range; replace with a production allocation). Each VLAN receives a `/64`, and the subnet ID mirrors the VLAN ID.

| Site | Network | VLAN | Prefix |
|---|---|---:|---|
| Dhaka HQ | Administration | 10 | `2001:DB8:12:10::/64` |
| Dhaka HQ | Development | 20 | `2001:DB8:12:20::/64` |
| Dhaka HQ | Testing (QA) | 30 | `2001:DB8:12:30::/64` |
| Dhaka HQ | Central Data Center | 40 | `2001:DB8:12:40::/64` |
| Chattogram | Sales & Marketing | 50 | `2001:DB8:12:50::/64` |
| Chattogram | Customer Support | 60 | `2001:DB8:12:60::/64` |
| Chattogram | Local Storage Array | 65 | `2001:DB8:12:65::/64` |
| Both sites | Guest Wireless | 70 | `2001:DB8:12:70::/64` |

## WAN and VPN Design

### WAN Selection

| Option | Considered | Selected |
|---|:---:|:---:|
| Dedicated point-to-point leased line | Yes | No |
| MPLS | Yes | No |
| **Site-to-site IPsec VPN over business broadband** | Yes | **Yes** |

IPsec over broadband gives encrypted inter-office traffic at lower recurring cost and with flexibility in ISP choice.

### Site-to-Site IPsec

**Phase 1 (IKE/ISAKMP)**

| Parameter | Value |
|---|---|
| Encryption | AES-256 |
| Integrity | SHA-256 |
| Authentication | Pre-shared key |
| Diffie-Hellman | Group 14 (2048-bit) |
| SA lifetime | 86,400 s |

**Phase 2 (IPsec)**

| Parameter | Value |
|---|---|
| Protocol | ESP |
| Encryption | AES |
| Integrity | HMAC-SHA-256 |
| Traffic selection | Crypto ACL |
| Purpose | Secure inter-office communication |

The crypto ACL defines which internal subnets are protected by the tunnel.

### Remote-Access VPN

- Dynamic client address assignment from `10.10.12.0/24`
- Encrypted remote sessions
- Access limited to authorized corporate resources under policy

> SSL VPN support depends on the selected gateway and the simulation environment.

## Security and Access Control

### VLAN Segmentation

| VLAN | Network | Location |
|---:|---|---|
| 10 | Administration | Dhaka HQ |
| 20 | Development | Dhaka HQ |
| 30 | Testing (QA) | Dhaka HQ |
| 40 | Central Data Center | Dhaka HQ |
| 50 | Sales & Marketing | Chattogram |
| 60 | Customer Support | Chattogram |
| 65 | Local Storage Array | Chattogram |
| 70 | Guest Wireless | Both sites |

### Data Center Access Policy

| Source | Destination | Policy |
|---|---|---|
| Administration (VLAN 10) | Data Center (VLAN 40) | Permit |
| Development (VLAN 20) | Data Center (VLAN 40) | Permit |
| Testing (VLAN 30) | Data Center (VLAN 40) | Deny |
| Guest (VLAN 70) | Data Center (VLAN 40) | Deny |
| All other networks | Data Center (VLAN 40) | Deny (default) |

### Extended ACL (Cisco IOS)

```ios
ip access-list extended DATA_CENTER_FIREWALL
 remark Permit Administration to Data Center
 permit ip 192.168.12.192 0.0.0.31 192.168.13.0 0.0.0.15
 remark Permit Development to Data Center
 permit ip 192.168.12.0 0.0.0.63 192.168.13.0 0.0.0.15
 remark Deny all other traffic to Data Center
 deny ip any 192.168.13.0 0.0.0.15
 remark Permit all remaining traffic
 permit ip any any
exit

! Apply on the Data Center VLAN gateway (outbound)
interface Vlan40
 ip access-group DATA_CENTER_FIREWALL out
exit
```

If inter-VLAN routing is done by the router (router-on-a-stick), apply the ACL outbound on the VLAN 40 subinterface (for example `GigabitEthernet0/0/0.40`) instead of the SVI.

### Wireless Security

- Separate corporate and guest SSIDs, each mapped to its own VLAN
- Guest access blocked from internal resources
- WPA3 where supported by the AP and controller software (verify versions)
- Centralized AP management through the WLC

## Quality of Service

CBWFQ allocates bandwidth by traffic class.

| Class | Priority | Examples |
|---|---|---|
| Critical business | High | Enterprise apps and services |
| Voice and video | High | VoIP, video conferencing |
| Development | Medium–High | Code repositories, dev tools |
| General office | Medium | Email, administrative apps |
| Guest internet | Low | Guest browsing |

**Aims:** lower latency for time-sensitive traffic, bandwidth shaped to business priority, no starvation by non-critical traffic, and better behavior under congestion.

## Topology Diagram

[View the network topology on Lucidchart](https://lucid.app/lucidchart/5812536b-1e8c-47ea-b60f-5fec269e592f/edit?invitationId=inv_436c4496-539e-48d8-bd87-4c4686097a27&page=0_0#)

The diagram shows the three-tier design at Dhaka, the collapsed core at Chattogram, VLAN segmentation, data center connectivity, the inter-office IPsec tunnel, and remote-access VPN.

## Simulation and Validation

The design is built and tested in **Cisco Packet Tracer**. Planned validation areas:

- [ ] VLAN creation and assignment
- [ ] 802.1Q trunking
- [ ] Inter-VLAN routing
- [ ] IPv4 VLSM and IPv6 addressing
- [ ] Static or dynamic routing
- [ ] ACL filtering (data center policy)
- [ ] Site-to-site IPsec VPN (subject to simulator support)
- [ ] QoS policy (subject to simulator support)
- [ ] End-to-end connectivity tests

Packet Tracer does not model every device in the inventory (for example the WLC 3504 and some VPN or QoS features), so equivalent or simplified devices may be used in the simulation.

## Design Notes and Open Items

- **Guest VLAN 70 has no IPv4 subnet yet.** The next free block in `192.168.13.0/24` (for example `192.168.13.32/27`) could be assigned, or one guest subnet per site.
- **Subnets are not summarizable per site.** Dhaka and Chattogram subnets are interleaved in `192.168.12.0/24`, so routes and crypto ACL entries must list each subnet individually.
- **IPv6 prefix is a placeholder.** Replace `2001:DB8:12::/48` with a real allocation before deployment.
- **Phase 2 AES key length** should be set explicitly (for example `esp-aes 256`) to match Phase 1.

## Key Features

| Feature | Description |
|---|---|
| Multi-site connectivity | Dhaka HQ and Chattogram branch linked securely |
| Hierarchical architecture | Three-tier campus at HQ |
| Collapsed core | Cost-efficient branch design |
| VLAN segmentation | Isolated departmental networks |
| VLSM | Efficient IPv4 allocation |
| IPv6 dual stack | Structured plan for future migration |
| Site-to-site VPN | Encrypted inter-office traffic |
| Remote-access VPN | Secure access for distributed developers |
| Extended ACLs | Protected data center resources |
| Wireless segmentation | Separate corporate and guest traffic |
| QoS | Business-critical traffic prioritized |
| Scalability | 20% capacity buffer per department |
