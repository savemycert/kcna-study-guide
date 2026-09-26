# KCNA Glossary

175 KCNA terms and services, each in one plain-English sentence.

[#](#) · [A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [J](#j) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [V](#v) · [W](#w)

## #

- **4Cs of cloud native security**: The nested Cloud, Cluster, Container, and Code layers used to plan defense in depth.

## A

- **Access mode**: The mount rule for a volume: ReadWriteOnce, ReadOnlyMany, ReadWriteMany, or ReadWriteOncePod.
- **Admission controller**: An API server plugin that can modify or reject a request after authorization and before storage.
- **Alertmanager**: The Prometheus component that deduplicates, groups, silences, and routes alert notifications.
- **Annotation**: Key-value metadata on an object for non-identifying information that selectors cannot use.
- **Argo CD**: A graduated CNCF GitOps controller with a web UI showing each application's sync status.
- **Argo Rollouts**: A controller that automates canary and blue-green releases with metric-based analysis.
- **Artifact Hub**: A public index for finding charts and other cloud native packages.
- **Available condition**: The Deployment status condition reporting whether enough replicas are ready to serve.

## B

- **Blue-green deployment**: A release pattern that runs a full new environment alongside the old one and switches all traffic at once.

## C

- **Calico**: A CNI plugin offering routed networking and full NetworkPolicy enforcement.
- **Canary release**: A release pattern that sends a small share of traffic to the new version and increases it while it stays healthy.
- **change-cause annotation**: The `kubernetes.io/change-cause` annotation that populates the CHANGE-CAUSE column of rollout history.
- **Chart**: A Helm package containing `Chart.yaml`, default `values.yaml`, and a `templates/` directory.
- **Cilium**: An eBPF-based CNI plugin providing networking, policy enforcement, and traffic flow visibility.
- **Cloud native**: The CNCF's term for building scalable apps in dynamic public, private, or hybrid environments using containers, meshes, microservices, immutable infrastructure, and declarative APIs.
- **Cloud Native Buildpacks**: A CNCF project that turns source code into OCI images without a Dockerfile.
- **cloud-controller-manager**: The component holding cloud-provider-specific controllers, such as the one that creates cloud load balancers.
- **Cluster Autoscaler**: A component that adds nodes when Pods cannot be scheduled and removes underused nodes.
- **ClusterIP**: The default Service type, a virtual IP reachable only from inside the cluster.
- **ClusterRole**: An RBAC object listing allowed verbs across all namespaces or on cluster-scoped resources.
- **ClusterRoleBinding**: An RBAC object granting a ClusterRole to subjects throughout the cluster.
- **CNCF**: The Cloud Native Computing Foundation, a Linux Foundation project that hosts cloud native open source under neutral governance.
- **CNCF Ambassador**: A recognized community advocate who teaches and promotes cloud native technology without governance authority.
- **CNCF Code of Conduct**: The behavior standard applied across CNCF projects and events.
- **CNCF landscape**: An interactive map that groups cloud native projects and products by function and shows project maturity.
- **ConfigMap**: An object holding non-sensitive configuration delivered to Pods as environment variables or files.
- **Container image**: A portable, layered, read-only package of an application and its dependencies from which containers start.
- **Container Network Interface (CNI)**: The plugin standard used to attach Pods to the network, assign their IPs, and connect nodes.
- **Container registry**: A server that stores and serves container images, such as Docker Hub or a private registry.
- **Container Runtime Interface (CRI)**: The gRPC API the kubelet uses to direct a container runtime such as containerd or CRI-O.
- **Container Storage Interface (CSI)**: The standard API through which out-of-tree storage drivers provision, attach, and mount volumes.
- **Context propagation**: Passing trace identifiers along with outgoing requests so spans from different services join one trace.
- **Continuous delivery (CD)**: Extending the pipeline to release artifacts to environments, with production gated or automatic.
- **Continuous integration (CI)**: Automatically testing, building, scanning, and pushing an artifact on every code change.
- **Contributor**: Anyone who helps a project through code, documentation, issue triage, reviews, or user support.
- **Control plane**: The set of components that expose the API, store cluster state, schedule Pods, and run reconciliation controllers.
- **CoreDNS**: The cluster DNS server that resolves Service names such as `api.shop.svc.cluster.local`.
- **CrashLoopBackOff**: A status showing a container that repeatedly starts and exits, restarted with increasing delays.
- **CreateContainerConfigError**: A status showing a container cannot be created because a referenced ConfigMap or Secret is missing.

## D

- **DaemonSet**: A workload controller that runs one copy of a Pod on every eligible node.
- **Declarative API**: An interface where you state the desired outcome and the system works out the steps.
- **Deployment**: An object that manages ReplicaSets to provide declarative rolling updates, rollbacks, and scaling for stateless apps.
- **Dockershim**: The former in-kubelet adapter for Docker Engine, deprecated in 1.20 and removed in 1.24.
- **Drift**: A difference between the live cluster and the declared desired state, such as a manual edit.
- **Dynamic provisioning**: Automatic creation of a PV when a PVC references a StorageClass and no matching PV exists.

## E

- **emptyDir**: A Pod-lifetime scratch volume that survives container restarts and can be shared by the Pod's containers.
- **EncryptionConfiguration**: The API server configuration that encrypts chosen resources, such as Secrets, before they reach etcd.
- **End user**: An organization that runs cloud native technology for its own business rather than selling it.
- **etcd**: The consistent, distributed key-value store holding all cluster state, accessed directly only by the API server.
- **Events**: Short-lived, namespaced records from the scheduler, kubelet, and controllers that `kubectl describe` shows at the bottom.
- **Exporter**: A process that exposes a third-party system's metrics in Prometheus format, such as node_exporter.
- **ExternalName**: A Service type that answers DNS lookups with a CNAME for an external hostname.

## F

- **Fluent Bit**: A lightweight sibling of Fluentd commonly run as the per-node log agent.
- **Fluentd**: A graduated CNCF project that collects, transforms, and routes log data.
- **Flux**: A graduated CNCF GitOps toolkit configured entirely through Kubernetes custom resources.
- **Four golden signals**: Latency, traffic, errors, and saturation, a common baseline for service health.
- **Function as a Service (FaaS)**: A serverless form in which individual functions run in response to events.

## G

- **Gateway API**: The more expressive Kubernetes routing API positioned as the successor to Ingress.
- **GitOps**: An operating model where desired state lives in Git and an in-cluster agent pulls and continuously reconciles it.
- **Graduated**: The highest CNCF maturity level, signaling a stable, widely adopted, production-ready project.

## H

- **Headless Service**: A Service with `clusterIP: None` whose DNS lookup returns the individual Pod IPs.
- **Helm**: The graduated CNCF package manager that installs and upgrades templated application bundles.
- **helm history**: A command listing a release's revisions with states such as deployed, superseded, failed, or pending-upgrade.
- **helm upgrade --atomic**: An upgrade option that rolls the release back automatically if the upgrade fails or times out.
- **helm upgrade --wait**: An upgrade option that waits for resources to become ready before reporting success.
- **Horizontal Pod Autoscaler (HPA)**: A controller that changes a workload's replica count based on metrics against a target.
- **hostPath**: A volume that mounts a directory from the node's filesystem, tying the Pod to that node and widening host access.

## I

- **Image digest**: An immutable SHA-256 content hash that identifies exactly one image build.
- **Image signing**: Attaching a cryptographic signature to an image, for example with Sigstore cosign, so its origin can be verified.
- **ImagePullBackOff**: A status showing repeated failures to pull an image, retried with increasing delays.
- **imagePullPolicy**: A container field (Always, IfNotPresent, or Never) that controls when the node fetches an image from the registry.
- **Immutable infrastructure**: Replacing deployed servers or containers with new builds instead of modifying them in place.
- **Incubating**: The middle CNCF maturity level for projects with production users and a growing contributor base.
- **Ingress**: An API object defining HTTP host and path routing and TLS termination toward Services.
- **Ingress controller**: The proxy that watches Ingress objects and actually implements their routing rules.

## J

- **Jaeger**: A graduated CNCF tracing backend that stores traces and displays span timelines.
- **Job**: A workload controller that runs Pods until a task completes; a CronJob runs Jobs on a schedule.

## K

- **KEDA**: A graduated CNCF project that scales workloads on external event sources, including down to zero.
- **Knative**: A CNCF project that brings request-driven autoscaling (Serving) and event wiring (Eventing) to Kubernetes.
- **kube-apiserver**: The control plane component through which every client and component reads or changes cluster state.
- **kube-controller-manager**: The process that runs the built-in controllers, such as the ReplicaSet, Deployment, node, and Job controllers.
- **kube-proxy**: The per-node agent that programs kernel packet rules so traffic to a Service IP reaches a backing Pod.
- **kube-scheduler**: The control plane component that filters and scores nodes to choose where each unassigned Pod runs.
- **kube-state-metrics**: An exporter that turns the status of Kubernetes objects, like Deployment replica counts, into metrics.
- **KubeCon + CloudNativeCon**: The CNCF's flagship conferences, held in several regions each year.
- **kubeconfig**: The client file listing clusters, user credentials, and contexts that kubectl uses to reach an API server.
- **kubectl apply**: The declarative command that creates or patches objects to match manifest files and is safe to repeat.
- **kubectl rollout status**: A command that follows a Deployment rollout and keeps waiting if it stalls.
- **kubectl rollout undo**: A command that returns a Deployment to an earlier revision through a new rolling update.
- **kubelet**: The agent on each node that has the runtime start a Pod's containers, runs probes, and reports status.
- **Kubernetes network model**: The rule set in which each Pod has its own IP and can reach every other Pod without NAT.
- **Kustomize**: A template-free tool, built into kubectl, that customizes plain YAML through bases and overlays.

## L

- **Label**: A key-value pair on an object that selectors use to group and target objects.
- **LFX Mentorship**: A Linux Foundation program pairing newcomers with mentors on real open source project work.
- **LimitRange**: A namespaced object setting default, minimum, and maximum resource values for individual containers or Pods.
- **Linux Foundation**: The nonprofit umbrella organization under which the CNCF operates.
- **Liveness probe**: A health check whose repeated failure makes the kubelet restart the container.
- **LoadBalancer**: A Service type that asks the cloud provider for an external load balancer in front of the Service.
- **Logs**: Timestamped records of discrete events, useful for the detail of a specific moment.

## M

- **Maintainer**: A trusted project leader who reviews and merges changes and sets technical direction.
- **maxSurge**: The number or percentage of extra Pods a rolling update may create above the desired count.
- **maxUnavailable**: The number or percentage of Pods that may be missing below the desired count during a rolling update.
- **Metrics**: Numeric measurements with labels, sampled over time and suited to trends and alerts.
- **metrics-server**: A cluster add-on serving current node and Pod CPU and memory for `kubectl top` and the HPA, with no history.
- **Microservices**: An architecture of small, independently deployable services, each owning one business capability.
- **Monitoring**: Watching predefined health checks, dashboards, and thresholds for failure modes you already expect.

## N

- **Namespace**: A virtual partition of a cluster that scopes object names, access control, and quotas.
- **NetworkPolicy**: A namespaced allow-list that restricts ingress and egress traffic for the Pods it selects.
- **Node affinity**: Pod rules, required or preferred, that use label expressions to choose eligible nodes.
- **NodePort**: A Service type that opens the same high port on every node to forward external traffic to the Service.
- **nodeSelector**: A Pod field requiring exact label matches on the node it runs on.
- **NotReady**: A node status meaning its kubelet is no longer reporting healthy to the control plane.

## O

- **Observability**: The ability to infer a system's internal state from the telemetry it emits, including for unanticipated problems.
- **OOMKilled**: A termination reason meaning the container exceeded its memory limit.
- **Open Container Initiative (OCI)**: The Linux Foundation project that publishes the image, runtime, and distribution specifications for containers.
- **OpenCost**: A CNCF project that measures Kubernetes workload cost and allocates it by namespace, label, or team.
- **OpenTelemetry**: A vendor-neutral CNCF standard of APIs, SDKs, and a Collector for generating and exporting telemetry.
- **Overlay**: A Kustomize layer that patches a base for a specific environment.

## P

- **pending-upgrade**: A Helm release state left by an interrupted upgrade that blocks further upgrades until resolved.
- **PersistentVolume (PV)**: A cluster-scoped object representing a real piece of storage with capacity, access modes, and a reclaim policy.
- **PersistentVolumeClaim (PVC)**: A namespaced request for storage that binds one-to-one to a PV and is referenced by Pods.
- **Pod**: The smallest deployable unit, one or more co-scheduled containers sharing an IP address and, optionally, volumes.
- **Pod anti-affinity**: A rule that keeps a Pod away from Pods matching a selector within a topology domain such as a node or zone.
- **Pod phase**: The high-level lifecycle state of a Pod: Pending, Running, Succeeded, Failed, or Unknown.
- **Pod Security Admission**: The built-in admission controller that checks Pods against the Pod Security Standards using namespace labels.
- **Pod Security Standards**: The Privileged, Baseline, and Restricted policy levels describing how locked down a Pod must be.
- **PodSecurityPolicy**: The earlier Pod admission mechanism, removed in Kubernetes 1.25.
- **Preemption**: The scheduler evicting lower-priority Pods so a higher-priority Pending Pod can fit.
- **ProgressDeadlineExceeded**: The reason recorded when a rollout stalls past its deadline; it triggers no automatic rollback.
- **progressDeadlineSeconds**: The time, 600 seconds by default, a rollout may go without progress before it is marked failed.
- **Progressing condition**: The Deployment status condition reporting whether a rollout is advancing or has completed.
- **Progressive delivery**: Gradually shifting traffic to a new version with automated checks that can halt the release.
- **Prometheus**: A graduated CNCF metrics system that scrapes HTTP endpoints and stores labeled time series.
- **PromQL**: The Prometheus query language for selecting and aggregating time-series data.
- **Push model**: A delivery approach in which an external pipeline holds cluster credentials and applies changes.

## Q

- **QoS class**: The Guaranteed, Burstable, or BestEffort category derived from a Pod's requests and limits, used to order evictions.

## R

- **Readiness probe**: A health check whose failure removes the Pod from Service endpoints without restarting it.
- **Reclaim policy**: The PV setting, Retain or Delete, that decides what happens to storage after its claim is deleted.
- **Reconciliation loop**: The continuous cycle in which a controller compares desired with observed state and acts to remove the difference.
- **Recreate**: A Deployment strategy that stops every old Pod before starting new ones, accepting downtime.
- **Release**: One named, installed instance of a Helm chart in a cluster.
- **ReplicaSet**: A controller object that keeps a set number of identical Pods running, matched by a label selector.
- **Resource limit**: The runtime ceiling on a container's CPU (throttled beyond it) or memory (OOMKilled beyond it).
- **Resource request**: The CPU or memory amount the scheduler reserves on a node when placing a Pod.
- **ResourceQuota**: A namespaced object capping total compute requests, limits, and object counts in that namespace.
- **Revision**: A numbered record of a Deployment template or Helm release state that a rollback can return to.
- **revisionHistoryLimit**: The number of old ReplicaSets a Deployment keeps for rollback, 10 by default.
- **Role**: An RBAC object listing allowed verbs on resources within a single namespace.
- **RoleBinding**: An RBAC object granting a Role or ClusterRole to subjects within one namespace.
- **RollingUpdate**: The default Deployment strategy that replaces old Pods with new ones gradually while keeping the app available.
- **runc**: The low-level reference implementation of the OCI runtime spec that creates the isolated container process.

## S

- **Sandbox**: The entry CNCF maturity level for early, experimental projects.
- **SBOM**: A software bill of materials, a machine-readable list of every component inside an artifact.
- **Secret**: An object for sensitive data whose values are base64-encoded, not encrypted, unless encryption at rest is set up.
- **securityContext**: Pod and container settings such as non-root user, dropped capabilities, and read-only root filesystem.
- **Serverless**: A model where the platform manages servers and scaling, typically including scale to zero.
- **Service**: An object giving a label-selected set of Pods a stable virtual IP and DNS name.
- **Service mesh**: An infrastructure layer, such as Istio or Linkerd, that manages service-to-service traffic including weighted routing.
- **ServiceAccount**: A namespaced API object that serves as the identity a Pod uses when calling the Kubernetes API.
- **Span**: A named, timed operation within a trace, such as one service's handling of a call.
- **Special Interest Group (SIG)**: A Kubernetes community group responsible for one ongoing area of the project, for example SIG Network.
- **Startup probe**: A health check that suspends liveness and readiness checks until a slow application has started.
- **StatefulSet**: A workload controller giving each Pod a stable name and its own persistent storage.
- **StorageClass**: A cluster-scoped template naming a provisioner and parameters used to create PVs on demand.

## T

- **Taint**: A node property with an effect that repels Pods lacking a matching toleration.
- **Technical Oversight Committee (TOC)**: The CNCF body that admits projects and votes on their movement between maturity levels.
- **Tekton**: A Kubernetes-native CI/CD framework whose pipeline steps run as Pods.
- **Toleration**: A Pod property that permits, but does not require, scheduling onto a node with a matching taint.
- **Trace**: The end-to-end record of one request across services, made up of nested spans.

## V

- **Values**: The configuration supplied to a Helm chart to fill in its templates.
- **Vertical Pod Autoscaler (VPA)**: A component that adjusts Pods' CPU and memory requests to match observed usage.
- **volumeClaimTemplates**: The StatefulSet field that creates a dedicated PVC for each replica.

## W

- **WaitForFirstConsumer**: A StorageClass binding mode that delays volume creation until a Pod uses the claim, so zones match.
- **Worker node**: A machine that runs Pods, hosting the kubelet, kube-proxy, and a container runtime.

[← Back to the study guide](README.md)
