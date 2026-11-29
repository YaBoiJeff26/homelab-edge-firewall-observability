# homelab-edge-firewall-observability
Home lab core network architecture &amp; centralized Layer-7 traffic observability using OPNsense, ntopng, Redis, and Proxmox VE.

# Virtualized Edge Firewall & Centralized Layer-7 Network Observability (OPNsense + ntopng)

## 1. Metadata & Context
* **Project Name:** Home Lab Core Network Re-Architecture & Centralized Traffic Observability
* **Author / Role:** Arkana Asa Andoko — IT Security & Infrastructure Engineer
* **Environment:** Virtualized Home Lab (Proxmox VE Hypervisor on Repurposed SFF Host)
* **Core Technology Stack:** OPNsense 26.7.10 (FreeBSD 15.1), ntopng Community v7.0, Redis, Dnsmasq (DHCP/DNS), QEMU Guest Agent, Layer-2 Bridging / Universal Repeater
* **Deployment Status:** Phase 1 Operational (Core Routing, IPAM Segmentation, and Layer-7 DPI Active)
* **Last Updated:** November 2026

---

## 2. Executive Summary (Manager View)
This project re-engineered a multi-floor household network from a fragmented, ISP-locked consumer router setup into a centralized, enterprise-grade virtualized edge architecture. By deploying **OPNsense** as the primary virtualized gateway on **Proxmox VE**, eliminating cascaded **Double NAT** across multi-floor wireless access points, and integrating **ntopng + Redis** for real-time Deep Packet Inspection (DPI), the network achieved **100% per-device traffic visibility across 15+ active endpoints** with zero additional hardware expenditure (CapEx). The upgraded edge firewall operates reliably with only **16.43% active internal memory utilization** on a 4 GB allocation, establishing a scalable foundation for future DNS sinkhole enforcement and Intrusion Detection/Prevention (IDS/IPS) integration.

---

## 3. Problem & Constraints
* **Double NAT & Telemetry Blind Spots:** Cascaded consumer routers across two floors created Double NAT boundaries, masking individual downstream client IPs behind secondary router NAT translations and preventing centralized traffic auditing.
* **ISP ONT Firmware Lock-In:** The upstream ISP Optical Network Terminal (ONT firmware v6.0) restricted native LAN bridge configuration, requiring a Layer-2 workaround on the ground-floor wireless repeater to avoid re-introducing a second NAT layer.
* **Client MAC Randomization & IP Drift:** Default privacy settings (*Randomized MAC Addresses*) on modern mobile endpoints caused inconsistent DHCP leases across 2.4 GHz and 5 GHz bands, fragmenting historical host identification.
* **Single-Host Resource & Availability Constraints:** The virtualized firewall runs on a shared single-node Proxmox server (16 GB total host RAM) serving a live production household network, requiring non-disruptive maintenance windows and careful memory headroom tuning.

---

## 4. Architecture Flow

### Network Topology Diagram
```mermaid
flowchart TD
    ISP["ISP ONT / Modem (WAN)"] -->|"DHCP / Public WAN"| PVE["Proxmox VE Host (192.168.18.2)"]
    
    subgraph PVE_HOST ["Proxmox Virtualized Environment"]
        OPN["OPNsense VM 26.7.10 (192.168.18.1)<br/>• Edge Firewall & NAT Gateway<br/>• Dnsmasq DHCP & Local DNS<br/>• ntopng v7.0 + Redis (DPI Engine)"]
        SERVICES["Internal Lab VMs/LXCs<br/>• WireGuard Gateway (.3)<br/>• Self-Hosted Immich (.4)<br/>• Security Lab VM (.5)<br/>• Pi-hole DNS Sinkhole (.6)"]
    end

    PVE --- OPN
    OPN --- SERVICES
    OPN -->|"LAN Trunk (192.168.18.0/24)"| AP2["Upper-Floor AP — Bridge Mode (192.168.18.11)"]
    AP2 -.->|"Wireless Backhaul (Universal Repeater)"| AP1["Lower-Floor AP — L2 Repeater (192.168.18.12)"]

    AP2 --> CLIENTS2["Upper-Floor Endpoints<br/>Static Pools: .21–.40"]
    AP1 --> CLIENTS1["Lower-Floor Endpoints & IoT<br/>Static (.21–.40) & Dynamic (.51–.240)"]
```

