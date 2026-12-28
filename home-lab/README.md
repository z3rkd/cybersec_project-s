# Cybersecurity Home Lab

- **Author:** Arkady Farberov
- **Date:** 2026-12-04
- **Environment:** Personal home lab only (isolated, authorized devices)

## Overview

A hands-on personal lab built to practice defensive network visibility, Linux security tooling, virtualization, and wireless security fundamentals without touching production systems.

## Lab Architecture

```mermaid
flowchart LR
    ISP[ISP Modem] --> R[Hardened NETGEAR Router<br/>WPS/UPnP/Remote Admin Disabled]
    R --> Host[Windows Host<br/>Hyper-V Enabled]
    Host --> VM[Parrot Security Edition VM<br/>Packet & Security Tooling]
    R --> Test[Isolated Test Devices<br/>Wireless Lab Hardware]
```

## Components & Hands-On Work

### 1. Virtualization & Linux Security Environment (Hyper-V + Parrot Security)
- Deployed **Parrot Security Edition** inside **Microsoft Hyper-V** on a Windows host for repeatable lab snapshots and safe tool testing.
- Used the Linux guest for command-line administration, network diagnostics, and defensive/offensive security exercises alongside TryHackMe and Cyber Range labs.

### 2. Network Hardening (NETGEAR Router)
- Audited home router configuration and reduced the external/local attack surface by disabling **WPS**, **UPnP**, and **Remote Administration**.
- Verified listening services and baseline traffic behavior before and after hardening changes.

### 3. Packet Capture & Traffic Analysis (Wireshark / TShark)
- Captured and filtered live lab traffic using **Wireshark** and **TShark** to inspect DNS queries, TCP handshakes, TLS negotiations, and anomalous broadcast/probe traffic.
- Practiced distinguishing normal baseline network noise from suspicious scanning or reconnaissance patterns relevant to Tier 1 SOC triage.

### 4. Authorized Wireless Testing (Hardware Lab)
- Explored 2.4 GHz wireless frames, beacon/probe behavior, and RF fundamentals on personal test hardware using:
  - **ESP32 Marauder**
  - **Flipper Zero**
  - **M5StickC Plus2**
- All testing is restricted strictly to personal, owned test devices to understand what wireless reconnaissance looks like from a defender's perspective.

## Key Takeaways for IT Support & SOC Roles
- **Baseline first:** Knowing what normal DNS, DHCP, and router traffic looks like makes troubleshooting Wi-Fi issues and spotting anomalies much faster.
- **Reproducible environments:** Running security tools inside Hyper-V VMs keeps the host clean and makes rollback easy when testing configurations.
- **Defense starts with defaults:** Disabling legacy convenience features (WPS, UPnP, remote management) eliminates common entry points immediately.
