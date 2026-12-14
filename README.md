# Awesome-Real-Time-Topology-Mapping

## Top Real-Time Topology Mapping Ecosystem

![Awesome Real-Time Topology Mapping Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome">
    <img src="https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/>
  </a>
  <a href="https://discord.gg/jc4xtF58Ve">
    <img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" />
  </a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Real-Time-Topology-Mapping?style=flat-square&logo=github&color=gold" alt="Stars" />
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Real-Time-Topology-Mapping?style=flat-square&logo=github&color=blue" alt="Forks" />
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Real-Time-Topology-Mapping?style=flat-square&logo=git&color=green" alt="Last Commit" />
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Real-Time-Topology-Mapping?style=flat-square&logo=opensourceinitiative&color=orange" alt="License" />
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Updated-March%202026-blue?style=flat-square&logo=calendar" alt="Updated" />
  <a href="https://github.com/ishandutta2007">
    <img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github" />
  </a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **Real-Time Topology Mapping & Observability** market is estimated at **$12.5B–$15B (2024)** spanning APM, distributed tracing, service mesh visualization, and CMDB/ITSM platforms, with a projected CAGR of ~12–15% through 2029 driven by cloud-native adoption, microservices complexity, and SRE/Platform Engineering maturity. The sector is **moderately concentrated** at the enterprise tier (Dynatrace, Datadog, New Relic, ServiceNow capture ~60% of enterprise spend) but **highly fragmented** in the mid-market and open-source layers where specialized tools (Kiali, TraceMap, ServiceRadar, OpsCat, Kubedian) thrive by targeting specific discovery mechanisms (traces, metrics, network, manifests, code).

---

## 📋 Table of Contents

- [🏢 SaaS/Hosted Platforms](#saashosted-platforms)
- [🔧 Open-Source GitHub Projects](#open-source-github-projects)
- [🤝 How to Contribute](#how-to-contribute)
- [⚠️ Disclaimer](#disclaimer)
- [⭐ Star History](#star-history)
- [💖 Support](#support)

---

## 🏢 SaaS/Hosted Platforms

*Sorted by company valuation/revenue (descending). Pricing reflects starting tier for topology mapping capabilities. Free tier/trial limits are specific to the topology/service-map feature.*

| Product | Company Valuation/Revenue | Pricing (Starting Tier) | Free Tier / Trial Limits | Description |
|---------|---------------------------|-------------------------|---------------------------|-------------|
| **[ServiceNow Service Mapping](https://www.servicenow.com/products/it-operations-management/service-mapping.html)** | 💰 **$180B+ Market Cap** (NOW) • ~$10.9B Revenue (FY2024) | **$100/user/mo** (ITSM Pro) + **$50/user/mo** Service Mapping add-on | **30-day trial** • Full Service Mapping + CMDB for up to **500 CIs** • No forever-free tier | Enterprise CMDB and service mapping platform that discovers and maintains service dependencies across infrastructure, applications, and business services; deeply integrated with ITSM workflows. |
| **[Dynatrace Smartscape](https://www.dynatrace.com/platform/modules/smartscape/)** | 💰 **$15B+ Market Cap** (DT) • ~$1.6B Revenue (FY2024) | **$0.08/host/hr** (~$58/host/mo) Full-Stack Monitoring incl. Smartscape | **15-day trial** • Full Smartscape + OneAgent on **up to 100 hosts** • **Free tier: 100GB logs/mo + 1 host** (infrastructure only, no Smartscape) | Automatic full-stack topology discovery via OneAgent; maps service-to-service calls, database dependencies, and infrastructure relationships in real time without manual configuration. The benchmark for automatic, agent-based topology mapping. |
| **[Datadog Service Map](https://www.datadoghq.com/product/service-map/)** | 💰 **$45B+ Market Cap** (DDOG) • ~$2.4B Revenue (FY2024) | **$31/host/mo** (APM) + **$15/host/mo** (Service Map included) | **14-day trial** • Full APM + Service Map on **unlimited hosts** • **Free tier: 5 hosts** (infrastructure only, no APM/Service Map) | Visualizes service dependencies derived from distributed traces, APM data, and infrastructure metrics; shows request rates, error rates, and latency across service edges. |
| **[New Relic Maps](https://newrelic.com/products/browser-monitoring/service-map)** | 💰 **$6.5B+ Market Cap** (NEWR) • ~$1.1B Revenue (FY2024) | **$0.25/GB ingest** (usage-based) • ~$49/user/mo (Pro) for full platform | **Forever Free tier: 100GB ingest/mo + 1 Full Platform User** • Service Map included within ingest limits • No time limit | Service dependency visualization built from APM and distributed tracing data; highlights upstream/downstream relationships and performance bottlenecks. |
| **[AppDynamics](https://www.appdynamics.com/product/application-performance-monitoring/)** | 💰 **Part of Cisco** ($200B+ Market Cap) • ~$1.2B Revenue (standalone est.) | **$3300/yr per Java/.NET agent** (~$275/mo) • Tiered by agent type | **15-day trial** • Full AppDynamics + Business iQ on **up to 20 agents** • **No forever-free tier** | Business observability platform with automatic service discovery and dependency mapping; correlates application topology with business transaction performance. |
| **[Instana](https://www.instana.com/)** | 💰 **Acquired by IBM** ($160B+ Market Cap) • ~$500M Revenue (est.) | **$75/host/mo** (Dynamic APM) • All-inclusive | **14-day trial** • Full Instana on **unlimited hosts** • **No forever-free tier** | Real-time observability with automatic discovery of services and infrastructure; dynamic graph updates as deployments change, with no configuration required. |
| **[Backstage](https://backstage.io/)** | 💰 **CNCF Graduated** • Open-source (Spotify-backed) | **Free (Open Source, Apache-2.0)** • Hosted: **$300/user/yr** (Roadie, etc.) | **Forever Free** (self-hosted) • Unlimited components, systems, APIs • Hosted trials: **30 days** | CNCF developer portal framework with a Software Catalog modeling `Component`, `System`, `Resource`, `API` entities; dependency relations declared via `dependsOn` in `catalog-info.yaml`. Not a runtime discovery tool—requires manual/automated registration. |
| **[Device42](https://www.device42.com/)** | 💰 **Acquired by JMI Equity** • ~$100M Revenue (est.) | **$1,995/yr** (250 devices) • **$7,995/yr** (unlimited) | **30-day trial** • Full features • **No forever-free tier** | Data center and IT infrastructure management with automated dependency mapping across servers, network devices, applications, and services; emphasizes agentless discovery. |
| **[Faddom](https://faddom.com/)** | 💰 **Private** • ~$20M Revenue (est.) | **$3,600/yr** (up to 50 servers) • **$12,000/yr** (unlimited) | **14-day trial** • Full discovery • **No forever-free tier** | Application dependency mapping using network traffic analysis (agentless) to discover service relationships; positioned for organizations that cannot deploy agents. |

---

## 🔧 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Each badge links to the repo's stargazers page.*

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[Prometheus](https://github.com/prometheus/prometheus)** | [![Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social)](https://github.com/prometheus/prometheus/stargazers) **68.4k** | The de-facto standard for metrics collection and querying; powers Kiali, Thanos, Cortex, and most Kubernetes observability stacks. While not a topology mapper itself, its service discovery and metric federation enable topology inference. |
| **[Jaeger](https://github.com/jaegertracing/jaeger)** | [![Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social)](https://github.com/jaegertracing/jaeger/stargazers) **23.5k** | CNCF Graduated distributed tracing platform; provides service dependency graphs from trace data. Integrates with Kiali, Grafana, and service meshes for topology visualization. |
| **[Cilium](https://github.com/cilium/cilium)** | [![Stars](https://img.shields.io/github/stars/cilium/cilium?style=social)](https://github.com/cilium/cilium/stargazers) **26.0k** | eBPF-based networking, security, and observability for Kubernetes; provides Hubble for service-map visualization (L3/L4/L7 topology) with flow logs and metrics. |
| **[Loki](https://github.com/grafana/loki)** | [![Stars](https://img.shields.io/github/stars/grafana/loki?style=social)](https://github.com/grafana/loki/stargazers) **29.7k** | Horizontal log aggregation system inspired by Prometheus; pairs with Grafana for log-based topology correlation and service discovery via labels. |
| **[k6](https://github.com/grafana/k6)** | [![Stars](https://img.shields.io/github/stars/grafana/k6?style=social)](https://github.com/grafana/k6/stargazers) **32.5k** | Developer-centric load testing; can generate synthetic traffic to validate topology mappings and service dependencies under load. |
| **[Nuclei](https://github.com/projectdiscovery/nuclei)** | [![Stars](https://img.shields.io/github/stars/projectdiscovery/nuclei?style=social)](https://github.com/projectdiscovery/nuclei/stargazers) **33.8k** | Fast, template-based vulnerability scanner; its network discovery capabilities can map exposed services and infrastructure topology for security assessments. |
| **[Meshery](https://github.com/layer5io/meshery)** | [![Stars](https://img.shields.io/github/stars/layer5io/meshery?style=social)](https://github.com/layer5io/meshery/stargazers) **12.5k** | Cloud-native manager for service meshes (Istio, Linkerd, Consul, etc.); provides **MeshMap** for live topology visualization, configuration drift detection, and multi-cluster mesh lifecycle management. |
| **[Flux2](https://github.com/fluxcd/flux2)** | [![Stars](https://img.shields.io/github/stars/fluxcd/flux2?style=social)](https://github.com/fluxcd/flux2/stargazers) **8.8k** | GitOps continuous delivery for Kubernetes; **flux-topology** CLI builds dependency graphs from FluxCD GitOps repos via static analysis for AI-agent reasoning. |
| **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** | [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social)](https://github.com/open-telemetry/opentelemetry-collector/stargazers) **7.9k** | Vendor-neutral telemetry collection pipeline; the foundation for TraceMap and other trace-derived topology tools. Processes traces, metrics, logs from 100+ receivers/exporters. |
| **[Kyverno](https://github.com/kyverno/kyverno)** | [![Stars](https://img.shields.io/github/stars/kyverno/kyverno?style=social)](https://github.com/kyverno/kyverno/stargazers) **8.4k** | Kubernetes-native policy engine; its policy reports and resource inventory can be leveraged for compliance-aware topology mapping. |
| **[Kiali](https://github.com/kiali/kiali)** | [![Stars](https://img.shields.io/github/stars/kiali/kiali?style=social)](https://github.com/kiali/kiali/stargazers) **3.7k** | Console for Istio service mesh (Apache-2.0, Go). Visualizes mesh topology from Prometheus metrics and Kubernetes API queries, showing circuit breakers, request rates, and traffic flow. Integrates with Jaeger and Grafana. **Requires Istio**—not a general-purpose topology mapper for non-mesh environments. |
| **[Tempo](https://github.com/grafana/tempo)** | [![Stars](https://img.shields.io/github/stars/grafana/tempo?style=social)](https://github.com/grafana/tempo/stargazers) **5.6k** | High-volume, minimal-dependency distributed tracing backend; integrates with Grafana for trace-derived service maps and topology exploration. |
| **[ServiceRadar](https://github.com/carverauto/serviceradar)** | [![Stars](https://img.shields.io/github/stars/carverauto/serviceradar?style=social)](https://github.com/carverauto/serviceradar/stargazers) **940** | Distributed network monitoring with a **GPU-native topology map** (ServiceRadar Atlas) rendering millions of interactive nodes/edges at 60fps via deck.gl + Apache Arrow. Discovery engine uses SNMP/LLDP/CDP. Uses Dgraph + CloudNativePG/TimescaleDB. Apache-2.0. |
| **[KWOK](https://github.com/kubernetes-sigs/kwok)** | [![Stars](https://img.shields.io/github/stars/kubernetes-sigs/kwok?style=social)](https://github.com/kubernetes-sigs/kwok/stargazers) **3.2k** | Kubernetes WithOut Kubelet - simulates thousands of nodes/clusters in seconds; useful for testing topology tools at scale without real infrastructure. |
| **[TraceMap](https://github.com/copperbox/tracemap)** | [![Stars](https://img.shields.io/github/stars/copperbox/tracemap?style=social)](https://github.com/copperbox/tracemap/stargazers) **0** | Observability service for incident response acting as OTLP collector; learns service topology directly from traces/metrics. Renders live interactive dependency map with health heat encoding (green/amber/red). Detects communities via label propagation. Infers databases, queues, external APIs from semantic conventions. |
| **[Calico](https://github.com/projectcalico/calico)** | [![Stars](https://img.shields.io/github/stars/projectcalico/calico?style=social)](https://github.com/projectcalico/calico/stargazers) **7.5k** | Kubernetes networking and network policy; provides **Calico Enterprise** with service graph visualization and network-level topology mapping. |
| **[Cluster API](https://github.com/kubernetes-sigs/cluster-api)** | [![Stars](https://img.shields.io/github/stars/kubernetes-sigs/cluster-api?style=social)](https://github.com/kubernetes-sigs/cluster-api/stargazers) **4.5k** | Kubernetes lifecycle management; its provider inventory and cluster topology can be exported for multi-cluster topology views. |
| **[Gateway API](https://github.com/kubernetes-sigs/gateway-api)** | [![Stars](https://img.shields.io/github/stars/kubernetes-sigs/gateway-api?style=social)](https://github.com/kubernetes-sigs/gateway-api/stargazers) **3.1k** | Standardized Kubernetes service networking; its resource graph (Gateways, HTTPRoutes, ReferenceGrants) forms a deploy-time topology layer. |
| **[OpsCat](https://github.com/sumant1122/opscat)** | [![Stars](https://img.shields.io/github/stars/sumant1122/opscat?style=social)](https://github.com/sumant1122/opscat/stargazers) **2** | Zero-config, single-binary software catalog and **interactive 2D dependency graph** (Go, Apache-2.0, <30MB RAM). Auto-discovers services from codebases (Go, Node, Python, Rust, Java), containers, K8s/Helm/Terraform, API specs. Semantic natural-language search, compliance scorecards, native MCP server for AI agents. SQLite persistence. |
| **[Atlas CMDB](https://github.com/mojoaar/atlascmdb)** | [![Stars](https://img.shields.io/github/stars/mojoaar/atlascmdb?style=social)](https://github.com/mojoaar/atlascmdb/stargazers) **1** | Open-source CMDB (Next.js) with services, applications, CIs, assets, teams. Features **interactive relationship graph** with BFS depth control (1–6 hops) and Dagre auto-layout, plus rack management and CSV import/export. SQLite for dev, PostgreSQL for prod. |
| **[TerraNova (ESnet)](https://github.com/ESnet/TerraNova)** | [![Stars](https://img.shields.io/github/stars/ESnet/TerraNova?style=social)](https://github.com/ESnet/TerraNova/stargazers) **7** | Open-source network mapping software (April 2026); transforms network parameters into customizable geographical/logical topology maps. Grafana plug-in for real-time/historical traffic visualization. Outputs: SVG, Grafana, embed code. |
| **[OpenTelemetry Operator](https://github.com/open-telemetry/opentelemetry-operator)** | [![Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-operator?style=social)](https://github.com/open-telemetry/opentelemetry-operator/stargazers) **1.8k** | Kubernetes operator for managing OpenTelemetry Collector and auto-instrumentation; simplifies trace/metric collection for topology tools like TraceMap. |

### Additional Strong Open-Source Options

- **flux-topology** — CLI + agent skill (MIT) that builds a dependency/topology graph of a Kubernetes/FluxCD GitOps repository by static analysis, so AI agents can reason about service relationships without cluster access. Commands: `map`, `trace`, `app-card` with JSON output.
- **freeitsm network mapper** — Lightweight PHP-based network diagram tool within a broader ITSM/CMDB project; stores diagram nodes and connectors with optional CMDB relationship binding.
- **Kubedian** — Kubernetes-native tool (Apache-2.0) reconstructing service dependency graphs from manifests (Kustomize, Helm, Deployment env vars, ConfigMaps, Istio/Ingress routing). Exposes graph as SQLite with CLI queries (`callers`, `callees`, `trace`, `impact`, `datastore-clients`) and MCP server for AI agents. Derives topology from deployment reality without running the cluster.

---

**Frameworks for building custom systems**: For **Istio service mesh topology**, **Kiali** is the standard open-source console. For **trace-derived topology without a mesh**, **TraceMap** learns the graph from existing OpenTelemetry instrumentation and renders a live health-encoded map. For **network/infrastructure discovery with SNMP/LLDP**, **ServiceRadar** provides a GPU-scalable Atlas map. For **Kubernetes manifest-based reasoning** without cluster access, **Kubedian** reconstructs topology statically. For **codebase-driven discovery with AI agent integration**, **OpsCat** auto-scans and exposes an MCP interface. For **CMDB-style relationship graphing**, **Atlas CMDB** offers an interactive BFS-controlled graph. For **eBPF-based L7 topology**, **Cilium Hubble** provides kernel-level service maps. For **multi-service-mesh management**, **Meshery MeshMap** unifies topology across meshes. None of these match Dynatrace Smartscape's full-stack automatic mapping or ServiceNow's enterprise CMDB depth.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, pricing, free tier/trial limits, company size, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ Star the repo if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Discovery method varies significantly**: Kiali reads Istio/Prometheus telemetry; TraceMap learns from OpenTelemetry traces; ServiceRadar uses SNMP/LLDP/CDP discovery; Kubedian parses manifests; OpsCat scans codebases; Cilium Hubble uses eBPF. These produce different views of "topology"—runtime calls, network adjacencies, deployment references, code imports, or kernel-level flows—and are not interchangeable.
- **Kiali requires Istio**: It is not a general-purpose topology mapper for non-mesh environments.
- **Curated catalogs drift**: Atlas CMDB and Backstage depend on manual or scheduled updates; without governance, the graph becomes stale inventory rather than live topology.
- **Real-time claims vary**: TraceMap updates as traces arrive; ServiceRadar renders live discovery data; Kubedian rebuilds only when source files change. Evaluate freshness requirements against your incident response needs.
- **Licensing varies**: Kiali is Apache-2.0, ServiceRadar is Apache-2.0, OpsCat is Apache-2.0, Kubedian is Apache-2.0, flux-topology is MIT. Atlas CMDB license should be verified on its repository.
- **Pricing & valuations** are estimates based on public data (2024–2025) and may change. Always verify with vendors before procurement decisions.

---

---

**Made for SREs, platform engineers, and architects evaluating real-time topology discovery and visualization infrastructure.**

Let's make topology mapping more open, observable, and operationally honest. 🚀

---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Real-Time-Topology-Mapping&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Real-Time-Topology-Mapping&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Real-Time-Topology-Mapping&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Real-Time-Topology-Mapping&type=date&legend=top-left)

---

## 💖 Support

If this curated list helps you discover the right topology mapping tool for your stack, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new entries or corrections
- 📢 **Sharing** with your team and community
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) — every sponsorship fuels more research and updates!

Thank you for being part of this journey to make topology mapping more open, observable, and operationally honest. 🙏

---

*Last updated: March 2026 • Curated by [ishandutta2007](https://github.com/ishandutta2007)*
