# 🛡️ MakkaGuard (Homelab Security Stack)

MakkaGuard is my self-hosted **homelab security monitoring stack**, running 24/7 on a Mac mini.  
It simulates a small enterprise environment for DNS filtering, network intrusion detection, and log analysis.

---

## 🌐 Overview

- Platform: Mac mini 2018 (32 GB RAM) running Docker / OrbStack
- Purpose: Learn blue team monitoring and basic incident response using real homelab traffic
- Status: Work in progress (WIP) – continuously adding services and refining configuration

---

## 🏗️ Architecture

High-level components:

- DNS & Ad-blocking: Unbound + Blocky
- Network Security: Suricata as NIDS
- SIEM & Log Management: Wazuh
- Remote Access: Tailscale for secure access to the homelab

---

## 🧰 Tech Stack

- **Infrastructure**: Docker, OrbStack, macOS, Raspberry Pi (optional nodes)
- **DNS & Networking**: Unbound, Blocky, Tailscale
- **Security**: Wazuh (SIEM/agent), Suricata (NIDS), basic honeypot endpoints (planned)
- **Scripting**: Python, Bash


---

## 🚀 Deployment (WIP)

> Note: This section is a work in progress. Sensitive values (IPs, tokens, domains) are never committed to Git.

Planned structure:

- `docker-compose.yml` – main services (Blocky, Unbound, Wazuh, Suricata, etc.)
- `config/` – sanitized example config files (no secrets)
- `docs/` – screenshots and diagrams

---

## 🔍 What I monitor

Examples of what MakkaGuard is used for:

- DNS queries from devices on my home network (via Blocky + Unbound)
- Network alerts (port scans, suspicious traffic) detected by Suricata
- System and security logs collected and correlated in Wazuh

As I build this project, I plan to document:

- Interesting alerts or incidents observed
- How I investigated them
- What rules / filters I tuned based on those findings

---

## 🧪 Learning Goals

Through MakkaGuard I am practicing:

- Deploying and maintaining a small security monitoring stack
- Basic blue team workflows: detection → triage → investigation
- Working with logs across different layers (DNS, network, system)
- Writing simple scripts to automate repetitive tasks

---

## 📌 Roadmap

- [ ] Add sanitized `docker-compose.yml` example
- [ ] Add basic architecture diagram
- [ ] Document 1–2 real alert case studies (e.g. port scan, suspicious DNS)
- [ ] Explore adding simple honeypot service
