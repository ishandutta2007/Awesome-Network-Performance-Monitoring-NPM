# Awesome-Network-Performance-Monitoring-NPM

# Top Network Performance Monitoring (NPM) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Flow Analysis, Synthetic Testing & Self-Hosted Network Observability*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Network Performance Monitoring (NPM)**. These tools help network engineers see what is actually happening on the wire—who is talking to whom, which paths are slow, where packets are dropping—by collecting flow records, running synthetic probes, or analyzing packets, rather than relying on device-level SNMP counters alone.

**Examples** include Dynatrace NPM, Kentik, ThousandEyes, Datadog NPM, ExtraHop, SolarWinds NPM, NetScout, Auvik, LogicMonitor, ManageEngine OpManager, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the flow-analysis and synthetic-probing layers**, though the tools solve different problems. **Akvorado** is the most complete open-source flow collector—receives NetFlow/IPFIX and sFlow, enriches with SNMP interface names and GeoIP, stores in ClickHouse, and presents a Sankey diagram web UI . **RouteLens** provides agentless path tracing with MTR, ICMP, and SSH bandwidth testing in a single binary . **network-pinger** offers real-time latency, jitter, and packet loss monitoring with Prometheus integration and automatic problem classification . The gap versus SaaS is **managed scale and deep packet analysis**—Kentik's credit-based synthetic monitoring includes AI-driven analysis and autonomous test configuration , ThousandEyes bills per unit for off-net tests across regions , and ExtraHop/NetScout provide packet-level forensics that open-source flow collectors do not.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Kentik](https://www.kentik.com/)**  
  **Network observability platform** with **credit-based synthetic monitoring pricing**—predictable costs, automatic credit calculation per test, and alerts before running out of credits . **AI-driven analysis** and **autonomous test configuration** included without purchasing separate tools . **Best for**: network teams wanting synthetic monitoring with predictable credit-based pricing and AI-assisted test management.

