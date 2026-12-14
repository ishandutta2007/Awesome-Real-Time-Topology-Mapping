# Awesome-Real-Time-Topology-Mapping

# Top Real-Time Topology Mapping Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Live Dependency Graphs, Service Mesh Visualization & CMDB Relationship Mapping*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Real-Time Topology Mapping**. These tools discover and visualize how services, infrastructure, and network components relate to one another—updating continuously as deployments change, so engineers can see blast radius, trace root causes, and understand what talks to what without hand-drawn diagrams that drift out of date.

**Examples** include Dynatrace Smartscape, Datadog Service Map, New Relic Maps, AppDynamics, Instana, ServiceNow Service Mapping, Backstage, Device42, Faddom, Kiali, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuinely strong open-source presence**, though the tools operate at different layers. **Kiali** is the mature service-mesh topology console for Istio, backed by Prometheus metrics and Kubernetes API queries . **TraceMap** learns topology directly from OpenTelemetry traces, rendering a live dependency map with health heat encoding . **ServiceRadar** offers a GPU-native topology map with a discovery engine using SNMP/LLDP/CDP . **Kubedian** reconstructs service graphs from Kubernetes manifests for AI-agent reasoning . **OpsCat** auto-discovers services from codebases and exposes an interactive 2D dependency graph . The gap versus SaaS is breadth of automatic discovery and enterprise CMDB depth—no open-source project matches Dynatrace Smartscape's full-stack automatic mapping or ServiceNow's CMDB integration.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace Smartscape](https://www.dynatrace.com/)**  
  Automatic full-stack topology discovery via OneAgent; maps service-to-service calls, database dependencies, and infrastructure relationships in real time without manual configuration. The benchmark for automatic, agent-based topology mapping.

- **[Datadog Service Map](https://www.datadoghq.com/)**  
  Visualizes service dependencies derived from distributed traces, APM data, and infrastructure metrics; shows request rates, error rates, and latency across service edges.

- **[New Relic Maps](https://newrelic.com/)**  
  Service dependency visualization built from APM and distributed tracing data; highlights upstream/downstream relationships and performance bottlenecks.

- **[AppDynamics](https://www.appdynamics.com/)**  
  Business observability platform with automatic service discovery and dependency mapping; correlates application topology with business transaction performance.

- **[Instana](https://www.instana.com/)**  
  Real-time observability with automatic discovery of services and infrastructure; dynamic graph updates as deployments change, with no configuration required.

- **[ServiceNow Service Mapping](https://www.servicenow.com/)**  
  Enterprise CMDB and service mapping platform that discovers and maintains service dependencies across infrastructure, applications, and business services; deeply integrated with ITSM workflows.

- **[Backstage](https://backstage.io/)**  
  CNCF developer portal framework (Apache-2.0) with a Software Catalog modeling `Component`, `System`, `Resource`, and `API` entities; dependency relations are declared explicitly via `dependsOn` in `catalog-info.yaml`. Not a runtime discovery tool—requires manual or automated registration.

- **[Device42](https://www.device42.com/)**  
  Data center and IT infrastructure management with automated dependency mapping across servers, network devices, applications, and services; emphasizes agentless discovery.

- **[Faddom](https://faddom.com/)**  
  Application dependency mapping using network traffic analysis (agentless) to discover service relationships; positioned for organizations that cannot deploy agents.

## Open-Source GitHub Projects

- **[Kiali](https://github.com/kiali/kiali)**  
  Console for Istio service mesh (Apache-2.0, Go backend). Visualizes mesh topology from Prometheus metrics and Kubernetes API queries, showing circuit breakers, request rates, and traffic flow. Integrates with Jaeger for distributed tracing and Grafana for metrics. **Requires Istio**—not a general-purpose topology mapper for non-mesh environments .

- **[TraceMap](https://github.com/copperbox/tracemap)**  
  Observability service for incident response that acts as an OTLP collector, learning service topology directly from the traces and metrics services already emit. Renders a **live interactive dependency map** with health encoded as heat (green/amber/red) on node borders and edges. Detects communities via label propagation over the call graph. Infers databases, queues, and external APIs from semantic-convention attributes even when those dependencies emit no telemetry .

- **[ServiceRadar](https://github.com/carverauto/serviceradar)**  
  Distributed network monitoring with a **GPU-native topology map** (ServiceRadar Atlas) rendering millions of interactive nodes and edges at 60fps via deck.gl and Apache Arrow. Includes a Graph Network Mapper discovery engine using SNMP/LLDP/CDP to map interfaces and topology relationships. Uses Dgraph as the topology graph store and CloudNativePG with TimescaleDB/pgvector for relational and time-series data. Apache-2.0 .

- **[Kubedian](https://pypi.org/project/kubedian/)**  
  Kubernetes-native tool that reconstructs service dependency graphs from manifests—Kustomize overlays, Deployment env vars, ConfigMaps, Helm charts, Istio/Ingress routing. Exposes the graph as SQLite with CLI queries (`callers`, `callees`, `trace`, `impact`, `datastore-clients`) and an MCP server for AI agents. Derives topology from deployment reality without running the cluster. Apache-2.0 .

- **[OpsCat](https://github.com/sumant1122/opscat)**  
  Zero-config, single-binary software catalog and **interactive 2D dependency graph** (Go, Apache-2.0, <30MB RAM). Auto-discovers services from codebases (Go, Node, Python, Rust, Java), containers, K8s/Helm/Terraform, and API specs. Provides semantic natural-language search, compliance scorecards, and a native MCP server for AI coding agents. SQLite persistence .

- **[Atlas CMDB](https://github.com/mojoaar/atlascmdb)**  
  Open-source CMDB (Next.js) with services, applications, CIs, assets, and teams. Features an **interactive relationship graph** with BFS depth control (1–6 hops) and Dagre auto-layout, plus rack management and CSV import/export. SQLite for development, PostgreSQL for production .

### Additional Strong Open-Source Options

- **flux-topology** — CLI + agent skill (MIT) that builds a dependency/topology graph of a Kubernetes/FluxCD GitOps repository by static analysis, so AI agents can reason about service relationships without cluster access. Commands include `map`, `trace`, and `app-card` with JSON output .
- **TerraNova (ESnet)** — Open-source network mapping software released April 2026; transforms network parameters into customizable geographical or logical topology maps. Includes a Grafana plug-in for real-time and historical traffic visualization, with outputs in SVG, Grafana, and embed code .
- **freeitsm network mapper** — Lightweight PHP-based network diagram tool within a broader ITSM/CMDB project; stores diagram nodes and connectors with optional CMDB relationship binding .

**Frameworks for building custom systems**: For **Istio service mesh topology**, **Kiali** is the standard open-source console . For **trace-derived topology without a mesh**, **TraceMap** learns the graph from existing OpenTelemetry instrumentation and renders a live health-encoded map . For **network/infrastructure discovery with SNMP/LLDP**, **ServiceRadar** provides a GPU-scalable Atlas map . For **Kubernetes manifest-based reasoning** without cluster access, **Kubedian** reconstructs topology statically . For **codebase-driven discovery with AI agent integration**, **OpsCat** auto-scans and exposes an MCP interface . For **CMDB-style relationship graphing**, **Atlas CMDB** offers an interactive BFS-controlled graph . None of these match Dynatrace Smartscape's full-stack automatic mapping or ServiceNow's enterprise CMDB depth.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Discovery method varies significantly**: Kiali reads Istio/Prometheus telemetry ; TraceMap learns from OpenTelemetry traces ; ServiceRadar uses SNMP/LLDP/CDP discovery ; Kubedian parses manifests ; OpsCat scans codebases . These produce different views of "topology"—runtime calls, network adjacencies, deployment references, or code imports—and are not interchangeable.
- **Kiali requires Istio**: It is not a general-purpose topology mapper for non-mesh environments .
- **Curated catalogs drift**: Atlas CMDB and Backstage depend on manual or scheduled updates; without governance, the graph becomes stale inventory rather than live topology.
- **Real-time claims vary**: TraceMap updates as traces arrive ; ServiceRadar renders live discovery data ; Kubedian rebuilds only when source files change . Evaluate freshness requirements against your incident response needs.
- **Licensing varies**: Kiali is Apache-2.0, ServiceRadar is Apache-2.0, OpsCat is Apache-2.0, Kubedian is Apache-2.0, flux-topology is MIT. Atlas CMDB license should be verified on its repository.

---

**Made for SREs, platform engineers, and architects evaluating real-time topology discovery and visualization infrastructure.**  
Let's make topology mapping more open, observable, and operationally honest.
