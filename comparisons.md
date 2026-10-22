# KCNA Commonly Confused Services and Concepts

Side-by-side comparisons of the KCNA services and ideas that exam questions most often set against each other. Each table ends with the one thing to remember.

- [Domain 1: Kubernetes Fundamentals](#domain-1-kubernetes-fundamentals)
- [Domain 2: Container Orchestration](#domain-2-container-orchestration)
- [Domain 3: Cloud Native Application Delivery](#domain-3-cloud-native-application-delivery)
- [Domain 4: Cloud Native Architecture](#domain-4-cloud-native-architecture)

## Domain 1: Kubernetes Fundamentals

### Deployment vs StatefulSet vs DaemonSet vs Job

|                      | Deployment                      | StatefulSet                                     | DaemonSet                                  | Job                                             |
| -------------------- | ------------------------------- | ----------------------------------------------- | ------------------------------------------ | ----------------------------------------------- |
| Replica model        | N interchangeable Pods anywhere | N Pods with stable names (`db-0`, `db-1`)       | One Pod per eligible node                  | Pods that run until the task completes          |
| Storage              | Shared claim or none            | One PVC per replica from `volumeClaimTemplates` | Usually node paths or none                 | Usually none                                    |
| Replica count set by | `replicas` field                | `replicas` field                                | Number of eligible nodes                   | Completion of the work                          |
| Use it for           | Stateless web and API tiers     | Databases, clustered stateful systems           | Log collectors, node exporters, CNI agents | Batch tasks, migrations (CronJob for schedules) |
| Exam cue             | "stateless", "rolling update"   | "stable identity", "each replica its own disk"  | "one per node", "every new node"           | "run to completion"                             |

**Remember:** Deployment is the default. Stable identity or per-replica storage means StatefulSet, node coverage means DaemonSet, and finite work means Job.

### kube-apiserver vs kube-scheduler vs kube-controller-manager vs kubelet

|               | kube-apiserver                                                | kube-scheduler                         | kube-controller-manager                                  | kubelet                                                                |
| ------------- | ------------------------------------------------------------- | -------------------------------------- | -------------------------------------------------------- | ---------------------------------------------------------------------- |
| Runs on       | Control plane                                                 | Control plane                          | Control plane                                            | Every node                                                             |
| Job           | Serves the API; authn, authz, validation, persistence to etcd | Chooses a node for each unassigned Pod | Runs the loops that reconcile desired and observed state | Starts Pod containers through the runtime, runs probes, reports status |
| When it fails | kubectl stops working entirely                                | New Pods stay Pending with no node     | Failed Pods are not replaced                             | Node turns NotReady                                                    |
| Exam cue      | "front door", "only component that talks to etcd"             | "assigns Pods to nodes"                | "self-healing", "keeps replica count"                    | "node agent"                                                           |

**Remember:** The API server records, the scheduler decides placement, controllers correct drift, and the kubelet does the running.

### nodeSelector vs node affinity vs taints and tolerations

|                | nodeSelector                  | Node affinity                                                 | Taint + toleration                                                  |
| -------------- | ----------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------- |
| Set on         | Pod                           | Pod                                                           | Taint on node, toleration on Pod                                    |
| Direction      | Attracts Pod to labeled nodes | Attracts, or repels via `NotIn`/`DoesNotExist`                | Node repels Pods; toleration lifts the barrier only                 |
| Expressiveness | Exact key=value match         | Operators `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt` | Key, value, effect                                                  |
| Hard or soft   | Hard                          | Required (hard) or preferred with weights (soft)              | `NoSchedule` hard, `PreferNoSchedule` soft, `NoExecute` also evicts |
| Exam cue       | "simple label match"          | "preferred", "one of several values"                          | "keep Pods off a node", "dedicated GPU nodes"                       |

**Remember:** Affinity pulls, taints push, and a toleration never pulls. Dedicated nodes need a taint plus a toleration plus affinity.

### Role vs ClusterRole (and their bindings)

|            | Role                                              | ClusterRole                                                             |
| ---------- | ------------------------------------------------- | ----------------------------------------------------------------------- |
| Scope      | One namespace                                     | Cluster-wide                                                            |
| Can cover  | Namespaced resources (Pods, Secrets, Deployments) | Any namespace, plus cluster-scoped resources (nodes, PersistentVolumes) |
| Granted by | RoleBinding                                       | ClusterRoleBinding (everywhere) or RoleBinding (one namespace only)     |
| Deny rules | None                                              | None                                                                    |
| Exam cue   | "only in the dev namespace"                       | "across all namespaces", "read nodes"                                   |

**Remember:** Roles say what, bindings say who and where. A RoleBinding to a ClusterRole reuses one permission set inside a single namespace.

### ResourceQuota vs LimitRange

|             | ResourceQuota                                                    | LimitRange                                             |
| ----------- | ---------------------------------------------------------------- | ------------------------------------------------------ |
| Level       | Whole namespace (totals)                                         | Each container or Pod                                  |
| Controls    | Sum of CPU/memory requests and limits; object counts             | Default requests/limits, minimums, maximums            |
| Enforced    | At admission                                                     | At admission                                           |
| Side effect | Pods without requests/limits for a quota'd resource are rejected | Injects defaults so bare manifests pass the quota      |
| Exam cue    | "cap a team's total usage", "max number of Pods"                 | "default limits", "no container may request more than" |

**Remember:** A ResourceQuota caps what the whole namespace may consume; a LimitRange bounds each container and fills in values the manifest left out.

### CRI vs OCI

|                | CRI (Container Runtime Interface)                            | OCI (Open Container Initiative)                           |
| -------------- | ------------------------------------------------------------ | --------------------------------------------------------- |
| What it is     | Kubernetes gRPC API between kubelet and a runtime            | Linux Foundation body publishing open container specs     |
| Scope          | Kubernetes only                                              | Industry-wide                                             |
| Defines        | Pull image, create sandbox, start/stop container calls       | Image format, runtime behavior, registry distribution API |
| Implemented by | containerd, CRI-O                                            | runc (reference runtime), image builders, registries      |
| Exam cue       | "how the kubelet talks to the runtime", "dockershim removal" | "standard image format", "why Docker images still run"    |

**Remember:** CRI connects the kubelet to containerd or CRI-O; OCI standardizes what they run, and runc executes it.

## Domain 2: Container Orchestration

### ClusterIP vs NodePort vs LoadBalancer vs Ingress

|                | ClusterIP              | NodePort                                            | LoadBalancer                   | Ingress                                                                      |
| -------------- | ---------------------- | --------------------------------------------------- | ------------------------------ | ---------------------------------------------------------------------------- |
| Kind of object | Service type (default) | Service type                                        | Service type                   | Separate API object                                                          |
| Reachable from | Inside the cluster     | Any node IP on a high port (30000–32767 by default) | One external IP from the cloud | External HTTP(S) entry point                                                 |
| Layer          | 4                      | 4                                                   | 4                              | 7 (host and path)                                                            |
| Needs          | kube-proxy             | kube-proxy                                          | Cloud provider integration     | An Ingress controller                                                        |
| Exam cue       | "internal only"        | "any node's IP", "test access"                      | "public IP on a managed cloud" | "route by hostname or path", "TLS termination", "many apps, one entry point" |

**Remember:** The three Service types stack (LoadBalancer contains NodePort, which contains ClusterIP). Ingress routes HTTP to Services and does nothing without a controller.

### ConfigMap vs Secret

|              | ConfigMap                             | Secret                                                                         |
| ------------ | ------------------------------------- | ------------------------------------------------------------------------------ |
| Holds        | Non-sensitive settings                | Passwords, tokens, TLS keys                                                    |
| Stored as    | Plain text                            | base64 (an encoding, not encryption)                                           |
| Protection   | Normal RBAC                           | Encryption at rest via EncryptionConfiguration, tighter RBAC, minimal mounting |
| Delivered as | Env vars or mounted files             | Env vars or mounted files (files preferred)                                    |
| Exam cue     | "configuration file", "feature flags" | "credentials", "is it encrypted by default?"                                   |

**Remember:** Same delivery, different protection. A Secret is not encrypted until encryption at rest is configured.

### Liveness vs readiness vs startup probe

|            | Liveness                                           | Readiness                                      | Startup                                                          |
| ---------- | -------------------------------------------------- | ---------------------------------------------- | ---------------------------------------------------------------- |
| Asks       | Is the container stuck?                            | Can it serve traffic right now?                | Has it finished starting?                                        |
| On failure | kubelet restarts the container                     | Pod removed from Service endpoints; no restart | Keeps the other probes paused; restart only if it never succeeds |
| Visible as | Restart count rising, Unhealthy and Killing events | READY 0/1, empty endpoints, stalled rollouts   | Slow start tolerated                                             |
| Exam cue   | "deadlocked", "restart automatically"              | "stop sending traffic", "warming up"           | "legacy app takes minutes to boot"                               |

**Remember:** Liveness restarts, readiness gates traffic, startup protects slow boots from liveness.

### ImagePullBackOff vs CrashLoopBackOff vs Pending

|                      | Pending (persistent)                                       | ImagePullBackOff                                | CrashLoopBackOff                          |
| -------------------- | ---------------------------------------------------------- | ----------------------------------------------- | ----------------------------------------- |
| Scheduled to a node? | No (or waiting on storage)                                 | Yes                                             | Yes                                       |
| Image pulled?        | Not yet                                                    | No                                              | Yes                                       |
| Container started?   | No                                                         | No                                              | Yes, then exits repeatedly                |
| Typical cause        | Insufficient CPU/memory, unmet selector, untolerated taint | Wrong name or tag, missing registry credentials | Bad config, missing dependency, OOMKilled |
| First command        | `kubectl describe pod` (FailedScheduling)                  | `kubectl describe pod` (pull events)            | `kubectl logs <pod> --previous`           |

**Remember:** Pending is placement, ImagePullBackOff is the image, CrashLoopBackOff is the process itself.

### ReadWriteOnce vs ReadWriteMany vs ReadWriteOncePod

|                 | ReadWriteOnce (RWO)                 | ReadWriteMany (RWX)                   | ReadWriteOncePod (RWOP)         |
| --------------- | ----------------------------------- | ------------------------------------- | ------------------------------- |
| Read-write by   | One node (any number of Pods on it) | Many nodes                            | Exactly one Pod in the cluster  |
| Typical backing | Cloud block disks                   | NFS-style file storage                | CSI volumes only                |
| Exam cue        | "single node", "database disk"      | "shared across nodes", "many writers" | "guarantee only one Pod writes" |

**Remember:** RWO means one node, not one Pod. Use RWOP for true single-Pod exclusivity and RWX for shared writes across nodes.

### Retain vs Delete reclaim policy

|                          | Retain                                      | Delete                                  |
| ------------------------ | ------------------------------------------- | --------------------------------------- |
| After the PVC is deleted | PV and data kept, status Released           | PV and underlying disk removed          |
| Reuse                    | Manual: admin cleans up or recreates the PV | Not applicable; storage is gone         |
| Typical for              | Data you cannot afford to lose              | Dynamically provisioned volumes         |
| Exam cue                 | "survive accidental deletion"               | "clean up automatically with the claim" |

**Remember:** Retain waits for a human; Delete destroys the disk with the claim. Recycle is deprecated.

## Domain 3: Cloud Native Application Delivery

### RollingUpdate vs Recreate vs blue-green vs canary

|                                   | RollingUpdate                                           | Recreate                                           | Blue-green                                            | Canary                                                  |
| --------------------------------- | ------------------------------------------------------- | -------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------- |
| Built into Deployment `strategy`? | Yes (default)                                           | Yes                                                | No, a pattern                                         | No, a pattern                                           |
| How it works                      | New ReplicaSet grows as old shrinks, gated on readiness | Old Pods all stop, then new ones start             | Second full environment, all traffic switched at once | Small traffic share to new version, increased gradually |
| Downtime                          | None                                                    | Yes                                                | None                                                  | None                                                    |
| Rollback                          | `kubectl rollout undo`                                  | Redeploy the old version                           | Switch traffic back                                   | Route traffic back to stable                            |
| Extra requirement                 | Surge capacity                                          | None                                               | Double capacity during the release                    | Weighted routing (service mesh or Argo Rollouts)        |
| Exam cue                          | "default", "maxSurge / maxUnavailable"                  | "versions must never run together", "brief outage" | "two identical environments", "instant cutover"       | "5% of users first"                                     |

**Remember:** Only RollingUpdate and Recreate are strategy values. Blue-green switches everything at once; canary moves traffic a slice at a time.

### CI/CD push vs GitOps pull

|                           | Push (pipeline CD)                                                      | Pull (GitOps)                                             |
| ------------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------- |
| Who applies               | CI job outside the cluster (Jenkins, GitHub Actions, GitLab CI, Tekton) | Controller inside the cluster (Argo CD, Flux)             |
| Cluster credentials       | Stored in the CI system                                                 | Never leave the cluster                                   |
| Drift from manual edits   | Unnoticed until the next run                                            | Detected and reconciled continuously                      |
| Rollback                  | Rerun an older pipeline                                                 | `git revert`                                              |
| Record of what's deployed | Pipeline logs                                                           | Git history                                               |
| Exam cue                  | "pipeline runs kubectl apply"                                           | "single source of truth", "agent pulls from Git", "drift" |

**Remember:** Push means the pipeline reaches into the cluster; pull means the cluster reaches out to Git.

### Helm vs Kustomize

|                 | Helm                                                 | Kustomize                                       |
| --------------- | ---------------------------------------------------- | ----------------------------------------------- |
| Model           | Package manager with Go templates                    | Template-free base + overlays                   |
| Units           | Chart, values, release, revision                     | Base, overlay, `kustomization.yaml`             |
| Invoked by      | `helm install/upgrade/rollback`                      | `kubectl apply -k` (built into kubectl)         |
| Tracks installs | Yes, releases with numbered revisions                | No release concept                              |
| Best for        | Packaging, versioning, sharing, third-party software | Per-environment tweaks to manifests you own     |
| Exam cue        | "chart", "values.yaml", "package manager"            | "overlays", "no templating", "patch plain YAML" |

**Remember:** Helm packages and tracks releases; Kustomize patches plain YAML. GitOps tools can render either, and they can be combined.

### kubectl rollout undo vs helm rollback

|                   | `kubectl rollout undo`                                    | `helm rollback`                               |
| ----------------- | --------------------------------------------------------- | --------------------------------------------- |
| Operates on       | One Deployment                                            | A whole Helm release (every resource it owns) |
| History source    | Retained ReplicaSets (`revisionHistoryLimit`, default 10) | Helm release revisions (`helm history`)       |
| Target            | Previous revision, or `--to-revision=N`                   | A named revision number                       |
| Effect on history | Creates a new revision                                    | Creates a new revision                        |
| Automatic option  | None; Kubernetes never auto-rolls back                    | `helm upgrade --atomic` rolls back on failure |
| Exam cue          | "Deployment stuck", "ProgressDeadlineExceeded"            | "failed release", "pending-upgrade"           |

**Remember:** Both roll forward to an old state as a new revision. Only Helm's atomic upgrade does it automatically.

## Domain 4: Cloud Native Architecture

### Prometheus vs Fluentd vs OpenTelemetry vs Jaeger

|           | Prometheus                                               | Fluentd / Fluent Bit                                        | OpenTelemetry                                                             | Jaeger                                        |
| --------- | -------------------------------------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------- | --------------------------------------------- |
| Pillar    | Metrics                                                  | Logs                                                        | Traces, metrics, and logs (instrumentation)                               | Traces (backend)                              |
| Role      | Scrapes, stores, queries (PromQL), evaluates alert rules | Collects, enriches, and routes logs, usually as a DaemonSet | Vendor-neutral APIs, SDKs, and Collector to generate and export telemetry | Stores traces and shows span timelines        |
| Data flow | Pull from `/metrics` endpoints                           | Tails node log files, ships to a central store              | Exports to any compatible backend                                         | Receives spans, often via the OTel Collector  |
| Exam cue  | "scrape", "time series", "PromQL", "exporter"            | "stdout", "ship logs", "node agent"                         | "vendor-neutral", "instrument once", "context propagation"                | "visualize a request's path", "trace storage" |

**Remember:** Prometheus for numbers, Fluentd for events, OpenTelemetry to emit telemetry, Jaeger to view traces. OpenTelemetry is not a storage backend.

### Prometheus vs metrics-server

|            | Prometheus                                 | metrics-server                                  |
| ---------- | ------------------------------------------ | ----------------------------------------------- |
| What it is | Full monitoring and alerting system        | Lightweight add-on implementing the Metrics API |
| Data       | Any metric an endpoint or exporter exposes | Current CPU and memory of nodes and Pods only   |
| History    | Time-series storage                        | None, in-memory only                            |
| Consumers  | Grafana dashboards, PromQL, Alertmanager   | `kubectl top`, Horizontal Pod Autoscaler        |
| Exam cue   | "alerting", "trends", "PromQL"             | "kubectl top", "HPA on CPU"                     |

**Remember:** metrics-server keeps autoscaling and `kubectl top` working; Prometheus is what engineers query and alert on. Most clusters run both.

### HPA vs VPA vs Cluster Autoscaler vs KEDA

|                | HPA                                    | VPA                         | Cluster Autoscaler                      | KEDA                                      |
| -------------- | -------------------------------------- | --------------------------- | --------------------------------------- | ----------------------------------------- |
| Changes        | Number of Pod replicas                 | CPU/memory requests per Pod | Number of nodes                         | Number of replicas, driven by events      |
| Trigger        | Metric vs target (CPU, memory, custom) | Observed usage              | Pending Pods that can't fit; idle nodes | Queue depth and other event sources       |
| Scales to zero | No                                     | No                          | Not its job                             | Yes                                       |
| Exam cue       | "more replicas under load"             | "right-size requests"       | "add nodes when Pods are Pending"       | "scale on queue length", "zero when idle" |

**Remember:** HPA adds Pods, VPA resizes Pods, Cluster Autoscaler adds nodes, and KEDA reacts to events and can reach zero. They cooperate rather than compete.

### Sandbox vs Incubating vs Graduated

|                 | Sandbox                                        | Incubating                                    | Graduated                                                                 |
| --------------- | ---------------------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------- |
| Stage           | Entry point, early and experimental            | Proven with production users                  | Highest maturity                                                          |
| Signals         | Innovation; APIs may change, may never advance | Healthy contributor flow, documented adoption | Stable, broad adoption, multi-org committers, governance, security review |
| Adoption stance | Evaluate with caution                          | Promising, still maturing                     | Production-ready                                                          |
| Exam cue        | "experimental"                                 | "growing adoption"                            | "production-ready", "Kubernetes and Prometheus"                           |

**Remember:** Sandbox, then Incubating, then Graduated, with each move voted on by the TOC. No other levels exist.

### Monolith vs microservices

|                        | Monolith                             | Microservices                                       |
| ---------------------- | ------------------------------------ | --------------------------------------------------- |
| Unit of deployment     | Whole application                    | Each service                                        |
| Scaling                | Everything together                  | Busy services only                                  |
| Failure isolation      | Weak                                 | Strong                                              |
| Operational complexity | Low                                  | High: networking, versioning, distributed debugging |
| Good fit               | Small teams, early products          | Many teams, uneven load, independent releases       |
| Exam cue               | "single codebase", "simple to debug" | "independently deployable", "loosely coupled"       |

**Remember:** Microservices give up the simplicity of one deployable unit in return for independent scaling and releases, and orchestration tooling is how teams absorb the extra moving parts.

[← Back to the study guide](README.md)
