![Awesome Network Performance Monitoring Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/isaandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌐 Awesome-Network-Performance-Monitoring-NPM

## Top Network Performance Monitoring (NPM) Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Flow Analysis, Synthetic Testing & Self-Hosted Network Observability*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Network Performance Monitoring (NPM)**. These tools help network engineers see what is actually happening on the wire—who is talking to whom, which paths are slow, where packets are dropping—by collecting flow records, running synthetic probes, or analyzing packets, rather than relying on device-level SNMP counters alone.



**Examples** include Dynatrace NPM, Kentik, ThousandEyes, Datadog NPM, ExtraHop, SolarWinds NPM, NetScout, Auvik, LogicMonitor, ManageEngine OpManager, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a **genuine open-source presence at the flow-analysis and synthetic-probing layers**, though the tools solve different problems. **Akvorado** is the most complete open-source flow collector—receives NetFlow/IPFIX and sFlow, enriches with SNMP interface names and GeoIP, stores in ClickHouse, and presents a Sankey diagram web UI . **RouteLens** provides agentless path tracing with MTR, ICMP, and SSH bandwidth testing in a single binary . **network-pinger** offers real-time latency, jitter, and packet loss monitoring with Prometheus integration and automatic problem classification . The gap versus SaaS is **managed scale and deep packet analysis**—Kentik's credit-based synthetic monitoring includes AI-driven analysis and autonomous test configuration , ThousandEyes bills per unit for off-net tests across regions , and ExtraHop/NetScout provide packet-level forensics that open-source flow collectors do not.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global **Network Performance Monitoring (NPM)** market is valued at approximately **$3.4 billion to $4.4 billion** (and projected to grow at a **7%–9.2% CAGR** toward $9B–$12B over the next decade as multi-cloud and hybrid architectures expand). The sector is **moderately consolidated at the top**—with incumbents like Cisco, NetScout, and SolarWinds holding significant enterprise share—while remaining **fragmented across the broader mid-market and cloud-native observability space**, where specialized and eBPF/AI-driven platforms compete for modern workloads.

## ☁️ SaaS/Hosted Platforms

| Product | Focus & Best For | Starting Price | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[ThousandEyes (Cisco)](https://www.thousandeyes.com/)** | Synthetic monitoring across Cloud, Enterprise, and Device Agents; enterprises needing global synthetic monitoring with granular cost control | ~$9.84/unit/year (min 1,500 units) or ~$72/user/year (Endpoint Essentials) | 15-day free trial (no credit card required; pre-provisioned Cloud Agents & SaaS tests) | ~$53B+ annual revenue / ~$200B+ market cap (Cisco parent; acquired ThousandEyes for ~$1B) |
| **[Datadog NPM](https://www.datadoghq.com/)** | Per-unit NPM integrated with APM, logs, and infrastructure metrics | $6.25/1K tests/mo (Network Path) or $6.25/host/mo (Cloud Network) | Free forever tier up to 5 hosts (1-day metric retention) + 14-day full-platform free trial | ~$4.5B TTM revenue / ~$63B enterprise value |
| **[Dynatrace](https://www.dynatrace.com/)** | Full-stack observability & NPM under Dynatrace Platform Subscription (DPS) | $0.01/memory-GiB-hour (Full-Stack) or $0.04/host-hour (Infrastructure) | 14-day free trial (full-stack observability & security platform) | ~$2.18B–$2.20B TTM revenue / ~$13B–$14B market cap |
| **[ManageEngine OpManager](https://www.manageengine.com/network-monitoring/)** | Device-based network monitoring with modular add-ons (NFA, NCM, IPAM) | $95 (Standard Edition, 10 devices) / $145 (Professional, 10 devices) | Free forever Edition up to 3 devices + 30-day full-featured trial (Windows/Linux) | $1B+ annual revenue (Zoho Corp parent, bootstrapped/private) |
| **[NetScout](https://www.netscout.com/)** | Adaptive Session Intelligence (ASI) packet-level visibility across physical, virtual, and cloud networks | $9,556.99 (vSTREAM virtual appliance, 8 vCPU license) | 30-day vendor-supervised enterprise Proof-of-Concept (POC) trial | ~$850M–$890M annual revenue / ~$2.1B–$2.6B market cap |
| **[SolarWinds NPM](https://www.solarwinds.com/network-performance-monitor)** | SNMP-based device monitoring with real-time dashboards and auto-updating topology maps | ~$8/node/month (Observability Self-Hosted Essentials); $166.56 SLX 1-yr renewal | 30-day fully functional free trial | ~$700M+ annual revenue / multi-billion-dollar market cap |
| **[LogicMonitor](https://www.logicmonitor.com/)** | Hybrid observability with Hybrid Unit pricing across on-prem, cloud, and edge | $16/hybrid unit/month (Essentials, max 999 units) | 15-day free trial across tiered plans | ~$556M+ est. ARR / ~$2.4B valuation |
| **[ExtraHop](https://www.extrahop.com/)** | Network detection and response (NDR) with deep packet inspection and forensics | Custom enterprise quote (by Gbps throughput or device count) | 14-to-30-day Proof-of-Concept (POC) deployment with hardware/virtual sensors | $200M+ ARR / $900M acquisition valuation (2021) |
| **[Auvik](https://www.auvik.com/)** | Cloud-based per-device network management for MSPs and IT teams | ~$315/month (Core tier: 5 network devices + 5 servers + 100 workstations) | 14-day free trial (full feature access, no credit card; no network data export) | Private (PE-backed by Great Hill Partners & Golub Capital) |
| **[Kentik](https://www.kentik.com/)** | Credit-based synthetic monitoring and flow analytics with AI-driven analysis | $2,000/month (Kentik Pro, billed annually) | 30-day free trial (includes ~5M synthetic test credits for cloud, device & flow analytics) | ~$25M–$47M est. ARR / ~$350M–$380M pre-acquisition valuation (acquired by Infoblox) |



## 🛠️ Open-Source GitHub Projects

- **[ntopng](https://github.com/ntop/ntopng)** [![GitHub stars](https://img.shields.io/github/stars/ntop/ntopng?style=social&color=white)](https://github.com/ntop/ntopng/stargazers)  
  **High-speed web-based traffic analysis and flow collection** (GPLv3, C++/Lua)—provides real-time deep packet inspection (nDPI), NetFlow/sFlow/IPFIX collection, latency/jitter metrics, and host-level traffic visibility. **Best for**: teams needing a mature, feature-rich self-hosted traffic analyzer and flow probe.

- **[blackbox_exporter](https://github.com/prometheus/blackbox_exporter)** [![GitHub stars](https://img.shields.io/github/stars/prometheus/blackbox_exporter?style=social&color=white)](https://github.com/prometheus/blackbox_exporter/stargazers)  
  **Official Prometheus blackbox prober** (Apache-2.0, Go)—probes endpoints over HTTP, HTTPS, DNS, TCP, ICMP, and gRPC to measure latency, TLS certificate expiry, and availability. **Best for**: Prometheus/Grafana users needing lightweight synthetic endpoint and network probing.

- **[LibreNMS](https://github.com/librenms/librenms)** [![GitHub stars](https://img.shields.io/github/stars/librenms/librenms?style=social&color=white)](https://github.com/librenms/librenms/stargazers)  
  **Auto-discovering PHP/MySQL/SNMP network monitoring system** (GPLv3)—supports CDP, FDP, LLDP, OSPF, BGP, SNMP, and ARP discovery with alerting, distributed polling, and billing. **Best for**: organizations wanting a full-featured, open-source SNMP-based network monitoring platform.

- **[Akvorado](https://github.com/akvorado/akvorado)** [![GitHub stars](https://img.shields.io/github/stars/akvorado/akvorado?style=social&color=white)](https://github.com/akvorado/akvorado/stargazers)  
  **Open-source NetFlow/IPFIX/sFlow collector, enricher, and visualizer** (AGPLv3, developed by Free, a French ISP). **Pipeline**: receives flows from routers → enriches with **SNMP interface names** and **GeoIP (IPinfo databases)** → stores in **ClickHouse** → presents a **Sankey diagram web UI** showing traffic by source ASN, destination ASN, IP version, port, and more. **Deployment**: official Docker Compose quickstart handles ClickHouse, Kafka, and Akvorado service. **Best for**: network engineers wanting self-hosted flow analysis with real-time visualization—accepting ClickHouse operational ownership.

- **[SmokePing](https://github.com/oetiker/SmokePing)** [![GitHub stars](https://img.shields.io/github/stars/oetiker/SmokePing?style=social&color=white)](https://github.com/oetiker/SmokePing/stargazers)  
  **Classic latency measurement and smoke-graphing tool** (GPLv2, Perl)—measures, stores, and displays latency, latency distribution (jitter), and packet loss across distributed slaves. **Best for**: ISPs and network engineers wanting long-term, high-precision latency and jitter trend graphs.

- **[RouteLens](https://github.com/yuanweize/RouteLens)** [![GitHub stars](https://img.shields.io/github/stars/yuanweize/RouteLens?style=social&color=white)](https://github.com/yuanweize/RouteLens/stargazers)  
  **Agentless network observability platform** (MIT, v1.4.0, Go)—single binary with **Ping, MTR traceroute, and SSH-based bandwidth testing**. **Features**: JWT authentication, login rate limiting (5/min), input sanitization, **auto GeoIP database download** and hop enrichment, **historical metrics** (time-series charts for latency, packet loss, bandwidth trends). **Best for**: teams wanting agentless path tracing and latency monitoring in a single binary—no agents on targets.



- **[network-pinger](https://pypi.org/project/network-pinger/)**  

  **Asynchronous network monitoring** with **Rich-based terminal interface** (MIT) . **Real-time metrics**: current/best/average/peak/median/jitter/p95 latency, dual sparkline charts, packet loss detection . **DNS monitoring**: parallel A/AAAA/CNAME/MX/TXT/NS record monitoring, cached vs. uncached resolution, multiple resolver comparison . **Smart alerts**: audio + visual alerts, **adaptive thresholds** that learn normal network behavior, automatic problem classification (ISP/local network/DNS/MTU), recurring incident detection, hop discovery via traceroute with parallel ping per hop, geolocation (ASN/country) per node . **Route analysis**: route change detection, automatic traceroute snapshot saving on problems . **Network metrics**: public IP change tracking, MTU/path MTU detection . **Prometheus integration**; Docker/Kubernetes Helm chart ready . **Best for**: sysadmins and DevOps engineers wanting real-time connection monitoring with automatic diagnostics and Prometheus export.



### Additional Strong Open-Source Options



- **Prometheus + Grafana** — Metrics collection and visualization stack; pairs with SNMP exporters and flow collectors for network dashboards. **Best for**: teams wanting customizable dashboards on top of collected network metrics.

- **SNMP Exporter** — Prometheus exporter for SNMP devices; collects interface counters, device health, and topology data. **Best for**: integrating SNMP-based device metrics into Prometheus.



**Frameworks for building custom systems**: For **flow analysis with real-time visualization**, **Akvorado** provides NetFlow/IPFIX/sFlow collection, SNMP/GeoIP enrichment, ClickHouse storage, and Sankey diagrams . For **agentless path tracing and latency monitoring**, **RouteLens** delivers MTR, ICMP, and SSH bandwidth testing in a single binary . For **real-time connection monitoring with automatic diagnostics**, **network-pinger** offers adaptive thresholds, problem classification, and Prometheus integration . **No open-source project matches Kentik's AI-driven synthetic monitoring** , **ThousandEyes' global off-net test infrastructure** , or **ExtraHop/NetScout's packet-level forensics** .



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Network-Performance-Monitoring-NPM&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Network-Performance-Monitoring-NPM&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Network Performance Monitoring**! 🙏

If you found this list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your network engineering and SRE peers

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Flow analysis vs. synthetic monitoring vs. packet forensics are distinct**: Akvorado is a **flow collector**—it analyzes traffic records (NetFlow/IPFIX/sFlow) exported by routers . RouteLens and network-pinger are **synthetic probing tools**—they actively measure latency, loss, and path changes . ExtraHop and NetScout are **packet forensics platforms**—they capture and inspect actual packets . These solve different problems and are often combined.

- **Akvorado requires router configuration**: You need SNMP enabled and NetFlow/IPFIX export configured on your router pointing at the Akvorado host . Without SNMP, interface names appear as numbers and Akvorado may not ingest flows at all .

- **ThousandEyes unit consumption is granular and region-specific**: Off-net network-layer tests consume units at region-specific fractional rates; Responsiveness is billed per execution while Latency/loss/disconnection, Jitter, and Ping are billed per cycle (flat monthly rate regardless of frequency) . Model costs against your actual test cadence and region mix.

- **Auvik and LogicMonitor use device-based pricing that rewards scale**: Auvik's per-device pricing decreases with volume (small business ~$315/month; mid-size ~$1,250/month; multi-site ~$1,950/month) . LogicMonitor's Hybrid Unit bundles on-prem, cloud IaaS, PaaS, and wireless APs—seven cloud PaaS or five APs count as one unit . Kubernetes counts by pod (seven pods = one unit), not by node .

- **Datadog NPM pricing is per-unit and varies by billing model**: Annual billing is cheapest; on-demand is most expensive . Network Path is per 1K tests/month while Cloud Network Monitoring is per network host/month . Verify which unit applies to your use case before budgeting.



---



**Made for network engineers, SREs, and infrastructure teams evaluating network performance monitoring and flow analysis infrastructure.**  

Let's make NPM choices more open, flow-aware, and honestly scoped.
