# VMware Fusion + Kali Purple Cybersecurity Lab

**Virtualization & Security Sandbox Deployment**  
**Focus:** Apple Silicon Virtualization · Kali Purple (ARM64) · Defensive & Offensive Security Lab · Linux Administration

[![Hypervisor](https://img.shields.io/badge/Hypervisor-VMware%20Fusion%2026H1-blue)](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion)
[![Guest OS](https://img.shields.io/badge/Guest%20OS-Kali%20Purple%20ARM64-purple?logo=kalilinux)](https://www.kali.org/)
[![Host](https://img.shields.io/badge/Host-Apple%20Silicon%20(M1%20Max)-black?logo=apple)](https://www.apple.com/)

---

## Project Overview

This lab documents the deployment and baseline configuration of an isolated cybersecurity sandbox running **Kali Purple Linux (ARM64)** on **VMware Fusion 26H1** over an **Apple Silicon (MacBook Pro M1 Max)** host.

Designed to bridge both defensive (**Blue Team / SOC**) and offensive (**Red Team**) workflows, the environment provides a self-contained virtual workstation for packet analysis, threat detection, penetration testing, and Linux administration without exposing or altering the host macOS system.

### Lab Environment Preview

![Kali Purple Desktop Environment](./kali-desktop.png)

---

## Lab Architecture & Resource Allocation

| Layer / Component | Specification | Purpose |
| :--- | :--- | :--- |
| **Host Hardware** | MacBook Pro – Apple M1 Max (32 GB Unified RAM) | Native ARM64 execution host |
| **Hypervisor** | VMware Fusion 26H1 (Apple Silicon) | Type-2 desktop hypervisor & snapshot management |
| **Guest OS** | Kali Purple Linux (`arm64`) | Defensive & offensive security workstation |
| **Compute Allocation** | 4 vCPUs · 8 GB RAM | Smooth execution of multi-tool analysis & GUI desktop |
| **Virtual Storage** | 60 GB NVMe Virtual Disk (Dynamic) | Room for security toolchains, PCAPs, and logs |
| **Network Adapter** | NAT (`Share with my Mac` / `vmnet8`) | Outbound internet access while isolating the guest from external LAN scans |

---

## Objectives

- Deploy a native **ARM64** Linux security distribution on Apple Silicon without cross-architecture emulation overhead.
- Establish an isolated sandbox with **NAT networking** and **VMware snapshots** for safe experimentation and rapid rollback.
- Configure a balanced **Purple Team** toolset combining Blue Team monitoring/defense with core Red Team assessment utilities.
- Strengthen Linux system administration, package management, and post-install hardening workflows.

---

## Deployment & Installation Walkthrough

### Step 1: Hypervisor Setup (VMware Fusion 26H1)
- Installed **VMware Fusion 26H1** built natively for Apple Silicon (`ARM64`).
- Granted required macOS permissions (Accessibility and Network access) to enable virtual interface routing.

### Step 2: Obtain & Verify the Kali ARM64 Installer
- Downloaded the official **Kali Linux Installer Image (`arm64`)
