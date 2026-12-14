# 🛡️ Multi-Node Linux Infrastructure & Automated IT Helpdesk (Tuntasin)

[![Ubuntu 24.04 LTS](https://img.shields.io/badge/OS-Ubuntu%2024.04%20LTS-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Docker](https://img.shields.io/badge/Container-Docker%20Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Ansible](https://img.shields.io/badge/IaC-Ansible-EE0000?logo=ansible&logoColor=white)](https://www.ansible.com/)
[![OpenVPN](https://img.shields.io/badge/VPN-OpenVPN%20PKI-EA7E20?logo=openvpn&logoColor=white)](https://openvpn.net/)
[![Prometheus](https://img.shields.io/badge/Monitoring-Prometheus%20%26%20Grafana-E6522C?logo=prometheus&logoColor=white)](https://prometheus.io/)

A production-grade, multi-node server infrastructure built from scratch to host an internal IT Helpdesk portal (**Tuntasin / Tematix**) under the private domain `kel05.lab`. Designed with zero-trust network isolation, layered server hardening, automated Infrastructure-as-Code (IaC) provisioning, real-time cross-node observability, and 3-2-1 off-site disaster recovery.

---

## 📌 Problem Statement & Architectural Goals

Hosting web applications, databases, file storage, and monitoring stacks on a single exposed machine leads to resource contention, configuration drift, and an unnecessarily wide attack surface.

To solve this, we decoupled the workload across **two dedicated Ubuntu 24.04 LTS VPS nodes** linked via an encrypted private tunnel:
1. **Zero Public Exposure of Internal Services:** DNS, NFS, Database, and Metrics ports are strictly unreachable from the public internet—accessible only via a self-hosted **OpenVPN** tunnel (`10.8.0.0/24`).
2. **Resource Efficiency on Constrained Hardware:** Enforced strict container memory limits (`mem_limit`) and swap allocation to keep the entire production stack stable within a 2 GB RAM node and the monitoring stack within a 1 GB RAM node.
3. **Eliminating Configuration Drift:** All packages, firewall rules, service states, and backups are managed declaratively via idempotent **Ansible** playbooks.

---

## 🏗️ System Architecture & Topology

```text
[ Control Node / Admin & Clients ]
         │
         ├──► SSH (Ed25519 Key-Only) ──► Ansible Playbooks (site / backup / restore)
         │
         └──► OpenVPN Tunnel (UDP 1194 | Subnet 10.8.0.0/24 | Split-Tunneling)
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
┌───────────────────┐   ┌───────────────────┐
│  VPS 1 (Primary)  │   │ VPS 2 (Monitor)   │
│  192.168.56.10    │   │ 192.168.56.20     │
│  10.8.0.1 (tun0)  │   │ 10.8.0.4 (tun0)   │
├───────────────────┤   ├───────────────────┤
│ • OpenVPN Server  │   │ • OpenVPN Client  │
│ • BIND9 (kel05.lab│   │ • Prometheus :9090│
│ • Nginx (TLS 443) │   │ • Grafana :3000   │
│ • NFS Storage     │   │   (Host Network)  │
│ • Node Exporter   │◄──┼── Scrape :9100 ───┘
│ • Docker Bridge:  │
│   ├─ PHP-FPM :9000│
│   └─ MariaDB :3306│
└─────────┬─────────┘
          │ Cron Daily + rclone (3-2-1 Strategy)
          ▼
[ Google Drive Off-Site Backup ]
```

### Node & Service Inventory

| Node | Role | Specs | Internal / VPN IP | Hosted Services |
| :--- | :--- | :--- | :--- | :--- |
| **VPS 1** | Production & VPN Gateway | 2 vCPU, 2 GB RAM, 25 GB NVMe | `192.168.56.10` / `10.8.0.1` | OpenVPN Server, BIND9 DNS, Nginx TLS Proxy, NFS Server, Node Exporter, Docker (`PHP-FPM` + `MariaDB`), Cron + `rclone` |
| **VPS 2** | Observability Node | 1 vCPU, 1 GB RAM, 20 GB NVMe | `192.168.56.20` / `10.8.0.4` | OpenVPN Client, Prometheus (`:9090`), Grafana (`:3000`), Alertmanager Rules |
| **Client** | Admin / End-User | Cross-Platform | `10.8.0.2` – `10.8.0.3` | Ansible Control Node, Web Browser, NFS Client |

---

## 🛠️ Key Engineering Components

### 1. Networking & Internal DNS (`OpenVPN` + `BIND9`)
* **Self-Hosted PKI VPN:** Migrated from a third-party overlay network to a native **OpenVPN** server (`UDP 1194`) with per-client certificates, `split-tunneling`, and automated `push route` + `push dhcp-option DNS`.
* **Authoritative Internal DNS:** **BIND9** resolves internal FQDNs exclusively for authenticated VPN clients without leaking queries externally:
  * `helpdesk.kel05.lab` $\rightarrow$ `192.168.56.10` (IT Helpdesk Portal)
  * `monitor.kel05.lab` $\rightarrow$ `192.168.56.20` (Grafana & Prometheus Dashboard)
  * `nfs.kel05.lab` $\rightarrow$ `192.168.56.10` (Shared Attachment Storage)

### 2. Containerized Application & Persistent Storage (`Docker` + `Nginx` + `NFS`)
* **Reverse Proxy & TLS:** **Nginx** enforces HTTP-to-HTTPS redirection (`301`) with modern TLS cipher suites and proxies FastCGI requests to the application container on `127.0.0.1:9000`.
* **Container Isolation & Resource Caps:** Application runtime (`php:8.2-fpm-alpine`, `mem_limit: 256m`) and relational database (`mariadb:10.11`, `mem_limit: 512m`) run inside an isolated Docker bridge network with a least-privilege database user (`SELECT, INSERT, UPDATE, DELETE` only).
* **Centralized NFS Storage:** Ticket attachments (screenshots & logs) are stored persistently outside the ephemeral container lifecycle via host **NFS** exports (`/srv/nfs/helpdesk-uploads`) bind-mounted with matching container UID permissions (`UID 82`).

### 3. Multi-Layered Server Hardening
* **Firewall (`UFW`):** Default-deny incoming policy. Public access is restricted to `22/tcp` (SSH), `80/tcp`, `443/tcp`, and `1194/udp` (VPN). Internal services (`53`, `2049`, `9100`) are locked down strictly to `10.8.0.0/24`.
* **SSH Hardening:** Disabled root login (`PermitRootLogin no`) and password authentication (`PasswordAuthentication no`), enforcing **Ed25519** public-key cryptography.
* **Intrusion Prevention (`Fail2ban`):** Active `sshd` jail automatically banning repeated unauthorized authentication attempts via `iptables`.

### 4. Cross-Node Monitoring & Alerting (`Prometheus` + `Grafana`)
* **Resolving Docker Bridge NAT Isolation:** On VPS 2, running Prometheus in default Docker bridge mode blocked metric scraping across the host `tun0` VPN interface. Configuring the observability stack with `network_mode: host` enabled direct, low-latency scraping of `192.168.56.10:9100` every 15 seconds.
* **Proactive Alerting Rules:**
  * **High CPU Alert:** Triggers `Firing` when CPU utilization exceeds `90%` for 2 consecutive minutes (validated via `stress-ng` load testing).
  * **Disk Capacity Alert:** Triggers when root partition usage exceeds `80%` (evaluated every 1 minute).

### 5. Infrastructure as Code & 3-2-1 Disaster Recovery (`Ansible` + `rclone`)
* **Idempotent Playbooks:**
  * `site.yml`: Enforces desired system state across services (`named`, `nginx`, `nfs-kernel-server`, `openvpn-server`), verifies Docker container health, and runs automated DNS & HTTP `/health.php` assertions.
  * `backup.yml`: Creates timestamped archives of the MariaDB dump, NFS uploads, and network configs (`/etc/bind`, `/etc/nginx`, `/etc/openvpn`).
  * `restore.yml`: Automates full service and data restoration.
* **3-2-1 Off-Site Backup:** Daily cron jobs compress local archives (with 7-day rotation) and sync them to **Google Drive** via `rclone`. Full disaster recovery drills achieved an **RTO of 12m 45s** (well under our 60-minute target) with verified SHA-256 file integrity.

---

## 📂 Repository Structure

```text
.
├── ansible/
│   ├── inventory.ini          # Target node definitions
│   ├── site.yml               # Idempotent provisioning & health-check playbook
│   ├── backup.yml             # Automated backup & archiving playbook
│   └── restore.yml            # Disaster recovery playbook
├── docker/
│   ├── vps1-compose.yml       # PHP-FPM & MariaDB stack with memory limits
│   ├── vps2-compose.yml       # Prometheus & Grafana stack (host network mode)
│   └── Dockerfile             # Custom PHP 8.2 FPM Alpine image
├── configs/
│   ├── bind9/                 # db.kel05.lab authoritative zone file
│   ├── nginx/                 # HTTPS reverse proxy & FastCGI configuration
│   └── prometheus/            # prometheus.yml scrape targets & alert rules
├── app/                       # Tuntasin IT Helpdesk source code (PHP)
└── docs/
    └── architecture-diagram.png
```

---

## ⚡ Quick Verification Commands

Run these commands on the primary node to audit the live infrastructure state:

```bash
# 1. Verify active OpenVPN clients & UFW firewall rules
systemctl is-active openvpn-server@server && cat /var/log/openvpn/status.log && ufw status numbered

# 2. Verify internal DNS resolution, container health & HTTPS endpoint
dig @192.168.56.10 helpdesk.kel05.lab +short && docker ps && curl -sk https://helpdesk.kel05.lab/health.php

# 3. Run idempotent Ansible verification & backup
cd /opt/ansible-kel05 && ansible-playbook site.yml && ansible-playbook backup.yml
```

---

## 👥 Project Team (Group 05 — Informatics, UPN "Veteran" Yogyakarta)

* **Aditya Putra Septemberiano** — Core Infrastructure, Server Hardening, DNS/Proxy/NFS, & Ansible Automation
* **M. Ahsan R.S.** — Network Topology Design & OpenVPN PKI / Split-Tunneling Architecture
* **Ichsan Wahyu Priambudi** — Helpdesk Web Application, Docker Containerization, & Monitoring Stack
* **Caesar Sabillah Kivasha Putra Purnomo** — End-to-End Integration Testing & Disaster Recovery Validation
* **Yusyfi Akira Arlyn Alzena** — Technical Documentation, Operational Runbook, & Project Coordination