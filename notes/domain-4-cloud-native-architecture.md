# Domain 4: Cloud Native Architecture (12%)

The lightest domain, and almost entirely recognition: match a need to an observability pillar or CNCF project, match a principle to its definition, and place projects and people in the CNCF community.

## Observability

- **Monitoring vs observability:** monitoring checks for failures you predicted (dashboards, thresholds). Observability gives enough signal to investigate failures you didn't predict.

| Pillar  | What it is                            | Answers                                   | CNCF tooling                                        |
| ------- | ------------------------------------- | ----------------------------------------- | --------------------------------------------------- |
| Metrics | Labeled numbers over time             | Is it healthy, and what are the trends?   | Prometheus                                          |
| Logs    | Timestamped event records             | What happened on this Pod at this moment? | Fluentd, Fluent Bit                                 |
| Traces  | One request across services, as spans | Which hop is slow or failing?             | OpenTelemetry (instrument), Jaeger (store and view) |

- **Prometheus** (graduated; the second project to join CNCF): **pull model**. It scrapes HTTP endpoints (conventionally `/metrics`) found through Kubernetes service discovery, stores samples as time series keyed by metric name + labels, and is queried with PromQL, e.g. `rate(http_requests_total{job="api"}[5m])`.
- **Exporters** translate other systems into Prometheus format: node_exporter (host metrics), kube-state-metrics (object state such as Deployments and Pods).
- **Alerting split:** Prometheus evaluates PromQL alert rules and fires. **Alertmanager** deduplicates, groups, silences, and routes to email, Slack, or paging tools.
- **metrics-server vs Prometheus:** metrics-server keeps only current CPU/memory for nodes and Pods, in memory, with no history, and feeds `kubectl top` and the HPA. Prometheus scrapes any metric, keeps history, and drives Grafana dashboards and alerts. Clusters usually run both.
- **Logging pattern:** apps write to stdout/stderr; the runtime writes node files (what `kubectl logs` reads); a **DaemonSet** agent tails them, adds Pod/namespace metadata, and ships to a central store (Elasticsearch, Grafana Loki, or a cloud service). Node files vanish with rescheduling and rotation, hence the central store. Prefer structured JSON logs.
- **Fluentd** (graduated) and **Fluent Bit** (lighter, common as the per-node agent) collect, transform, and route logs.
- **Tracing:** a trace is a tree of spans. Context propagation (trace IDs in request headers) lets the backend join spans from different services. Sampling keeps trace volume manageable.
- **OpenTelemetry:** vendor-neutral APIs, SDKs, and the Collector for traces, metrics, and logs; formed by merging OpenTracing and OpenCensus. Instrument once, export anywhere. **Jaeger** (graduated) is a backend: stores traces and shows span timelines.
- **Performance:** four golden signals = latency, traffic, errors, saturation.
- **Cost:** requests reserve capacity whether used or not. Compare requested vs actual usage over time and right-size. **OpenCost** (CNCF) allocates workload cost by namespace, label, or team.
- **Pillars in sequence:** a metric alert detects, a trace localizes the slow service, logs explain the cause.