### IP Address Management (IPAM) Segmentation Plan (`192.168.18.0/24`)
| Subnet Range | Segment Classification | Purpose & Governance Policy |
| :--- | :--- | :--- |
| `.1 – .10` | **Core Infrastructure** | Primary OPNsense gateway (`.1`), Proxmox hypervisor (`.2`), VPN gateway (`.3`), internal application servers (`.4–.5`), and internal DNS sinkhole (`.6`). |
| `.11 – .20` | **Network Gear** | Dedicated management IPs for upper-floor Layer-2 bridge AP (`.11`) and lower-floor wireless repeater (`.12`). |
| `.21 – .40` | **Primary User Endpoints** | Deterministic DHCP static reservations grouped in 5-IP blocks per household user (`.21–.25`, `.26–.30`, `.31–.35`, `.36–.40`) for persistent host auditing. |
| `.51 – .240` | **Dynamic DHCP Pool** | Automated lease allocation for transient guest devices and smart home IoT endpoints, isolated from static reservation blocks. |

---

## 5. Technical Implementation

### 5.1 Layer-2 Topology Consolidation & Double NAT Elimination
* Reconfigured the upper-floor wireless router into pure **Layer-2 Access Point (Bridge) mode** (DHCP disabled, WAN port bypassed) so wireless clients bridge directly onto the OPNsense LAN broadcast domain.
* Configured the lower-floor router in **Universal Repeater mode** to extend wireless coverage across floors without instantiating a secondary NAT or DHCP server, successfully collapsing the network into a flat `/24` Layer-3 broadcast domain managed exclusively by OPNsense.

### 5.2 Gateway System Upgrade & Hypervisor Integration
* Executed a full system upgrade of the edge firewall to **OPNsense 26.7.10** (FreeBSD 15.1 base) to ensure up-to-date kernel networking and security patches.
* Installed **`os-qemu-guest-agent`** on OPNsense and enabled QEMU Guest Agent integration within Proxmox VE, enabling accurate guest IP reporting and clean ACPI/agent-driven hypervisor shutdowns.
* Scaled VM memory allocation from **3,072 MB to 4,096 MB (4 GB)** to accommodate real-time packet inspection buffers without inducing disk swap latency.

### 5.3 Deterministic IPAM & Dnsmasq DHCP Reservations
* Configured **Dnsmasq DNS & DHCP** on OPNsense to restrict automated dynamic leases to `192.168.18.51 – 192.168.18.240`, reserving `.1 – .50` strictly for infrastructure and static client mappings.
* Audited endpoint hardware addresses across household devices, disabling client-side *Randomized MAC* features on primary smartphones and laptops to ensure deterministic Layer-2 identification across both 2.4 GHz and 5 GHz SSIDs.
* Registered static DHCP host overrides mapping device hostnames and hardware MAC addresses to dedicated IP blocks (`.21 – .40`), enabling seamless internal DNS resolution.

### 5.4 Centralized Layer-7 Observability (`ntopng` + `Redis`)
* Deployed **`os-redis`** as a high-speed in-memory key-value datastore, hardened by binding strictly to localhost (`127.0.0.1:6379`) with **Protected Mode** enabled to prevent unauthorized network exposure.
* Deployed **`os-ntopng` (Community v7.0)** bound exclusively to the internal **LAN interface** (`vtnet0`) to avoid duplicate WAN/NAT flow counting, with local DNS response decoding enabled.
* Filtered telemetry views to **IPv4 Local Hosts** and applied persistent custom host labels in `ntopng` to maintain clear application-level visibility (QUIC, TLS, YouTube, Google, messaging protocols) per endpoint.

---

