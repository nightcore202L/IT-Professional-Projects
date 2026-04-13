# Enterprise Homelab Infrastructure 🏠➡️🏢

[![Network](https://img.shields.io/badge/Network-MikroTik%20%7C%20UniFi-blue)]()
[![Virtualization](https://img.shields.io/badge/Virtualization-KVM%20%7C%20Proxmox%20%7C%20LXD-orange)]()
[![Containers](https://img.shields.io/badge/Containers-Docker%20%7C%20Portainer-2496ED?logo=docker)]()
[![OS](https://img.shields.io/badge/OS-Ubuntu%20%7C%20Windows%20Server%202022-lightgrey)]()

## 📍 Overview

This repository documents a fully self-managed, production-grade homelab environment designed to simulate real-world enterprise infrastructure. The project serves as a continuous learning platform for **Systems Administration, Network Engineering, and DevOps practices**.

The environment spans multiple physical hosts, a segmented VLAN network, containerized workloads, and a full Windows Active Directory domain.

## 🏗️ Infrastructure Architecture

### 🌐 Network Layer
- **Edge Firewall:** MikroTik hAP ac² (RouterOS) handling WAN/NAT.
- **Core Gateway:** Ubiquiti UniFi Cloud Gateway Ultra (UCG-Ultra) managing inter-VLAN routing and IDS/IPS.
- **Switching:** MikroTik CRS326-24G (SwOS) and UniFi Flex Mini.
- **Network Segmentation:**
    - `VLAN 1` - Infrastructure & Servers
    - `VLAN 2` - Management
    - `VLAN 3` - User Access & Workstations
    - `VLAN 4` - Lab & Testing
    - `VLAN 6` - VPN Routed Traffic

### 🖥️ Virtualization & Compute
- **Primary Hypervisor:** Custom AMD Ryzen Build (Ubuntu 24.04 LTS) running **KVM/libvirt** for heavy workloads.
- **Secondary Environment:** **Proxmox VE** Cluster (Virtualized) for testing high-availability scenarios.
- **Windows Environment:** **Windows Server 2022** Domain Controller (Active Directory, Group Policy, Internal DNS).

### 🐳 Containerization & Microservices
All user-facing and utility services are containerized using **Docker Compose** and managed via **Portainer**.

| Category | Stack |
| :--- | :--- |
| **Reverse Proxy** | Nginx Proxy Manager (SSL Termination) |
| **Monitoring** | Grafana + Prometheus + Node Exporter |
| **Development** | Gitea (Private Git Server) |
| **Media & Data** | Jellyfin, Immich, qBittorrent |
| **Productivity** | n8n (Automation), Bookstack (Documentation) |
| **Remote Access** | Apache Guacamole (RDP/SSH Gateway) |

### 🔒 Security & Remote Access
- **VPN Mesh:** **Tailscale** (Primary) and **Netbird** (Backup) configured on WireGuard.
- **Exit Node Routing:** LXD container acting as a subnet router to expose internal VLANs securely to remote clients without opening firewall ports.

## 🛠️ Skills Demonstrated

- **Networking:** VLAN Segmentation, Subnetting, Firewall Rules (MikroTik/UniFi), Layer 2/3 Switching.
- **Windows Administration:** Active Directory Domain Services (AD DS), Group Policy Management (GPO), Internal DNS A-Record management.
- **Linux Administration:** Ubuntu Server hardening, KVM guest management, LXD container orchestration, Bash scripting.
- **CI/CD & Automation:** Docker Compose stack management, GitOps principles for configuration tracking.

## 📁 Repository Structure