📖 Full lesson: [Observability in Cloud Native: Metrics, Logs, and Traces](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-observability-metrics-logs-traces/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

## Cloud Native Ecosystem and Principles

- **CNCF definition techniques (memorize the five):** containers, service meshes, microservices, immutable infrastructure, declarative APIs. Resulting systems: loosely coupled, resilient, manageable, observable, driven by automation.
- **Trap:** cloud native does not require a public cloud. The definition covers private and hybrid, and on-premises works.

|                | Monolith                    | Microservices                             |
| -------------- | --------------------------- | ----------------------------------------- |
| Deploy         | Whole app every time        | Each service independently                |
| Scale          | Everything together         | Only the busy service                     |
| Failure        | One bug can take down all   | Contained to a service                    |
| Ops complexity | Low                         | High (network calls, versioning, tracing) |
| Fit            | Small teams, early products | Independent teams and scaling needs       |

- **Immutable infrastructure:** replace, never patch in place. Build a new image, roll it out, discard the old one. Payoffs: reproducible deploys, easy rollback, no configuration drift. "SSH in and hotfix" is the anti-pattern.
- **Declarative APIs:** state the outcome, not the steps; control loops continuously drive actual state toward desired state (self-healing). Manifests in version control underpin GitOps.
- **Autoscalers:**

| Autoscaler         | Scales                                           | Trigger                                    |
| ------------------ | ------------------------------------------------ | ------------------------------------------ |
| HPA                | Pod replica count                                | CPU, memory, or custom metrics vs a target |
| VPA                | Each Pod's CPU/memory requests                   | Observed usage                             |
| Cluster Autoscaler | Node count                                       | Unschedulable Pending Pods, or idle nodes  |
| KEDA (graduated)   | Replicas from external events, including to zero | Queue depth and similar event sources      |

- Mnemonic: HPA = more Pods, VPA = resized Pods, Cluster Autoscaler = more nodes, KEDA = events and zero.
- **Serverless:** servers still exist; you just don't manage them. Scale-to-zero means idle costs nothing on managed platforms. FaaS = individual functions triggered by events. Trade-offs: cold starts, stateless and short-lived work.
- **Knative** is the Kubernetes answer: Serving (request-driven autoscaling, including to zero) and Eventing (connects event producers and consumers).
- **Landscape categories with flagship projects:** orchestration (Kubernetes), metrics (Prometheus), logs (Fluentd), tracing (Jaeger, OpenTelemetry), service mesh (Istio, Linkerd; Envoy proxy), runtimes (containerd, CRI-O), networking (Cilium), storage (Rook), packaging (Helm), GitOps (Argo, Flux), coordination and discovery (etcd, CoreDNS), security (Falco, OPA).

📖 Full lesson: [Cloud Native Principles and the CNCF Ecosystem](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-principles-cncf-ecosystem/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

## Cloud Native Community and Collaboration

- **CNCF** = nonprofit, part of the **Linux Foundation**, founded in 2015 to give cloud native open source projects neutral stewardship. Kubernetes (donated by Google) was its first project; Prometheus was second. It holds trademarks, funds infrastructure and events, and enforces governance. It does not sell products.
- **Maturity levels (exactly three, in order):**

| Level      | Signals                                                                                     | Cue                        |
| ---------- | ------------------------------------------------------------------------------------------- | -------------------------- |
| Sandbox    | Early, experimental; may change a lot or never advance                                      | "experimental", "new idea" |
| Incubating | Real production users, active contributors, maturing                                        | "growing adoption"         |
| Graduated  | Stable, widely adopted, production-ready; multi-org committers, governance, security review | "production-ready"         |

- **Trap:** "alpha", "certified", or "archived" offered as a maturity level is a distractor.
- Kubernetes graduated first, Prometheus second.
- **Technical Oversight Committee (TOC)** accepts new projects and votes on moves between levels, based on adoption, contributor diversity, governance, security, and Code of Conduct adoption. It does not run day-to-day project work (maintainers do) or budgets and membership.
- **CNCF landscape:** interactive map of hosted projects plus the wider ecosystem and commercial products, grouped by function, with each hosted project's maturity shown. Learn the categories, not the counts.
- **Inside a project:** contributors help in any way (code, docs, triage, reviews); maintainers review, merge, and set direction, earned through sustained contribution. Kubernetes organizes work in **SIGs** (SIG Network, SIG Storage, SIG Node, SIG Security) plus cross-cutting working groups.
- **CNCF Code of Conduct** sets expected behavior across projects and events.
- **Personas:**

| Persona         | Who                                                                                      |
| --------------- | ---------------------------------------------------------------------------------------- |
| End user        | Runs cloud native tech in production but doesn't sell it; feedback informs TOC decisions |
| Vendor / member | Builds products and services, funds the foundation, employs maintainers, owns no project |
| Ambassador      | Recognized advocate (meetups, talks, teaching); no project authority                     |

- **Where to collaborate:** GitHub (code, issues, "good first issue" labels), Kubernetes and CNCF Slack, public recorded SIG meetings, KubeCon + CloudNativeCon (several regions per year), LFX mentorship and Google Summer of Code.

📖 Full lesson: [CNCF Community, Project Maturity Levels, and Open Source Governance](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cncf-community-project-maturity-governance/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

[← Back to the study guide](../README.md)
