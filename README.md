<p align="center">
  <img src="assets/banner.svg" alt="Awesome Automated Telemetry Collection Agent Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Automated-Telemetry-Collection-Agent/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Automated-Telemetry-Collection-Agent?style=social" alt="GitHub stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Automated Telemetry Collection Agent [![Awesome](https://awesome.re/badge.svg)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)

> **The ultimate curated directory of open-source automated telemetry collection agents, OpenTelemetry collectors, zero-code eBPF auto-instrumentation tools, log shippers, Kubernetes metrics exporters, and enterprise SaaS observability platforms.** 🌟 *Star this repo if you find it useful!* 🌟

**Keywords:** `opentelemetry` · `telemetry-collection` · `observability` · `ebpf` · `auto-instrumentation` · `monitoring` · `log-shipper` · `kubernetes-metrics` · `prometheus` · `apm`

---

## 📋 Contents

- [🛠️ Open-Source Software](#️-open-source-software)
  - [🔄 Unified Telemetry Collectors, Routers & Observability Pipelines](#-unified-telemetry-collectors-routers--observability-pipelines)
  - [⚡ eBPF Zero-Code Auto-Instrumentation & Kernel Telemetry Agents](#-ebpf-zero-code-auto-instrumentation--kernel-telemetry-agents)
  - [📜 Log Shippers, Forwarders & High-Throughput Log Collectors](#-log-shippers-forwarders--high-throughput-log-collectors)
  - [📊 Host, System, Container & Kubernetes Metrics Collection Agents](#-host-system-container--kubernetes-metrics-collection-agents)
  - [🧩 OpenTelemetry Language Auto-Instrumentation Agents & SDKs](#-opentelemetry-language-auto-instrumentation-agents--sdks)
  - [🛡️ Security, Endpoint & Network Flow Telemetry Agents](#️-security-endpoint--network-flow-telemetry-agents)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
  - [📈 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🛠️ Open-Source Software

### 🔄 Unified Telemetry Collectors, Routers & Observability Pipelines

* **[Vector (Datadog)](https://vector.dev)** [![GitHub stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers) - High-performance, memory-safe open-source observability data pipeline written in Rust for collecting, transforming, and routing logs and metrics at massive scale. ([Source Code](https://github.com/vectordotdev/vector))
* **[Telegraf (InfluxData)](https://influxdata.com)** [![GitHub stars](https://img.shields.io/github/stars/influxdata/telegraf?style=social&color=white)](https://github.com/influxdata/telegraf/stargazers) - Server-based open-source plugin-driven agent written in Go featuring 300+ input, processor, and output plugins for metrics, events, and logs. ([Source Code](https://github.com/influxdata/telegraf))
* **[Elastic Beats & Elastic Agent](https://elastic.co)** [![GitHub stars](https://img.shields.io/github/stars/elastic/beats?style=social&color=white)](https://github.com/elastic/beats/stargazers) - Family of lightweight, single-purpose open-source data shippers (Filebeat, Metricbeat, Packetbeat, Auditbeat, Heartbeat) for forwarding operational telemetry. ([Source Code](https://github.com/elastic/beats))
* **[OpenTelemetry Collector](https://opentelemetry.io)** [![GitHub stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers) - CNCF vendor-neutral open-source telemetry pipeline for receiving, processing, transforming, and exporting traces, metrics, and logs across 100+ backends. ([Source Code](https://github.com/open-telemetry/opentelemetry-collector))
* **[OpenTelemetry Collector Contrib](https://opentelemetry.io)** [![GitHub stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector-contrib/stargazers) - Community-maintained repository of receivers, processors, exporters, and extensions for the OpenTelemetry Collector. ([Source Code](https://github.com/open-telemetry/opentelemetry-collector-contrib))
* **[Grafana Alloy](https://grafana.com)** [![GitHub stars](https://img.shields.io/github/stars/grafana/alloy?style=social&color=white)](https://github.com/grafana/alloy/stargazers) - Open-source OpenTelemetry Collector distribution with built-in Prometheus pipelines, Pyroscope continuous profiling, Loki log shipping, and Beyla eBPF auto-instrumentation. ([Source Code](https://github.com/grafana/alloy))

---

### ⚡ eBPF Zero-Code Auto-Instrumentation & Kernel Telemetry Agents

* **[Pixie (CNCF)](https://px.dev)** [![GitHub stars](https://img.shields.io/github/stars/pixie-io/pixie?style=social&color=white)](https://github.com/pixie-io/pixie/stargazers) - Open-source Kubernetes observability tool using eBPF to automatically collect protocol telemetry, full-body requests, service maps, and flamegraphs with zero manual instrumentation. ([Source Code](https://github.com/pixie-io/pixie))
* **[Cilium Tetragon](https://tetragon.io)** [![GitHub stars](https://img.shields.io/github/stars/cilium/tetragon?style=social&color=white)](https://github.com/cilium/tetragon/stargazers) - eBPF-based security observability and runtime enforcement agent providing real-time kernel-level process, file, and network telemetry. ([Source Code](https://github.com/cilium/tetragon))
* **[DeepFlow](https://deepflow.io)** [![GitHub stars](https://img.shields.io/github/stars/deepflowio/deepflow?style=social&color=white)](https://github.com/deepflowio/deepflow/stargazers) - Automated observability platform using eBPF to collect zero-code distributed traces, network metrics, and continuous profiling across cloud-native workloads. ([Source Code](https://github.com/deepflowio/deepflow))
* **[Grafana Beyla](https://grafana.com)** [![GitHub stars](https://img.shields.io/github/stars/grafana/beyla?style=social&color=white)](https://github.com/grafana/beyla/stargazers) - eBPF-based open-source application auto-instrumentation agent providing instant RED metrics and distributed traces for HTTP/gRPC services without code changes. ([Source Code](https://github.com/grafana/beyla))
* **[Kepler (CNCF)](https://sustainable-computing.io)** [![GitHub stars](https://img.shields.io/github/stars/sustainable-computing-io/kepler?style=social&color=white)](https://github.com/sustainable-computing-io/kepler/stargazers) - eBPF-powered Kubernetes exporter measuring real-time pod and container energy/power consumption and hardware performance counters. ([Source Code](https://github.com/sustainable-computing-io/kepler))
* **[Parca Agent](https://parca.dev)** [![GitHub stars](https://img.shields.io/github/stars/parca-dev/parca-agent?style=social&color=white)](https://github.com/parca-dev/parca-agent/stargazers) - Always-on, eBPF-based continuous profiling agent collecting system-wide CPU and memory stack traces across nodes with minimal overhead. ([Source Code](https://github.com/parca-dev/parca-agent))
* **[Coroot Node Agent](https://coroot.com)** [![GitHub stars](https://img.shields.io/github/stars/coroot/coroot-node-agent?style=social&color=white)](https://github.com/coroot/coroot-node-agent/stargazers) - Open-source eBPF-based telemetry agent capturing container metrics, network flows, TCP RTT, L7 requests, and continuous profiles automatically. ([Source Code](https://github.com/coroot/coroot-node-agent))

---

### 📜 Log Shippers, Forwarders & High-Throughput Log Collectors

* **[Promtail & Grafana Loki](https://grafana.com)** [![GitHub stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers) - Dedicated log collection agent discovering local log files and Kubernetes pod logs, attaching Prometheus labels, and shipping to Loki. ([Source Code](https://github.com/grafana/loki))
* **[Fluentd](https://fluentd.org)** [![GitHub stars](https://img.shields.io/github/stars/fluent/fluentd?style=social&color=white)](https://github.com/fluent/fluentd/stargazers) - CNCF graduated open-source data collector providing a unified logging layer with 500+ plugins for parsing and routing structured logs. ([Source Code](https://github.com/fluent/fluentd))
* **[Fluent Bit](https://fluentbit.io)** [![GitHub stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers) - CNCF graduated super-fast, lightweight log and metrics processor and forwarder written in C for cloud-native and edge environments. ([Source Code](https://github.com/fluent/fluent-bit))
* **[syslog-ng](https://syslog-ng.com)** [![GitHub stars](https://img.shields.io/github/stars/syslog-ng/syslog-ng?style=social&color=white)](https://github.com/syslog-ng/syslog-ng/stargazers) - Flexible, high-performance log management daemon capable of collecting, parsing, filtering, and forwarding logs across heterogeneous environments. ([Source Code](https://github.com/syslog-ng/syslog-ng))
* **[Rsyslog](https://rsyslog.com)** [![GitHub stars](https://img.shields.io/github/stars/rsyslog/rsyslog?style=social&color=white)](https://github.com/rsyslog/rsyslog/stargazers) - Rocket-fast, battle-tested open-source system log processing engine capable of forwarding over a million messages per second. ([Source Code](https://github.com/rsyslog/rsyslog))

---

### 📊 Host, System, Container & Kubernetes Metrics Collection Agents

* **[Netdata Agent](https://netdata.cloud)** [![GitHub stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers) - High-resolution, per-second open-source system and application telemetry agent featuring 800+ zero-configuration collectors and edge ML anomaly detection. ([Source Code](https://github.com/netdata/netdata))
* **[Glances](https://nicolargo.github.io/glances/)** [![GitHub stars](https://img.shields.io/github/stars/nicolargo/glances?style=social&color=white)](https://github.com/nicolargo/glances/stargazers) - Cross-platform system monitoring tool written in Python with built-in REST API, Web UI, and telemetry export to Prometheus, InfluxDB, and StatsD. ([Source Code](https://github.com/nicolargo/glances))
* **[cAdvisor (Google)](https://github.com/google/cadvisor)** [![GitHub stars](https://img.shields.io/github/stars/google/cadvisor?style=social&color=white)](https://github.com/google/cadvisor/stargazers) - Open-source container resource usage and performance analysis agent built into Kubernetes kubelets. ([Source Code](https://github.com/google/cadvisor))
* **[Prometheus Node Exporter](https://github.com/prometheus/node_exporter)** [![GitHub stars](https://img.shields.io/github/stars/prometheus/node_exporter?style=social&color=white)](https://github.com/prometheus/node_exporter/stargazers) - Official open-source Prometheus exporter for hardware and OS kernel metrics exposed by Linux and \*NIX systems. ([Source Code](https://github.com/prometheus/node_exporter))
* **[Zabbix Agent 2](https://zabbix.com)** [![GitHub stars](https://img.shields.io/github/stars/zabbix/zabbix?style=social&color=white)](https://github.com/zabbix/zabbix/stargazers) - Lightweight open-source monitoring agent written in Go supporting active/passive checks, persistent buffering, and plugin collectors. ([Source Code](https://github.com/zabbix/zabbix))
* **[kube-state-metrics](https://github.com/kubernetes/kube-state-metrics)** [![GitHub stars](https://img.shields.io/github/stars/kubernetes/kube-state-metrics?style=social&color=white)](https://github.com/kubernetes/kube-state-metrics/stargazers) - Simple open-source service listening to the Kubernetes API server to generate metrics about the state of cluster objects. ([Source Code](https://github.com/kubernetes/kube-state-metrics))

---

### 🧩 OpenTelemetry Language Auto-Instrumentation Agents & SDKs

* **[Traceloop OpenLLMetry](https://traceloop.com)** [![GitHub stars](https://img.shields.io/github/stars/traceloop/openllmetry?style=social&color=white)](https://github.com/traceloop/openllmetry/stargazers) - Open-source OpenTelemetry instrumentation extensions automatically capturing LLM prompts, completions, vector DB queries, and agent traces. ([Source Code](https://github.com/traceloop/openllmetry))
* **[OpenTelemetry Java Instrumentation](https://github.com/open-telemetry/opentelemetry-java-instrumentation)** [![GitHub stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-java-instrumentation?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-java-instrumentation/stargazers) - Zero-code Java bytecode agent (`-javaagent`) automatically capturing traces and metrics across Spring, Kafka, JDBC, Netty, and gRPC. ([Source Code](https://github.com/open-telemetry/opentelemetry-java-instrumentation))
* **[OpenTelemetry Python Auto-Instrumentation](https://github.com/open-telemetry/opentelemetry-python-contrib)** [![GitHub stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-python-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-python-contrib/stargazers) - CLI wrapper (`opentelemetry-instrument`) that dynamically monkey-patches FastAPI, Django, Flask, SQLAlchemy, and HTTP clients at runtime. ([Source Code](https://github.com/open-telemetry/opentelemetry-python-contrib))
* **[OpenTelemetry Go Instrumentation](https://github.com/open-telemetry/opentelemetry-go-instrumentation)** [![GitHub stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-go-instrumentation?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-go-instrumentation/stargazers) - eBPF-based zero-code auto-instrumentation agent for Go applications capturing HTTP and gRPC traces. ([Source Code](https://github.com/open-telemetry/opentelemetry-go-instrumentation))
* **[OpenTelemetry JS Auto-Instrumentation](https://github.com/open-telemetry/opentelemetry-js-contrib)** [![GitHub stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-js-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-js-contrib/stargazers) - Zero-code runtime instrumentation modules for Node.js and browser RUM applications. ([Source Code](https://github.com/open-telemetry/opentelemetry-js-contrib))
* **[OpenTelemetry .NET Auto-Instrumentation](https://github.com/open-telemetry/opentelemetry-dotnet-instrumentation)** [![GitHub stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-dotnet-instrumentation?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-dotnet-instrumentation/stargazers) - Zero-code CLR profiler-based auto-instrumentation for .NET applications. ([Source Code](https://github.com/open-telemetry/opentelemetry-dotnet-instrumentation))

---

### 🛡️ Security, Endpoint & Network Flow Telemetry Agents

* **[osquery (Linux Foundation)](https://osquery.io)** [![GitHub stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers) - Open-source operating system instrumentation agent exposing OS state and security telemetry as a high-performance relational database. ([Source Code](https://github.com/osquery/osquery))
* **[Falco (CNCF)](https://falco.org)** [![GitHub stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers) - Cloud-native runtime security agent using eBPF and Linux kernel probes to stream real-time syscall and Kubernetes audit telemetry. ([Source Code](https://github.com/falcosecurity/falco))
* **[Zeek](https://zeek.org)** [![GitHub stars](https://img.shields.io/github/stars/zeek/zeek?style=social&color=white)](https://github.com/zeek/zeek/stargazers) - Powerful open-source network analysis framework generating rich, structured network flow and protocol telemetry logs. ([Source Code](https://github.com/zeek/zeek))
* **[Cilium Hubble](https://cilium.io)** [![GitHub stars](https://img.shields.io/github/stars/cilium/hubble?style=social&color=white)](https://github.com/cilium/hubble/stargazers) - eBPF-based networking and security observability agent exporting L3/L4/L7 flow logs, DNS queries, and HTTP metrics across Kubernetes clusters. ([Source Code](https://github.com/cilium/hubble))
* **[KubeArmor](https://kubearmor.io)** [![GitHub stars](https://img.shields.io/github/stars/kubearmor/KubeArmor?style=social&color=white)](https://github.com/kubearmor/KubeArmor/stargazers) - Cloud-native runtime security enforcement and telemetry system using eBPF and Linux Security Modules (LSMs). ([Source Code](https://github.com/kubearmor/KubeArmor))

---

## ☁️ SaaS / Hosted Platforms

### 📈 Sector Overview & Market Dynamics

The global observability platform and telemetry collection market is estimated at **$10.4B–$11.9B** in 2025–2026 (with core observability software at ~$3.3B–$3.6B), growing at an **11%–16% CAGR** driven by cloud-native adoption, OpenTelemetry, and AI/LLM workload monitoring. The sector is **moderately fragmented** overall due to high tool sprawl and open-source standards lowering barriers to entry, though enterprise spend is increasingly **concentrated** among a few dominant platform consolidators (Datadog, Cisco/Splunk, Dynatrace, New Relic).

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| [Datadog Agent](https://datadoghq.com) | Unified, lightweight host and container agent collecting system metrics, APM traces, logs, network flows, continuous profiles, and cloud security telemetry across 800+ integrations. | **$15/host/month** (Infrastructure Pro, billed annually; $18/host/month on-demand). | **Free forever:** Up to **5 hosts** with **1-day (24h)** metric retention (Infrastructure Basic). | **~$55B–$65B** market cap ($3.43B FY25 revenue) |
| [Splunk Universal Forwarder & OpenTelemetry Collector](https://splunk.com) | Enterprise telemetry collection agents designed for reliable, high-throughput forwarding of machine data, logs, metrics, and traces to Splunk Cloud and Observability Cloud. | **$15/host/month** (Observability Cloud Infrastructure Monitoring, billed annually). | **Free forever:** Up to **15 hosts** on Observability Cloud Free Edition (14-day trial with 5 GB/day ingest for Splunk Cloud Platform). | **$28B** (Cisco acquisition valuation; $4.22B FY24 revenue) |
| [Dynatrace OneAgent](https://dynatrace.com) | Single, automated full-stack telemetry agent that discovers and instruments all processes, microservices, containers, logs, RUM, and Smartscape dependencies with zero code changes. | **$0.01/host-hour** (~$7/host/month) for Foundation & Discovery; **$0.04/host-hour** (~$29/host/month) for Infrastructure Monitoring. | **15-day free trial** with full platform access (no permanent free tier). | **~$12.4B–$13.6B** market cap ($2.02B FY26 revenue) |
| [New Relic Infrastructure & APM Agents](https://newrelic.com) | Automated telemetry collection agents providing code-level diagnostics, host/container metrics, eBPF profiling, and browser/mobile RUM into New Relic One. | **$0.40/GB** ingested beyond the free allowance (Standard data); Core users at **$49/user/month**. | **Free forever:** **100 GB/month** data ingest, 1 full platform user, and unlimited basic users. | **$6.5B** (Francisco Partners/TPG acquisition valuation; ~$925M revenue) |
| [Sysdig Agent](https://sysdig.com) | Kernel-level eBPF and syscall telemetry agent powering Sysdig Secure and Monitor for real-time container threat detection, compliance, and performance visibility. | **~$20/host/month** estimated starting baseline (quote-based per host/node). | **30-day free trial** for Sysdig Secure and Monitor (no permanent free tier). | **$2.5B** valuation (~$280M est. revenue) |

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Automated-Telemetry-Collection-Agent&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Automated-Telemetry-Collection-Agent&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out **Awesome Automated Telemetry Collection Agent**! 🙏 If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute your favorite telemetry agents
- 📢 **Share** it with your DevOps, SRE, and observability teams
- ☕ **Buy me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007) to support ongoing curation and maintenance!

---

## 🤝 Contributing

Contributions are welcome! Please read the contribution guidelines before submitting a pull request.

## 📄 License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
