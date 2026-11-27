# 🚀 Home Lab & Network Infrastructure

A self-hosted home lab infrastructure running on a low-power **Proxmox VE** host (`yuzuchan`). This project demonstrates LXC containerization, dual-layer DNS filtering, and zero-trust external access without exposing open WAN ports[cite: 8].

---

## 📐 Network Topology

![Home Lab Topology Diagram](docs/homelable-canvas.png)[cite: 8]

---

## 🖥️ Hardware & Hypervisor Specifications

Hosted on a low-power mini PC running Proxmox VE for efficient everyday lab workloads[cite: 8]:

| Specification | Details |
| :--- | :--- |
| **Host Name** | `yuzuchan` |
| **CPU** | AMD GX-415GA SOC with Radeon(tm) HD Graphics (4 Cores / 1 Socket) |
| **Boot Mode** | UEFI |
| **Hypervisor Version** | Proxmox VE 9.2.9 (`pve-manager/9.2.9/aa93fdab516e230b`) |
| **Kernel Version** | Linux 7.0.12-1-pve |
| **Deployment Mode** | Lightweight LXC Containers[cite: 8]

---

## 🔍 System Architecture & Traffic Flow

### 1. Physical & Wireless Network Layer
* **Proxmox VE Host (`yuzuchan`):** Connected to the local network infrastructure via Ethernet to support steady local traffic and management
* **Local Wi-Fi Layer:** A TP-Link AX1500 Wi-Fi router handles wireless connectivity across the local network
* **WAN Gateway:** IndiHome router serves as the upstream ISP modem/gateway[cite: 8]

### 2. Dual-Layer DNS & Security Strategy
* **AdGuard Home (Gateway & Ad/Tracker Blocker):**
  * Acts as the primary DNS resolver for local DHCP clients
  * Handles network-wide ad and tracker filtering
  * Supports **DNS over HTTPS (DoH)** for encrypted browser DNS queries
* **Technitium DNS (Recursive, Authoritative & Threat Filtering):**
  * Handles internal local domain resolution and recursive lookups to upstream public resolvers (Cloudflare `1.1.1.1` / Google `8.8.8.8`)
  * Filters malicious or suspicious domains[cite: 8]

### 3. Ingress & Reverse Proxy Routing
* **Internal Routing:** Local domain queries resolved internally are routed through **Nginx Proxy Manager (NPM)** with SSL to serve self-hosted utilities (such as PDF tools, image compression, and bookmark management).
* **External Access (Zero Trust Ingress):** Selected external access uses **Cloudflare Tunnel / Zero Trust** into the proxy layer without opening ports (80/443) on the IndiHome WAN interface[cite: 8].

---

## 🛠️ Tech Stack & Services Summary

| Category | Technology Used |
| :--- | :--- |
| **Hypervisor** | Proxmox VE 9 (`yuzuchan`) |
| **Networking & Wi-Fi** | TP-Link AX1500 Wi-Fi Router |
| **DNS Management** | AdGuard Home (Ad/Tracker Filtering & DoH) + Technitium DNS (Internal/Upstream & Threat Filtering) |
| **Ingress & Proxy** | Cloudflare Tunnel (Zero Trust), Nginx Proxy Manager (Reverse Proxy & SSL)[cite: 8]

---

## 💡 Key Features & Security Benefits
* 🛡️ **Zero Open Ports:** Avoids direct WAN port forwarding by using Cloudflare Tunnel for external access
* 🔒 **Encrypted DNS (DoH):** Helps protect browser and network queries from ISP-level tampering or snooping
* ⚡ **Resource Efficiency:** Tuned to run lightweight LXC services smoothly on a 4-core low-power mini PC[cite: 8]

## 📦 Deployment Methodology

Services are deployed as **isolated, lightweight LXC (Linux Containers)** on Proxmox VE[cite: 8]:

* **Resource Efficiency:** Low overhead suitable for compact hardware with limited CPU and RAM
* **Security Isolation:** Runs services in isolated containers to keep host management clean
* **Modular Management:** Allows independent backups, snapshots, and resource tuning per container[cite: 8]

## 🛡️ Dual-Layer DNS Metrics & Analytics

### 1. AdGuard Home (Gateway & Filtering Layer)
Handles client queries with network-wide ad and tracker filtering, with low local query latency (~7 ms)[cite: 8].

![AdGuard Home Dashboard](docs/adguard.png)[cite: 8]

### 2. Technitium DNS (Authoritative, Recursive & Threat Filtering)
Manages local domain resolution (`*.yuzuchan.my.id`), recursive upstream queries, and suspicious/malicious domain filtering[cite: 8].

![Technitium DNS Dashboard](docs/technitiumdns.png)[cite: 8]
