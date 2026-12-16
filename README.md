# Halbert Farias

**Security Engineer & IT Infrastructure Consultant** | Detection Engineering | SIEM & SOAR Architecture | Network Security | AI-Assisted SecOps

Founder of **[HiFi Solutions Services, LLC](https://hifisolutions.services)**, an IT & cybersecurity consulting firm focused on security monitoring, vulnerability management, CIS-aligned hardening, and resilient network infrastructure for small and mid-sized organizations in Northwest Indiana and remotely. I design, build, and operate production security systems end-to-end — from SIEM/NSM/EDR detection engineering and closed-loop SOAR containment to air-gapped security assessment appliances.

---

## What I Do

**Detection Engineering & Daily SecOps**
- SIEM monitoring, log correlation, and alert engineering across **Wazuh** and **Graylog 6.x** with 100+ custom detections mapped to **MITRE ATT&CK**
- Endpoint forensics and live response with **Velociraptor EDR**; network threat and C2 beacon hunting with **Zeek IDS**, **RITA**, and **AC-Hunter**
- Structured **NIST SP 800-61** investigation reports with timelines, host/network observables, and containment recommendations

**Closed-Loop SOAR & AI-Assisted Security Systems**
- Guardrailed **Model Context Protocol (MCP)** servers and local-LLM SIEM/SOAR pipelines pairing automated enrichment with human-in-the-loop **Slack** containment approvals
- Air-gapped posture, fingerprinting, and passive OSINT nodes backed by compact local **CISA KEV + FIRST EPSS + MITRE ATT&CK + CIS Controls v8.1.2** threat repositories
- Detection-gap validation mapping adversarial emulation scenarios directly against expected SIEM/EDR rule coverage

**Infrastructure, Network & Resilient Edge Engineering**
- Segmented VLAN/DMZ architectures and firewall policy design on **Ubiquiti UniFi** (`UDM Pro`, managed switches, wireless APs) and **Tailscale** zero-trust overlays
- Multi-node **Proxmox VE** virtualization clusters and **TrueNAS SCALE (ZFS)** storage infrastructure
- Portable `ARM64` and `x86_64` edge assessment appliances and off-grid LoRa/mesh telemetry nodes

**Consulting, Hardening & Compliance**
- Multi-platform **Ansible** toolkits (Linux, Windows, macOS) for **CIS Controls v8.1.2** baseline audits, automated fleet health checks, and prioritized remediation roadmaps
- Vulnerability management using **GVM/OpenVAS** prioritized by real-world exploitation metrics (**CISA KEV + FIRST EPSS**)
- **Active Directory** & hybrid identity posture assessments (**PingCastle**, DNS/SPF/DMARC/TLS/OIDC hygiene)

---

## Security & Engineering Stack

| Layer | Tools & Platforms |
|-------|-------------------|
| **SIEM & Log Management** | Wazuh (100+ custom ATT&CK-mapped rules), Graylog 6.x, Syslog-ng |
| **SOAR & Autonomous SecOps** | Custom closed-loop SOAR & triage pipelines, Shuffle SOAR, FastMCP threat-hunting & guardrailed containment servers, Slack human-in-the-loop approvals |
| **Local AI & Off-Grid Intel** | Local LLM inference (`llama.cpp`, Ollama), air-gapped cyber chat & assessment studio, SQLite FTS5 threat intel (CISA KEV, NVD, FIRST EPSS, MITRE ATT&CK, CIS v8.1.2, Sigma, Exploit-DB) |
| **Network Security Monitoring** | Zeek IDS (custom TSV/JSON decoders), RITA & AC-Hunter C2 beacon analysis |
| **Endpoint Security & DFIR** | Velociraptor EDR, Wazuh FIM/SCA, Sysmon, DeepBlueCLI, CyberChef |
| **Vulnerability & Identity Posture** | GVM/OpenVAS, PingCastle AD audits, TLS/HTTP/SPF/DMARC/OIDC posture auditing |
| **Network, Compute & Edge** | Ubiquiti UniFi (UDM Pro, VLAN segmentation, IDS/IPS), Proxmox VE, TrueNAS SCALE (ZFS), Tailscale, ARM64/x86 edge nodes, MeshCore & Reticulum off-grid mesh |
| **Automation & Compliance** | Ansible (20+ multi-OS playbooks), Python, Bash, Docker, CIS Benchmarks & CIS Controls v8.1.2 |

---

## Public Portfolio Toolkits

Sanitized, client- and lab-tested reference implementations published directly in this repository:

| Toolkit | Description |
|---------|-------------|
| [`homelab-soc-infrastructure/`](homelab-soc-infrastructure/) | Reference SOC stack — custom Wazuh, Zeek, and RITA detection rules & decoders, Ansible AD-lab and CIS hardening playbooks, Docker service compositions (Velociraptor, Zabbix, Netbox), and TrueNAS ZFS persistence scripts |
| [`infrastructure-automation/`](infrastructure-automation/) | Multi-platform Ansible assessment scaffolds (`hifi-health-check` and `hifi-security-audit` for Linux, Windows, and macOS) generating executive Markdown compliance & remediation reports, plus security agent deployment playbooks and DeepBlueCLI integration |

---

## Free Public Security Web Tools

Browser-based security utilities built and hosted by HiFi Solutions (no sign-up required):

| Tool | Description |
|------|-------------|
| [**PRISM**](https://prism.hifisolutions.services) | *Phishing Reconnaissance & Inspection Security Module* — URL & email header inspection, breach checks, and step-by-step data broker opt-out guides |
| [**ScamShield**](https://scamshield.hifisolutions.services) | Phone number risk scoring (`0–100`) correlating FTC complaint data, carrier metadata, and community scam reports |
| [**DECODE**](https://decode.hifisolutions.services) | *Digital Evidence & Certificate Object Decoding Engine* — 100% client-side Base64 payload decoding, JSON formatting, X.509 certificate parsing, and SAN extraction |
| [**Cyber Intelligence Hub**](https://hifisolutions.services/intel/) | Curated live threat intelligence, vulnerability advisories, government alerts, and security briefings |

---

## Selected Private Engineering Systems

Active production and R&D platforms maintained in private repositories for operational security:

| System | Focus & Architecture |
|--------|----------------------|
| **Talos & Talos SOAR** *(Private)* | Multi-source SIEM/NSM orchestrator, Watchtower SOC/CVE/beacon dashboard, and closed-loop SOAR engine correlating **Wazuh, Graylog 6.x, Zeek, RITA, AC-Hunter, and TRIAGE** with **NIST SP 800-61** reporting and Slack-approved firewall/EDR containment |
| **Artemis MCP** *(Private)* | Hardened **FastMCP** server suite exposing Wazuh, Zeek, RITA, and Velociraptor threat-hunting tools alongside JWT-authenticated, policy-guardrailed remediation workflows |
| **ARES** *(Private)* | Multi-architecture (`x86_64` / `ARM64`) **off-grid cyber chat, security posture, fingerprinting & passive OSINT studio** routing across local OffSec GGUF/Ollama models with 17 RoE-scoped diagnostic tools, offline Sigma/Exploit-DB search, and a `<25 MB` CISA KEV + EPSS + MITRE ATT&CK + CIS Controls v8.1.2 database |
| **Labrys** *(Private)* | Purple-team adversarial emulation & detection-verification catalog linking MITRE ATT&CK techniques directly to expected SIEM/EDR rule IDs to surface coverage gaps |
| **VNET Off-Grid Mesh** *(Private)* | Resilient field communications & edge telemetry nodes combining LoRa (**MeshCore** / **Reticulum**), RTL-SDR NOAA emergency decoding, and local status dashboards |

---

## Lab & Validation Infrastructure

- **Compute & Virtualization** — Proxmox VE cluster hosting Windows Server / Active Directory, Linux services, isolated purple-team validation VLANs, and Docker hosts
- **Network & Segmentation** — Ubiquiti UniFi stack (UDM Pro, managed switches, wireless APs) enforcing zone-based VLAN segmentation, IDS/IPS, and Tailscale mesh access
- **Storage** — TrueNAS SCALE with ZFS pools and high-throughput 20 Gbps direct-attach storage links for VM backing, backups, and evidence retention
- **Air-Gapped AI & Edge Nodes** — Dedicated local GPU/CPU LLM workstation and portable Raspberry Pi 5 / x86 field appliances for off-grid threat research and posture validation

---

## Consulting & Contact

**HiFi Solutions Services, LLC** provides cybersecurity and IT infrastructure consulting for small and mid-sized businesses across **Northwest Indiana** and remotely:

- **Security Assessments & Compliance:** Vulnerability assessments, **CIS Controls v8.1.2** & **NIST SP 800-53 / 800-171** mapping, defensive controls reviews, and Active Directory posture audits
- **Managed Detection & Security Monitoring:** **Wazuh / Graylog SIEM**, **Zeek IDS**, and **Velociraptor EDR** deployment, custom MITRE ATT&CK rule engineering, and ongoing alert triage
- **Network & Infrastructure Design:** Segmented VLAN/firewall architectures (**Ubiquiti UniFi**, **pfSense**, **Fortinet**), **Proxmox VE** virtualization, and structured infrastructure deployments

**Get in Touch**
- **Website:** [hifisolutions.services](https://hifisolutions.services)
- **Book a Free Security Assessment:** [hifisolutions.services/#contact](https://hifisolutions.services/#contact)
- **Email:** [info@hifisolutions.services](mailto:info@hifisolutions.services)
- **LinkedIn:** [linkedin.com/in/halbert-farias](https://www.linkedin.com/in/halbert-farias)