- **[ThousandEyes (Cisco)](https://www.thousandeyes.com/)**  
  **Synthetic monitoring across Cloud, Enterprise, and Device Agents**—Connected Devices licensing uses a **license plus unit consumption model** . **Device Agent license** covers on-net network-layer tests (Responsiveness/latency under load, Latency/loss/disconnections) for free; **off-net tests** consume units at region-specific fractional rates (US, EU-W, APJC, LATAM, MENA, AUS) . **Unit consumption**: Responsiveness billed per execution; Latency/loss/disconnection, Jitter, and Ping billed **per cycle** (flat monthly rate regardless of test frequency) . **Example**: 100 devices running 12 responsiveness tests/hour for 31 days at 1/100 units per test = **8,928.01 units** . **Best for**: enterprises needing global synthetic monitoring with granular cost control across regions.

- **[Dynatrace](https://www.dynatrace.com/)**  
  **Network Performance Monitoring** within the **Dynatrace Platform Subscription (DPS)**—one annual commitment at the platform level, drawdown at transparent rate-card pricing . **No overage premiums**—consumption beyond commitment continues on-demand at the same rates . **Pricing examples**: Full-Stack Monitoring at **$0.01 per memory-GiB-hour**; Infrastructure Monitoring at **$0.04 per hour per host**; Kubernetes Platform Monitoring at **$0.002 per hour per pod** . **Best for**: Dynatrace customers wanting NPM integrated with full-stack observability under a single commitment.

- **[Datadog NPM](https://www.datadoghq.com/)**  
  **Network Performance Monitoring** with **per-unit pricing** (annual/monthly/on-demand): **Network Path $6.25–$9 per 1K tests/month**; **Cloud Network Monitoring $6.25–$9 per network host/month**; **Network Device Monitoring $8.75–$12.75 per device/month**; **Wireless Access Point Monitoring $5–$7.20 per device/month**; **NetFlow Monitoring $11.25–$16.25 per infra host/month** . **Best for**: Datadog customers wanting NPM integrated with APM, logs, and infrastructure metrics.

- **[ExtraHop](https://www.extrahop.com/)**  
  **Network detection and response** with **packet-level forensics**—reveals threats and performance issues that flow-based tools miss. **Best for**: security and network teams needing deep packet inspection and forensic analysis.

- **[NetScout](https://www.netscout.com/)**  
  **Adaptive Session Intelligence** instrumentation—**vSTREAM virtual appliance** provides the same visibility in virtualized and cloud infrastructures as physical environments . **vSTREAM license (8 vCPU)**: **$9,556.99** . **Best for**: enterprises needing packet-level visibility across physical, virtual, and cloud networks.

- **[SolarWinds NPM](https://www.solarwinds.com/network-performance-monitor)**  
  **SNMP-based network monitoring** with real-time views, dashboards, auto-updating topology maps, and automated discovery . **SLX subscription renewal (1 year, unlimited elements)**: **$166.56** . **Best for**: organizations wanting SNMP-based device monitoring with topology mapping.

- **[Auvik](https://www.auvik.com/)**  
  **Cloud-based network management** with **per-device pricing** across three categories: network devices, infrastructure devices, and edge devices . **Two tiers**: **Basic** and **Core** (adds advanced analytics, troubleshooting tools, extended monitoring) . **Volume discounts** as device counts increase . **Example**: small business Core tier with 5 network devices + 5 servers + 100 workstations = **~$315/month**; mid-size (25 network + 10 servers + 500 workstations) = **~$1,250/month**; multi-site (100 network + 20 infrastructure) = **~$1,950/month** . **Best for**: MSPs and IT teams wanting per-device network monitoring with automatic server/endpoint inclusion.

- **[LogicMonitor](https://www.logicmonitor.com/)**  
  **Hybrid observability** with **Hybrid Unit pricing**—one unit = one on-prem collector device, one cloud IaaS, seven cloud PaaS, or five wireless access points (Kubernetes counts by pod: seven pods = one unit) . **Packages**: **Essentials $16/hybrid unit** (max 999 units); **Advanced $27/hybrid unit**; **Signature + Edwin AI $53/hybrid unit** . **NetFlow monitoring** included in Hybrid Observability features . **Best for**: organizations wanting flexible hybrid resource units across on-prem, cloud, and edge.

- **[ManageEngine OpManager](https://www.manageengine.com/network-monitoring/)**  
  **Device-based licensing**—monitor any number of interfaces, disk volumes, and sensors per device . **Standard Edition**: from **$95** (10 devices) to **$4,095** (1,000 devices) . **Professional Edition**: from **$145** (10 devices) to **$5,995** (1,000 devices) . **Add-ons**: NFA (NetFlow Analyzer) from **$198**; NCM (Network Configuration Manager) from **$190**; Firewall add-on from **$495**; IPAM & SPM from **$110** . **Best for**: organizations wanting device-based network monitoring with modular add-ons.

## Open-Source GitHub Projects

- **[Akvorado](https://github.com/akvorado/akvorado)**  
  **Open-source NetFlow/IPFIX/sFlow collector, enricher, and visualizer** (AGPLv3, developed by Free, a French ISP) . **Pipeline**: receives flows from routers → enriches with **SNMP interface names** and **GeoIP (IPinfo databases)** → stores in **ClickHouse** → presents a **Sankey diagram web UI** showing traffic by source ASN, destination ASN, IP version, port, and more . **Deployment**: official Docker Compose quickstart handles ClickHouse, Kafka, and Akvorado service; runs on a SOHO-scale NUC (AMD Ryzen 5, 32GB RAM, 1TB SSD) . **Prerequisites**: Docker/Compose, SNMP enabled on router, NetFlow v9/IPFIX export configured . **Grafana plugin** available . **Demo**: demo.akvorado.net with fake data . **Best for**: network engineers wanting self-hosted flow analysis with real-time visualization—accepting ClickHouse operational ownership.

- **[RouteLens](https://github.com/yuanweize/RouteLens)**  
  **Agentless network observability platform** (MIT, v1.4.0, Go)—single binary with **Ping, MTR traceroute, and SSH-based bandwidth testing** . **Features**: JWT authentication, login rate limiting (5/min), input sanitization, **auto GeoIP database download** and hop enrichment, **historical metrics** (time-series charts for latency, packet loss, bandwidth trends), target control without deletion . **Deployment**: Docker (`--cap-add NET_RAW --cap-add NET_ADMIN`), Docker Compose, or systemd service . **Architecture**: scheduler → MTR prober, ICMP prober, SSH speed test → SQLite . **Best for**: teams wanting agentless path tracing and latency monitoring in a single binary—no agents on targets.

- **[network-pinger](https://pypi.org/project/network-pinger/)**  
  **Asynchronous network monitoring** with **Rich-based terminal interface** (MIT) . **Real-time metrics**: current/best/average/peak/median/jitter/p95 latency, dual sparkline charts, packet loss detection . **DNS monitoring**: parallel A/AAAA/CNAME/MX/TXT/NS record monitoring, cached vs. uncached resolution, multiple resolver comparison . **Smart alerts**: audio + visual alerts, **adaptive thresholds** that learn normal network behavior, automatic problem classification (ISP/local network/DNS/MTU), recurring incident detection, hop discovery via traceroute with parallel ping per hop, geolocation (ASN/country) per node . **Route analysis**: route change detection, automatic traceroute snapshot saving on problems . **Network metrics**: public IP change tracking, MTU/path MTU detection . **Prometheus integration**; Docker/Kubernetes Helm chart ready . **Best for**: sysadmins and DevOps engineers wanting real-time connection monitoring with automatic diagnostics and Prometheus export.

### Additional Strong Open-Source Options

- **Prometheus + Grafana** — Metrics collection and visualization stack; pairs with SNMP exporters and flow collectors for network dashboards. **Best for**: teams wanting customizable dashboards on top of collected network metrics.
- **SNMP Exporter** — Prometheus exporter for SNMP devices; collects interface counters, device health, and topology data. **Best for**: integrating SNMP-based device metrics into Prometheus.

**Frameworks for building custom systems**: For **flow analysis with real-time visualization**, **Akvorado** provides NetFlow/IPFIX/sFlow collection, SNMP/GeoIP enrichment, ClickHouse storage, and Sankey diagrams . For **agentless path tracing and latency monitoring**, **RouteLens** delivers MTR, ICMP, and SSH bandwidth testing in a single binary . For **real-time connection monitoring with automatic diagnostics**, **network-pinger** offers adaptive thresholds, problem classification, and Prometheus integration . **No open-source project matches Kentik's AI-driven synthetic monitoring** , **ThousandEyes' global off-net test infrastructure** , or **ExtraHop/NetScout's packet-level forensics** .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Flow analysis vs. synthetic monitoring vs. packet forensics are distinct**: Akvorado is a **flow collector**—it analyzes traffic records (NetFlow/IPFIX/sFlow) exported by routers . RouteLens and network-pinger are **synthetic probing tools**—they actively measure latency, loss, and path changes . ExtraHop and NetScout are **packet forensics platforms**—they capture and inspect actual packets . These solve different problems and are often combined.
- **Akvorado requires router configuration**: You need SNMP enabled and NetFlow/IPFIX export configured on your router pointing at the Akvorado host . Without SNMP, interface names appear as numbers and Akvorado may not ingest flows at all .
- **ThousandEyes unit consumption is granular and region-specific**: Off-net network-layer tests consume units at region-specific fractional rates; Responsiveness is billed per execution while Latency/loss/disconnection, Jitter, and Ping are billed per cycle (flat monthly rate regardless of frequency) . Model costs against your actual test cadence and region mix.
- **Auvik and LogicMonitor use device-based pricing that rewards scale**: Auvik's per-device pricing decreases with volume (small business ~$315/month; mid-size ~$1,250/month; multi-site ~$1,950/month) . LogicMonitor's Hybrid Unit bundles on-prem, cloud IaaS, PaaS, and wireless APs—seven cloud PaaS or five APs count as one unit . Kubernetes counts by pod (seven pods = one unit), not by node .
- **Datadog NPM pricing is per-unit and varies by billing model**: Annual billing is cheapest; on-demand is most expensive . Network Path is per 1K tests/month while Cloud Network Monitoring is per network host/month . Verify which unit applies to your use case before budgeting.

---

**Made for network engineers, SREs, and infrastructure teams evaluating network performance monitoring and flow analysis infrastructure.**  
Let's make NPM choices more open, flow-aware, and honestly scoped.
