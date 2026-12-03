# Awesome-Automated-Telemetry-Collection-Agent

# Awesome Automated Telemetry Collection Agent [![Awesome](https://awesome.re)](https://awesome.re)



Top Automated Telemetry Collection Agent (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source automated telemetry collection agents, OpenTelemetry collectors & unified telemetry pipelines (Grafana Alloy / Vector / Fluent Bit / Telegraf), zero-code eBPF auto-instrumentation agents (Beyla / Pixie / Tetragon / Coroot), host/system & Kubernetes metrics exporters (Netdata / Node Exporter / kube-state-metrics), OpenTelemetry language auto-instrumentation SDKs, and commercial SaaS telemetry agents.



## Contents



- [Open-Source Software](#open-source-software)

  - [Unified Telemetry Collectors, Routers & Observability Pipelines](#unified-telemetry-collectors-routers--observability-pipelines)

  - [eBPF Zero-Code Auto-Instrumentation & Kernel Telemetry Agents (OneAgent Alternatives)](#ebpf-zero-code-auto-instrumentation--kernel-telemetry-agents-oneagent-alternatives)

  - [Log Shippers, Forwarders & High-Throughput Log Collectors](#log-shippers-forwarders--high-throughput-log-collectors)

  - [Host, System, Container & Kubernetes Metrics Collection Agents](#host-system-container--kubernetes-metrics-collection-agents)

  - [OpenTelemetry Language Auto-Instrumentation Agents & SDKs](#opentelemetry-language-auto-instrumentation-agents--sdks)

  - [Security, Endpoint & Network Flow Telemetry Agents (Sysdig / Falco / Zeek)](#security-endpoint--network-flow-telemetry-agents-sysdig--falco--zeek)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Unified Telemetry Collectors, Routers & Observability Pipelines



* [OpenTelemetry Collector](https://opentelemetry.io) - CNCF vendor-neutral open-source telemetry pipeline for receiving, processing, transforming, and exporting traces, metrics, and logs across 100+ backends. ([Source Code](https://github.com))

* [Grafana Alloy](https://grafana.com) - Open-source OpenTelemetry Collector distribution with built-in Prometheus pipelines, Pyroscope continuous profiling, Loki log shipping, and Beyla eBPF auto-instrumentation. ([Source Code](https://github.com))

* [Vector (Datadog)](https://vector.dev) - High-performance, memory-safe open-source observability data pipeline written in Rust for collecting, transforming, and routing logs and metrics at massive scale. ([Source Code](https://github.com))

* [Telegraf (InfluxData)](https://influxdata.com) - Server-based open-source plugin-driven agent written in Go featuring 300+ input, processor, and output plugins for metrics, events, and logs. ([Source Code](https://github.com))

* [Elastic Beats & Elastic Agent](https://elastic.co) - Family of lightweight, single-purpose open-source data shippers (Filebeat, Metricbeat, Packetbeat, Auditbeat, Heartbeat) for forwarding operational telemetry. ([Source Code](https://github.com))

* [Odigos](https://odigos.io) - Open-source enterprise-grade OpenTelemetry control plane that automates zero-code instrumentation and telemetry collection across Kubernetes applications. ([Source Code](https://github.com))



### eBPF Zero-Code Auto-Instrumentation & Kernel Telemetry Agents (OneAgent Alternatives)



* [Grafana Beyla](https://grafana.com) - eBPF-based open-source application auto-instrumentation agent providing instant RED metrics and distributed traces for HTTP/gRPC services without code changes. ([Source Code](https://github.com))

* [Pixie (CNCF)](https://px.dev) - Open-source Kubernetes observability tool using eBPF to automatically collect protocol telemetry, full-body requests, service maps, and flamegraphs with zero manual instrumentation. ([Source Code](https://github.com))

* [Coroot Node Agent](https://coroot.com) - Open-source eBPF-based telemetry agent capturing container metrics, network flows, TCP RTT, L7 requests, and continuous profiles automatically. ([Source Code](https://github.com))

* [OpenTelemetry eBPF Instrumentation / Kepler](https://sustainable-computing.io) - eBPF-powered Kubernetes exporter measuring real-time pod and container energy/power consumption and hardware performance counters. ([Source Code](https://github.com))

* [Parca Agent](https://parca.dev) - Always-on, eBPF-based continuous profiling agent collecting system-wide CPU and memory stack traces across nodes with minimal overhead. ([Source Code](https://github.com))



### Log Shippers, Forwarders & High-Throughput Log Collectors



* [Fluent Bit](https://fluentbit.io) - CNCF graduated super-fast, lightweight log and metrics processor and forwarder written in C for cloud-native and edge environments. ([Source Code](https://github.com))

* [Fluentd](https://fluentd.org) - CNCF graduated open-source data collector providing a unified logging layer with 500+ plugins for parsing and routing structured logs. ([Source Code](https://github.com))

* [Promtail & Grafana Loki](https://grafana.com) - Dedicated log collection agent discovering local log files and Kubernetes pod logs, attaching Prometheus labels, and shipping to Loki. ([Source Code](https://github.com))

* [Rsyslog & Syslog-ng](https://rsyslog.com) - Rocket-fast, battle-tested open-source system log processing engines capable of forwarding over a million messages per second. ([Source Code](https://github.com))



### Host, System, Container & Kubernetes Metrics Collection Agents



* [Netdata Agent](https://netdata.cloud) - High-resolution, per-second open-source system and application telemetry agent featuring 800+ zero-configuration collectors and edge ML anomaly detection. ([Source Code](https://github.com))

* [Prometheus Node Exporter](https://github.com) - Official open-source Prometheus exporter for hardware and OS kernel metrics exposed by Linux and *NIX systems.

* [cAdvisor (Google)](https://github.com) - Open-source container resource usage and performance analysis agent built into Kubernetes kubelets.

* [kube-state-metrics](https://github.com) - Simple open-source service listening to the Kubernetes API server to generate metrics about the state of cluster objects.

* [Zabbix Agent 2](https://zabbix.com) - Lightweight open-source monitoring agent written in Go supporting active/passive checks, persistent buffering, and plugin collectors. ([Source Code](https://github.com))



### OpenTelemetry Language Auto-Instrumentation Agents & SDKs



* [OpenTelemetry Java Instrumentation](https://github.com) - Zero-code Java bytecode agent (`-javaagent`) automatically capturing traces and metrics across Spring, Kafka, JDBC, Netty, and gRPC.

* [OpenTelemetry Python Auto-Instrumentation](https://github.com) - CLI wrapper (`opentelemetry-instrument`) that dynamically monkey-patches FastAPI, Django, Flask, SQLAlchemy, and HTTP clients at runtime.

* [OpenTelemetry JS & .NET Auto-Instrumentation](https://github.com) - Zero-code runtime instrumentation modules for Node.js, browser RUM, and .NET CLR applications.

* [Traceloop OpenLLMetry](https://traceloop.com) - Open-source OpenTelemetry instrumentation extensions automatically capturing LLM prompts, completions, vector DB queries, and agent traces. ([Source Code](https://github.com))



### Security, Endpoint & Network Flow Telemetry Agents (Sysdig / Falco / Zeek)



* [Falco (CNCF)](https://falco.org) - Cloud-native runtime security agent using eBPF and Linux kernel probes to stream real-time syscall and Kubernetes audit telemetry. ([Source Code](https://github.com))

* [Cilium Hubble](https://cilium.io) - eBPF-based networking and security observability agent exporting L3/L4/L7 flow logs, DNS queries, and HTTP metrics across Kubernetes clusters. ([Source Code](https://github.com))

* [osquery (Linux Foundation)](https://osquery.io) - Open-source operating system instrumentation agent exposing OS state and security telemetry as a high-performance relational database. ([Source Code](https://github.com))



---



## SaaS / Hosted Platforms

### Sector Overview & Market Dynamics

The global observability platform and telemetry collection market is estimated at **$10.4B–$11.9B** in 2025–2026 (with core observability software at ~$3.3B–$3.6B), growing at an **11%–16% CAGR** driven by cloud-native adoption, OpenTelemetry, and AI/LLM workload monitoring. The sector is **moderately fragmented** overall due to high tool sprawl and open-source standards lowering barriers to entry, though enterprise spend is increasingly **concentrated** among a few dominant platform consolidators (Datadog, Cisco/Splunk, Dynatrace, New Relic).

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| [Datadog Agent](https://datadoghq.com) | Unified, lightweight host and container agent collecting system metrics, APM traces, logs, network flows, continuous profiles, and cloud security telemetry across 800+ integrations. | **$15/host/month** (Infrastructure Pro, billed annually; $18/host/month on-demand). | **Free forever:** Up to **5 hosts** with **1-day (24h)** metric retention (Infrastructure Basic). | **~$55B–$65B** market cap ($3.43B FY25 revenue) |
| [Splunk Universal Forwarder & OpenTelemetry Collector](https://splunk.com) | Enterprise telemetry collection agents designed for reliable, high-throughput forwarding of machine data, logs, metrics, and traces to Splunk Cloud and Observability Cloud. | **$15/host/month** (Observability Cloud Infrastructure Monitoring, billed annually). | **Free forever:** Up to **15 hosts** on Observability Cloud Free Edition (14-day trial with 5 GB/day ingest for Splunk Cloud Platform). | **$28B** (Cisco acquisition valuation; $4.22B FY24 revenue) |
| [Dynatrace OneAgent](https://dynatrace.com) | Single, automated full-stack telemetry agent that discovers and instruments all processes, microservices, containers, logs, RUM, and Smartscape dependencies with zero code changes. | **$0.01/host-hour** (~$7/host/month) for Foundation & Discovery; **$0.04/host-hour** (~$29/host/month) for Infrastructure Monitoring. | **15-day free trial** with full platform access (no permanent free tier). | **~$12.4B–$13.6B** market cap ($2.02B FY26 revenue) |
| [New Relic Infrastructure & APM Agents](https://newrelic.com) | Automated telemetry collection agents providing code-level diagnostics, host/container metrics, eBPF profiling, and browser/mobile RUM into New Relic One. | **$0.40/GB** ingested beyond the free allowance (Standard data); Core users at **$49/user/month**. | **Free forever:** **100 GB/month** data ingest, 1 full platform user, and unlimited basic users. | **$6.5B** (Francisco Partners/TPG acquisition valuation; ~$925M revenue) |
| [Sysdig Agent](https://sysdig.com) | Kernel-level eBPF and syscall telemetry agent powering Sysdig Secure and Monitor for real-time container threat detection, compliance, and performance visibility. | **~$20/host/month** estimated starting baseline (quote-based per host/node). | **30-day free trial** for Sysdig Secure and Monitor (no permanent free tier). | **$2.5B** valuation (~$280M est. revenue) |