## 6. SecOps & Hardening Roadmap
* **Phase 2 — DNS Sinkhole Enforcement & Firewall Alias Policies:**
  * Implement NAT Port Forward rules on OPNsense to transparently intercept and redirect all outbound port `53` (DNS) traffic to the internal Pi-hole DNS sinkhole (`192.168.18.6`), preventing hardcoded client DNS bypasses.
  * Construct OPNsense **Firewall Aliases** mapped to the static user IP blocks (`.21–.40`) to enforce granular egress filtering and traffic shaping/QoS prioritization for latency-sensitive traffic.
* **Phase 3 — Intrusion Detection/Prevention (IDS/IPS) & SIEM Log Forwarding:**
  * Enable **Suricata** on the LAN interface initially in **IDS (alert-only) mode** using Emerging Threats rulesets to establish a baseline and suppress false positives before selectively enabling IPS blocking.
  * Configure remote syslog forwarding from OPNsense and Suricata to a centralized SIEM instance (**Wazuh**) for automated security event correlation and alerting.

---

## 7. Trade-offs & Tech/Systemic Debt
* **Layer-2 MAC Translation via Universal Repeater:** Due to ISP ONT bridge restrictions, the ground-floor repeater operates in Universal Repeater mode rather than pure WDS bridging, performing Layer-2 MAC address translation (masking downstream client OUIs behind the repeater's vendor MAC prefix). *Mitigation:* Applied persistent custom host identifiers in `ntopng` and multi-MAC static mappings in Dnsmasq where required.
* **Single Point of Failure (SPOF):** Hosting the primary edge firewall as a single VM on one Proxmox node introduces a temporary WAN outage window during hypervisor reboots or hardware maintenance. *Mitigation:* Standardized pre-maintenance VM snapshots and scheduled brief maintenance windows during off-peak hours.
* **Hypervisor vs. Guest Memory Reporting Discrepancy:** Proxmox VE displays ~100% guest memory allocation due to the absence of a native FreeBSD `virtio-balloon` memory-reclaim driver, whereas OPNsense internally reports **16.43% active RAM utilization** (~673 MB of 4,096 MB). *Mitigation:* Validated actual memory pressure and 0% swap usage directly through OPNsense telemetry rather than hypervisor-level memory bars.

---

## 8. Measurable Impact & ROI
* **100% Centralized Endpoint Visibility:** Consolidated real-time Layer-7 DPI and flow telemetry across **15+ active household and lab devices** into a single `ntopng` dashboard, eliminating NAT-induced visibility blind spots.
* **Deterministic IP Governance:** Segmented **100% of core infrastructure and primary user endpoints** into structured static IP blocks (`.1–.40`), eliminating IP address drift and enabling per-user bandwidth and protocol auditing.
* **Zero-CapEx Enterprise Architecture:** Delivered enterprise firewalling, local DNS/DHCP management, and real-time DPI on existing repurposed desktop hardware (`Intel i5-10400`) with only **16.43% internal RAM utilization** and **0% swap overhead**, avoiding ~$200–$400 in dedicated hardware appliance costs.

---

## 9. ATS CV Bullets (STAR/XYZ Format)
* **Re-engineered a multi-floor home lab network by deploying a virtualized OPNsense 26.7.10 edge firewall on Proxmox VE and reconfiguring cascaded routers into Layer-2 bridge/repeater topologies**, eliminating Double NAT bottlenecks and centralizing gateway routing across 15+ active endpoints with zero hardware CapEx.
* **Implemented centralized Layer-7 Deep Packet Inspection (DPI) by integrating `ntopng` v7.0 and localhost-hardened `Redis` on OPNsense**, achieving 100% real-time per-device application and bandwidth visibility while maintaining a lean 16.43% firewall RAM footprint.
* **Designed a deterministic IP Address Management (IPAM) scheme using Dnsmasq DHCP static reservations and local DNS overrides**, segmenting core infrastructure and user devices into structured `/24` blocks (`.1–.40`) and eliminating mobile MAC-randomization IP drift.
* **Hardened virtualized firewall operations by integrating QEMU Guest Agent telemetry and establishing a phased SecOps roadmap**, preparing the edge gateway for transparent DNS sinkhole redirection, Suricata IDS/IPS rule tuning, and Wazuh SIEM syslog ingestion.
