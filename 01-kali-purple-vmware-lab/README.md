ElmerCIBS
linux-labs-and-sandboxes
Repository navigation
Code
Issues
Pull requests
Actions
Projects
Wiki
Security and quality
Insights
Settings
Files
Go to file
t
T
Kali_Linux
README.md
kali-desktop.png
README.md
linux-labs-and-sandboxes/Kali_Linux
/
README.md
in
main

Edit

Preview
Indent mode

Spaces
Indent size

2
Line wrap mode

Soft wrap
Editing README.md file contents
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51
52
53
54
55
56
57
58
59
60
61
62
63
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
- Downloaded the official **Kali Linux Installer Image (`arm64`)** compatible with Apple Silicon hardware.
- Verified image integrity prior to installation using SHA-256 checksums.

### Step 3: Virtual Machine Provisioning
- Created a custom ARM64 Linux virtual machine (`Debian 12.x 64-bit Arm` profile) with the following hardware profile:
  - **Processors:** 4 vCPU cores
  - **Memory:** 8,192 MB (8 GB RAM)
  - **Storage:** 60 GB virtual disk (Guided – use entire disk partitioning)
  - **Network:** NAT mode (`Share with my Mac`) for outbound connectivity and host-level isolation

### Step 4: OS Installation & Tool Selection
Use Control + Shift + m to toggle the tab key moving focus. Alternatively, use esc then tab to move to the next interactive element on the page.
No file chosen
Attach files by dragging & dropping, selecting or pasting them.
File successfully deleted.
