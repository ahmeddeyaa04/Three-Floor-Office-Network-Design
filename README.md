<div align="center">

# Three-Floor Office Network Design

**Cisco Packet Tracer Implementation · NTI CCNA v7 Internship (Group B)**

[![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)](#getting-started)
[![CCNA v7](https://img.shields.io/badge/Course-CCNA%20v7-049FD9?style=for-the-badge)](#overview)
[![VLANs](https://img.shields.io/badge/VLANs-5%20Segments-2E7D32?style=for-the-badge)](#ip-addressing--vlsm-plan)
[![VLSM](https://img.shields.io/badge/Addressing-192.168.10.0%2F26%20VLSM-6A1B9A?style=for-the-badge)](#ip-addressing--vlsm-plan)
[![Services](https://img.shields.io/badge/Services-DHCP%20%7C%20DNS%20%7C%20HTTP-EF6C00?style=for-the-badge)](#servers-network-vlan-50)

*A segmented three-floor office network featuring dedicated server room services, wireless connectivity, and contiguous VLSM addressing.*

[Overview](#overview) · [Topology](#network-topology) · [VLSM Plan](#ip-addressing--vlsm-plan) · [Servers](#servers-network-vlan-50) · [End Devices](#end-devices-connectivity) · [Review Notes](#documentation-review-notes) · [Getting Started](#getting-started) · [Team](#project-team)

</div>

---

## Overview

This repository contains a **Cisco Packet Tracer** network infrastructure project for a **three-floor office** with:

- **Segmented Wired LANs** across three access switches (`S1.1`, `S1.2`, `S1.3`) serving VLANs `10`, `20`, and `30`
- **Dedicated Wireless Network** (`Switch3`) operating on VLAN `40` for mobile devices (`iPhone`, `Tablet`, `Laptop (WiFi)`)
- **Dedicated Server Room** (`S2`) isolated in VLAN `50` hosting internal **DHCP**, **Web (HTTP)**, and **DNS** services
- **Internal Web Portal** hosted on the Web Server (`192.168.10.60`), exported as [htmlCode.pdf](./htmlCode.pdf)

### Repository Files

| File | Description |
| :--- | :--- |
| [`NTI_Project[6][3].pkt`](./NTI_Project[6][3].pkt) | Latest Cisco Packet Tracer topology file *(147,190 bytes)* |
| [`NTI_Project[6][2].pkt`](./NTI_Project[6][2].pkt) | Previous revision of the Packet Tracer topology *(145,121 bytes)* |
| [`htmlCode.pdf`](./htmlCode.pdf) | Exported snapshot of the internal Web Server documentation page |
| [`README.md`](./README.md) | Visual project overview, addressing plan, and review notes |

---

## Network Topology

Logical diagram reconstructed from the documented VLAN, switch-port, and addressing data in [htmlCode.pdf](./htmlCode.pdf):

```mermaid
flowchart TB
    subgraph GW["Gateway & SVI Layer (Inter-VLAN Routing)"]
        direction LR
        V10["VLAN 10<br/>GW .1 | SVI .2"]
        V20["VLAN 20<br/>GW .17 | SVI .18"]
        V30["VLAN 30<br/>GW .33 | SVI .34"]
        V40["VLAN 40<br/>GW .49 | SVI .50"]
        V50["VLAN 50<br/>GW .57 | SVI .58"]
    end

    subgraph ACCESS["Wired Office Switches (VLANs 10, 20, 30)"]
        direction LR
        subgraph SW11["Switch S1.1"]
            PC111["PC-1.1.1<br/>Fa0/2 · VLAN 10"]
            PC112["PC-1.1.2<br/>Fa0/3 · VLAN 20"]
            PC113["PC-1.1.3<br/>Fa0/4 · VLAN 30"]
        end

        subgraph SW12["Switch S1.2"]
            PC121["PC-1.2.1<br/>Fa0/2 · VLAN 10"]
            PC122["PC-1.2.2<br/>Fa0/3 · VLAN 20"]
            PC123["PC-1.2.3<br/>Fa0/4 · VLAN 30"]
        end

        subgraph SW13["Switch S1.3"]
            PC131["PC-1.3.1<br/>Fa0/2 · VLAN 10"]
            PC132["PC-1.3.2<br/>Fa0/3 · VLAN 20"]
            PC133["PC-1.3.3<br/>Fa0/4 · VLAN 30"]
        end
    end

    subgraph WIFI["Wireless Network (Switch3 · VLAN 40)"]
        direction TB
        IPHONE["iPhone<br/>192.168.10.51"]
        TABLET["Tablet<br/>192.168.10.52"]
        LAPTOP["Laptop (WiFi)<br/>192.168.10.53"]
    end

    subgraph SRV["Server Room (S2 · VLAN 50)"]
        direction TB
        DHCP["DHCP Server<br/>Fa0/2 · 192.168.10.59"]
        WEB["Web Server (HTTP)<br/>Fa0/3 · 192.168.10.60"]
        DNS["DNS Server<br/>Fa0/4 · 192.168.10.61"]
    end

    GW --- SW11
    GW --- SW12
    GW --- SW13
    V40 --- WIFI
    V50 --- SRV
```

> **Note:** Because `.pkt` files are encrypted Cisco Packet Tracer binaries, exact device model numbers, uplink trunk interfaces, and internal CLI routing configurations cannot be extracted from plain text and should be viewed inside Packet Tracer.

---

## IP Addressing & VLSM Plan

The entire office uses a single contiguous **`192.168.10.0/26`** block (64 total addresses, `.0`–`.63`) subdivided with **VLSM** into three `/28` subnets and two `/29` subnets with zero unused gap space:

```mermaid
flowchart LR
    BASE["192.168.10.0/26<br/>64 IPs (.0 – .63)"]
    BASE --> S10["VLAN 10 · /28<br/>.0 – .15 (16 IPs)"]
    BASE --> S20["VLAN 20 · /28<br/>.16 – .31 (16 IPs)"]
    BASE --> S30["VLAN 30 · /28<br/>.32 – .47 (16 IPs)"]
    BASE --> S40["VLAN 40 · /29<br/>.48 – .55 (8 IPs)"]
    BASE --> S50["VLAN 50 · /29<br/>.56 – .63 (8 IPs)"]
```

| VLAN | Subnet | Mask | Gateway | SVI | DHCP | Host / DHCP Range | Broadcast |
| :---: | :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **10** | `192.168.10.0/28` | `255.255.255.240` | `192.168.10.1` | `192.168.10.2` | ✅ Yes | `.3` → `.14` | `192.168.10.15` |
| **20** | `192.168.10.16/28` | `255.255.255.240` | `192.168.10.17` | `192.168.10.18` | ✅ Yes | `.19` → `.30` | `192.168.10.31` |
| **30** | `192.168.10.32/28` | `255.255.255.240` | `192.168.10.33` | `192.168.10.34` | ✅ Yes | `.35` → `.46` | `192.168.10.47` |
| **40** | `192.168.10.48/29` | `255.255.255.248` | `192.168.10.49` | `192.168.10.50` | ✅ Yes | `.51` → `.54` | `192.168.10.55` |
| **50** | `192.168.10.56/29` | `255.255.255.248` | `192.168.10.57` | `192.168.10.58` | ❌ No (Static) | `.59` → `.62` | `192.168.10.63` |

---

## Servers Network (VLAN 50)

All core network services are statically assigned inside the dedicated Server Room subnet (`192.168.10.56/29`) on switch `S2`:

| Server | Switch / Port | IP Address | Function |
| :--- | :--- | :--- | :--- |
| **DHCP Server** | `S2` · `Fa0/2` | `192.168.10.59` | Automatic IP allocation for VLANs 10–40 |
| **Web Server** | `S2` · `Fa0/3` | `192.168.10.60` | Internal HTTP portal hosting |
| **DNS Server** | `S2` · `Fa0/4` | `192.168.10.61` | Internal domain name resolution |

---

## End Devices Connectivity

<details open>
<summary><b>Click to expand / collapse full device port & IP matrix</b></summary>

<br/>

| Device | Switch | Port | VLAN | IP Address | Subnet Mask | Gateway |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| `PC-1.1.1` | `S1.1` | `Fa0/2` | 10 | `192.168.10.10` | `255.255.255.240` | `192.168.10.1` |
| `PC-1.1.2` | `S1.1` | `Fa0/3` | 20 | `192.168.10.35` ⚠️ | `255.255.255.240` | `192.168.10.17` |
| `PC-1.1.3` | `S1.1` | `Fa0/4` | 30 | `192.168.10.12` ⚠️ | `255.255.255.240` | `192.168.10.33` |
| `PC-1.2.1` | `S1.2` | `Fa0/2` | 10 | `192.168.10.11` | `255.255.255.240` | `192.168.10.1` |
| `PC-1.2.2` | `S1.2` | `Fa0/3` | 20 | `192.168.10.21` | `255.255.255.240` | `192.168.10.17` |
| `PC-1.2.3` | `S1.2` | `Fa0/4` | 30 | `192.168.10.36` | `255.255.255.240` | `192.168.10.33` |
| `PC-1.3.1` | `S1.3` | `Fa0/2` | 10 | `192.168.10.12` | `255.255.255.240` | `192.168.10.1` |
| `PC-1.3.2` | `S1.3` | `Fa0/3` | 20 | `192.168.10.22` | `255.255.255.240` | `192.168.10.17` |
| `PC-1.3.3` | `S1.3` | `Fa0/4` | 30 | `192.168.10.37` | `255.255.255.240` | `192.168.10.33` |
| `Tablet` | `Switch3` | Wireless | 40 | `192.168.10.52` | `255.255.255.248` | `192.168.10.49` |
| `Laptop (WiFi)` | `Switch3` | Wireless | 40 | `192.168.10.53` | `255.255.255.248` | `192.168.10.49` |
| `iPhone` | `Switch3` | Wireless | 40 | `192.168.10.51` | `255.255.255.248` | `192.168.10.49` |
| `DHCP Server` | `S2` | `Fa0/2` | 50 | `192.168.10.59` | `255.255.255.248` | `192.168.10.57` |
| `Web Server` | `S2` | `Fa0/3` | 50 | `192.168.10.60` | `255.255.255.248` | `192.168.10.57` |
| `DNS Server` | `S2` | `Fa0/4` | 50 | `192.168.10.61` | `255.255.255.248` | `192.168.10.57` |

</details>

---

## Documentation Review Notes

During the review of [htmlCode.pdf](./htmlCode.pdf), two IP addressing inconsistencies were found in the **End Devices Connectivity** table:

> [!WARNING]
> - **`PC-1.1.2` (VLAN 20, `S1.1 Fa0/3`)** is documented with IP `192.168.10.35`, which falls inside **VLAN 30** (`192.168.10.32/28`) rather than VLAN 20 (`192.168.10.16/28`, range `.19–.30`). This looks like a documentation typo (likely intended to be `192.168.10.20`).
> - **`PC-1.1.3` (VLAN 30, `S1.1 Fa0/4`)** is documented with IP `192.168.10.12`, which falls inside **VLAN 10** (`192.168.10.0/28`) and duplicates `PC-1.3.1` (`192.168.10.12`). This looks like a documentation typo (likely intended to be `192.168.10.35`).
>
> Verify the actual IP leases/assignments on `PC-1.1.2` and `PC-1.1.3` inside `NTI_Project[6][3].pkt` and update the internal web page HTML if needed.

---

## Getting Started

<details>
<summary><b>How to open and test this project in Cisco Packet Tracer</b></summary>

<br/>

1. Clone this repository:
   ```bash
   git clone https://github.com/ahmeddeyaa04/Three-Floor-Office-Network-Design.git
   ```
2. Open **`NTI_Project[6][3].pkt`** using **Cisco Packet Tracer**.
3. Run through the verification checklist below:
   - [ ] Confirm VLANs `10`, `20`, `30`, `40`, and `50` are active on the switches (`show vlan brief`).
   - [ ] Verify trunk links between switches and the gateway layer (`show interfaces trunk`).
   - [ ] Confirm PCs and wireless devices receive valid DHCP leases in their assigned subnets.
   - [ ] Test inter-VLAN connectivity with `ping` across VLANs and to the Server Room (`192.168.10.59–.61`).
   - [ ] Open the browser on any client PC in Packet Tracer and browse to `http://192.168.10.60` (or its DNS name) to view the internal Web Server portal.

</details>

---

## Project Team

| # | Team Member |
| :---: | :--- |
| 1 | Ahmed Diaa |
| 2 | Mohab Mohamed |
| 3 | Ali Soliman |
| 4 | Amr Reda |
| 5 | Abdelrahman Atwa |
| 6 | Youssef Ashraf |
| 7 | Dalia |

---

<div align="center">

<sub>© 2025 Network Infrastructure Project · NTI CCNA v7 Internship</sub>

</div>
