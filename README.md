<div align="center">

# 🌐 Networking — Concepts & Packet Tracer Labs

### A hands-on collection of Cisco Packet Tracer simulations covering core networking concepts

[![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)](https://www.netacad.com/courses/packet-tracer)
[![Networking](https://img.shields.io/badge/Networking-Concepts-00ADEF?style=for-the-badge&logo=cloudflare&logoColor=white)](https://github.com)
[![File Type](https://img.shields.io/badge/File%20Type-.pkt-orange?style=for-the-badge)](https://github.com)
[![Topics](https://img.shields.io/badge/Topics-10%20Labs-green?style=for-the-badge)](https://github.com)

</div>

---

## 📋 Table of Contents

- [About](#-about)
- [Files Overview](#-files-overview)
- [Topics Covered](#-topics-covered)
- [How to Open](#-how-to-open)
- [Lab Details](#-lab-details)

---

## 🔍 About

This repository is a **personal learning archive** of networking concepts implemented as Cisco Packet Tracer (`.pkt`) simulation files. Each file is a self-contained lab focused on one specific networking topic — from foundational concepts like subnetting and static routing, all the way to security-focused topics like AAA, ACL, and port security.

> These are not production configurations — they are **concept-clearing labs** built to understand how networking protocols and security mechanisms work in a simulated environment.

---

## 📂 Files Overview

```
Networking/
│
├── Subnetting (both).pkt       # IP Subnetting — VLSM & CIDR
├── Static_Routing (NTS).pkt    # Static Routing configuration
├── rip.pkt                     # RIP — Routing Information Protocol
├── vlan.pkt                    # VLAN setup and inter-VLAN routing
├── WLAN.pkt                    # Wireless LAN configuration
├── Security Basics.pkt         # Foundational network security
├── sec_basic.pkt               # Security basics (extended lab)
├── PORT-SECURITY.pkt           # Switchport security
├── ACL.pkt                     # Access Control Lists
└── AAA.pkt                     # Authentication, Authorization & Accounting
```

---

## 🗂 Topics Covered

| # | File | Topic | Category |
|---|---|---|---|
| 1 | `Subnetting (both).pkt` | IP addressing, VLSM and CIDR subnetting techniques | Fundamentals |
| 2 | `Static_Routing (NTS).pkt` | Manual route configuration between routers | Routing |
| 3 | `rip.pkt` | Dynamic routing using RIP v1/v2 | Routing |
| 4 | `vlan.pkt` | VLAN creation, trunking, and inter-VLAN routing | Switching |
| 5 | `WLAN.pkt` | Wireless LAN setup with access point configuration | Wireless |
| 6 | `Security Basics.pkt` | Core network security concepts and configurations | Security |
| 7 | `sec_basic.pkt` | Extended security basics lab | Security |
| 8 | `PORT-SECURITY.pkt` | Limiting MAC addresses on switchports | Security |
| 9 | `ACL.pkt` | Standard and extended Access Control Lists | Security |
| 10 | `AAA.pkt` | Authentication, Authorization, and Accounting | Security |

---

## 🛠 How to Open

All files use the `.pkt` format — **Cisco Packet Tracer** is required to open them.

### Step 1 — Install Cisco Packet Tracer

Packet Tracer is free via Cisco NetAcad:

1. Go to [netacad.com](https://www.netacad.com/)
2. Create a free account
3. Download **Cisco Packet Tracer** for your OS (Windows / macOS / Linux)

### Step 2 — Clone the Repository

```bash
git clone https://github.com/your-username/Networking.git
cd Networking
```

### Step 3 — Open Any Lab

- Launch Cisco Packet Tracer
- Go to **File → Open**
- Select any `.pkt` file from the cloned folder
- Explore the topology, configurations, and test connectivity using the **Simulation Mode**

---

## 📓 Lab Details

### 1. 🔢 Subnetting
Covers both **VLSM (Variable Length Subnet Masking)** and **CIDR** subnetting. Includes network topology with multiple subnets, IP address allocation, and verification using `ping` between hosts.

### 2. 🗺 Static Routing
Demonstrates how to manually configure routes on Cisco routers using the `ip route` command. Tests end-to-end connectivity across multiple networks without dynamic routing protocols.

### 3. 🔄 RIP — Routing Information Protocol
Implements **RIPv2** dynamic routing across a multi-router topology. Shows automatic route propagation, convergence, and the limitations of distance-vector protocols.

### 4. 🏷 VLAN
Covers VLAN creation on Cisco switches, trunk port configuration, and **inter-VLAN routing** using a Layer 3 switch or router-on-a-stick setup. Demonstrates logical network segmentation.

### 5. 📶 WLAN — Wireless LAN
Sets up a wireless network with a Cisco access point, configures SSID and security (WPA2), and connects wireless clients to a wired LAN infrastructure.

### 6. 🔐 Security Basics
Foundational lab covering essential device hardening — console/VTY passwords, `enable secret`, SSH configuration, and banner messages on Cisco IOS devices.

### 7. 🔐 Security Basics (Extended)
A follow-up security lab (`sec_basic.pkt`) extending the basics with additional configurations and scenarios to reinforce understanding of IOS security commands.

### 8. 🔒 Port Security
Configures **switchport security** to restrict access based on MAC addresses. Covers sticky MAC learning, maximum allowed devices, and violation modes (shutdown, restrict, protect).

### 9. 📋 ACL — Access Control Lists
Implements both **Standard ACLs** (filter by source IP) and **Extended ACLs** (filter by source, destination, protocol, and port) to control traffic flow through the network.

### 10. 🛡 AAA — Authentication, Authorization & Accounting
Configures a **AAA framework** on a Cisco router/switch using local or RADIUS-based authentication. Demonstrates how to control who can access network devices and what they can do.

---

## 📄 License

This repository is for educational and reference purposes. Feel free to use, fork, and learn from it.

---

<div align="center">
  <p>📡 Built as part of a structured self-study journey through Computer Networking</p>
</div>
