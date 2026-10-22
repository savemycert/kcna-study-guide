# Domain 1: Kubernetes Fundamentals (44%)

The heaviest domain by far. Questions name a job (store state, pick a node, start containers, grant access) or a symptom and ask which component, object, or setting owns it. Learn each piece by its single responsibility and most answers become elimination.

## Kubernetes Core Concepts

- **Two node roles.** Control plane = decides and records. Worker nodes = run containers and move packets. Filter every "which component" question through that split first.

| Component                | Runs on       | Its one job                                                           | Exam cue                                       |
| ------------------------ | ------------- | --------------------------------------------------------------------- | ---------------------------------------------- |
| kube-apiserver           | Control plane | Single entry point; authenticates, authorizes, validates, persists    | "front door", "all communication goes through" |
| etcd                     | Control plane | Consistent key-value store for all cluster state                      | "source of truth", "back up the cluster"       |
| kube-scheduler           | Control plane | Chooses a node for each unassigned Pod                                | "assigns Pods to nodes"                        |
| kube-controller-manager  | Control plane | Runs the built-in reconciliation controllers                          | "desired vs observed", "replace failed Pods"   |
| cloud-controller-manager | Control plane | Cloud-specific controllers, e.g. provisioning a cloud load balancer   | "cloud provider integration"                   |
| kubelet                  | Every node    | Node agent; makes the containers in each PodSpec run and stay healthy | "node agent", "runs probes"                    |
| kube-proxy               | Every node    | Programs kernel forwarding rules so Service IPs reach Pods            | "Service traffic on the node"                  |
| Container runtime        | Every node    | Pulls images and runs containers (containerd, CRI-O)                  | "actually runs containers"                     |

- **Only the API server touches etcd.** kubectl, kubelets, and controllers all go through the API server. An option saying kubectl writes to etcd is wrong.
- **Scheduler picks, kubelet runs.** The scheduler never starts a container.
- **Pod** = smallest deployable unit, one or more containers placed on the same node together. Containers in a Pod share one network namespace (one IP, talk over `localhost`) and can share volumes. Pods are disposable: a replacement is a new object with a new name and IP.
- **Multi-container Pods** only for tightly coupled helpers: sidecar log shipper, TLS proxy, init container that finishes setup before the app starts. Independent scaling means separate Pods.
- **Workload object ladder:**

| Object        | Adds                                                    | Use it for                                        |
| ------------- | ------------------------------------------------------- | ------------------------------------------------- |
| Pod           | One unit of co-scheduled containers                     | Debugging, one-off tasks; rarely created directly |
| ReplicaSet    | Holds N identical replicas via a label selector         | Almost never directly; Deployments own them       |
| Deployment    | Manages ReplicaSets: rolling updates, rollback, scaling | Default for stateless apps                        |
| StatefulSet   | Stable Pod identity and per-Pod storage                 | Databases, clustered stateful apps                |
| DaemonSet     | One Pod per eligible node                               | Node agents (logs, monitoring, networking)        |
| Job / CronJob | Run to completion, once or on a schedule                | Batch, migrations, scheduled tasks                |

- **Deployment update mechanics:** changing the Pod template creates a new ReplicaSet that scales up while the old one scales down. Old ReplicaSets remain as revision history, which is what `kubectl rollout undo deployment/web` uses.
- **Service** = stable virtual IP (ClusterIP) plus DNS name in front of a changing set of Pods. It picks backends by label selector; only ready Pods get traffic. Backend addresses live in EndpointSlices.
- **Service types:** ClusterIP (default, internal) → NodePort (adds a port on every node) → LoadBalancer (adds a cloud load balancer) → ExternalName (DNS CNAME only, no proxying). Ingress or Gateway API adds HTTP host/path routing in front of Services.
- **DNS name pattern:** `<service>.<namespace>.svc.cluster.local`; the short name works inside the same namespace.
- **Namespaces** scope names, RBAC, and quotas. Built-in: `default`, `kube-system`, `kube-public`, `kube-node-lease`. Nodes and PersistentVolumes are cluster-scoped.
- **Labels vs annotations:** labels are selectable identifiers (`app: web`); annotations hold non-identifying metadata and cannot be selected on. Selectors connect Services and ReplicaSets to Pods; `kubectl get pods -l app=web` uses the same mechanism.
- **Trap:** namespaces do not block network traffic. Pods in different namespaces can talk until a NetworkPolicy says otherwise.
- **Declarative model:** you submit desired state (`kubectl apply -f`), it is stored in etcd, and controllers loop forever comparing desired with observed state and closing the gap. That loop is what "self-healing" means: failures still happen, but divergence gets corrected.
- **Chain for one Deployment:** Deployment controller → ReplicaSet → ReplicaSet controller creates Pods → scheduler binds each to a node → kubelet starts containers via the runtime → kube-proxy updates Service rules. A dead node triggers the same chain to replace the missing replica.

📖 Full lesson: [Kubernetes Core Concepts: Architecture, Pods, Deployments, and Services](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-core-concepts/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

## Administration

- **kubectl only talks to the API server** over HTTPS. Even `kubectl logs` and `kubectl exec` are relayed by the API server to the kubelet.
- **kubeconfig** (default `~/.kube/config`) holds clusters, users (credentials), and contexts (cluster + user + optional default namespace). Several clusters from one workstation → switch contexts with `kubectl config use-context`.
- **Everyday verbs:** `get` (list), `describe` (detail plus recent events), `logs`, `exec`, `explain` (field docs). Flags: `-n` namespace, `-A` all namespaces, `-l` label filter, `-o yaml|wide` output format.
- **Component failure → symptom:**

| Unhealthy component     | What you see                                             |
| ----------------------- | -------------------------------------------------------- |
| kube-apiserver          | Every kubectl command fails                              |
| etcd                    | API reads/writes fail; desired state at risk             |
| kube-scheduler          | New Pods stay Pending with no node                       |
| kube-controller-manager | Failed Pods are not replaced; desired state not enforced |
| kubelet                 | Node goes NotReady                                       |
| kube-proxy              | Pods run, but Service traffic never arrives              |

- **etcd backup = cluster backup.** Run etcd with an odd member count to keep quorum.
- **Imperative vs declarative:**

|                 | Imperative (`create`, `run`, `scale`, `expose`) | Declarative (`apply -f`)       |
| --------------- | ----------------------------------------------- | ------------------------------ |
| You state       | An action                                       | An end state                   |
| Run it twice    | "Already exists" error or duplicate             | Converges; idempotent          |
| Source of truth | Live cluster                                    | Files in version control       |
| Fit             | Experiments                                     | Production, automation, GitOps |

- **Scaffolding trick:** `kubectl create deployment web --image=nginx --dry-run=client -o yaml` prints a manifest you then manage with apply.
- **RBAC's four objects:**

| Object             | Scope         | Role                                                                      |
| ------------------ | ------------- | ------------------------------------------------------------------------- |
| Role               | One namespace | Permission list for namespaced resources                                  |
| ClusterRole        | Cluster       | Permissions across namespaces or on cluster-scoped resources (nodes, PVs) |
| RoleBinding        | One namespace | Grants a Role, or a ClusterRole, to subjects in that namespace only       |
| ClusterRoleBinding | Cluster       | Grants a ClusterRole everywhere                                           |

- **RoleBinding → ClusterRole** is legal and common: define a permission set once, grant it per namespace.
- **RBAC is allow-only and additive.** No deny rules; anything not granted is refused. An answer describing an explicit deny rule is a distractor.
- **A rule = subject + verbs + resources.** Subjects: Users and Groups (humans, managed outside Kubernetes, no `kubectl create user`) and ServiceAccounts (API objects, identities for Pods). Verbs: `get`, `list`, `watch` (read); `create`, `update`, `patch`, `delete` (write).

```yaml
kind: Role
metadata: { name: read-pods, namespace: team-a }
rules:
  - apiGroups: [''] # core API group
    resources: ['pods']
    verbs: ['get', 'watch', 'list']
```

- **Check access:** `kubectl auth can-i list pods -n dev`, add `--as <subject>` to test someone else.
- **Namespaced vs cluster-scoped:** Pods, Deployments, Services, ConfigMaps, Secrets, Roles, RoleBindings are namespaced. Nodes, PersistentVolumes, ClusterRoles, ClusterRoleBindings, and Namespaces are not. `kubectl api-resources --namespaced=false` lists the latter. Deleting a namespace deletes everything inside it.
- **ResourceQuota vs LimitRange:** quota = the namespace's total budget (sum of CPU/memory requests and limits, object counts). LimitRange = per-container defaults, minimums, and maximums. Both are checked when objects are admitted to the API, not while Pods run.
- **Classic trap:** once a quota covers CPU or memory, Pods without requests/limits for those are rejected. Fix = a LimitRange that injects defaults.

📖 Full lesson: [Kubernetes Administration: kubectl, RBAC, Namespaces, and Resource Quotas](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-administration-rbac-kubectl/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

## Scheduling

- **Scheduling cycle:** the scheduler watches for Pods with no `nodeName`, then:
  1. **Filter:** drop nodes lacking enough unrequested CPU/memory, failing nodeSelector or required affinity, carrying an untolerated taint, or with a host-port conflict. Survivors are "feasible nodes".
  2. **Score:** rank feasible nodes (leftover capacity, image already cached, preferred affinity) and bind the Pod to the top one.
- **Zero feasible nodes → Pending**, retried as the cluster changes. The kubelet on the chosen node does the actual start.
- **Requests vs limits:**

|                   | Requests                | Limits                         |
| ----------------- | ----------------------- | ------------------------------ |
| Used by           | Scheduler, at placement | kubelet and kernel, at runtime |
| Meaning           | Reserved minimum        | Hard ceiling                   |
| CPU over limit    | n/a                     | Throttled                      |
| Memory over limit | n/a                     | OOMKilled                      |

- **Scheduler counts requests, not live usage.** A node full of idle Pods with big requests is still full.
- **Units:** `500m` = half a CPU core; memory in `Mi`/`Gi`.
- **QoS classes:** Guaranteed (requests = limits for every container), Burstable (requests below limits), BestEffort (none set; evicted first under memory pressure).
- **Placement tools by direction:**

| Mechanism                    | Set on | Effect                                            | Hard or soft      |
| ---------------------------- | ------ | ------------------------------------------------- | ----------------- |
| nodeSelector                 | Pod    | Exact label match required                        | Hard only         |
| Node affinity (required)     | Pod    | Expression-based filter                           | Hard              |
| Node affinity (preferred)    | Pod    | Weighted (1–100) scoring bonus                    | Soft              |
| Pod affinity / anti-affinity | Pod    | Place near / away from Pods matching a selector   | Hard or soft      |
| Taint                        | Node   | Repels Pods that lack a toleration                | Depends on effect |
| Toleration                   | Pod    | Allows (never forces) placement on a tainted node | n/a               |

- **nodeSelector** cannot express "one of these values", "label absent", or a preference. Those needs → node affinity with operators `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`. Node anti-affinity is just `NotIn`/`DoesNotExist`.
- **`IgnoredDuringExecution`:** rules apply at scheduling time only. If node labels change later, running Pods are not evicted.
- **topologyKey** defines "near" for Pod (anti-)affinity: `kubernetes.io/hostname` = same node; `topology.kubernetes.io/zone` = same zone. Anti-affinity across zones spreads replicas for availability; affinity co-locates a cache with its consumers. Inter-Pod affinity is costly to compute on very large clusters.
- **Taint effects:** `NoSchedule` (block new Pods, keep existing), `PreferNoSchedule` (soft), `NoExecute` (block new and evict running Pods without a toleration; `tolerationSeconds` delays eviction). `kubectl taint nodes node1 gpu=true:NoSchedule`.
- **Built-in taints:** control plane nodes carry `node-role.kubernetes.io/control-plane:NoSchedule`; unhealthy nodes get NoExecute taints such as `node.kubernetes.io/not-ready`.
- **Dedicated node pool = taint + toleration + affinity.** The taint keeps others out; the affinity pulls the special Pods in.
- **DaemonSet:** one Pod per eligible node, no replica count. New nodes get a Pod automatically. Subset of nodes → nodeSelector/affinity. DaemonSet Pods automatically tolerate not-ready/unreachable taints so agents keep running on troubled nodes.
- **Pending diagnosis:** `kubectl describe pod <name>` → Events.

| Event message                               | Cause                                          | Fix                                  |
| ------------------------------------------- | ---------------------------------------------- | ------------------------------------ |
| `Insufficient cpu` / `Insufficient memory`  | No single node has enough unrequested capacity | Lower requests, add or enlarge nodes |
| `didn't match Pod's node affinity/selector` | Label constraint unmet                         | Label a node or relax the rule       |
| `had untolerated taint`                     | Every candidate repels the Pod                 | Add a toleration or remove the taint |

- **Trap:** free capacity is per node, never pooled. Three nodes with 2 free CPUs each cannot fit a 3-CPU request.
- **Pending is a scheduling problem.** CrashLoopBackOff and ImagePullBackOff mean the Pod was already placed.
- **Priority and preemption:** a higher-PriorityClass Pending Pod can evict lower-priority Pods to get room.

📖 Full lesson: [Kubernetes Scheduling: Requests, Node Affinity, Taints and Tolerations](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-scheduling-nodes-affinity-taints/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

## Containerization

- **A container is a constrained Linux process**, not a mini VM. Namespaces limit what it can see (PID, network, mount, UTS, IPC, user). cgroups limit what it can use (CPU, memory, I/O).

|             | Container               | Virtual machine           |
| ----------- | ----------------------- | ------------------------- |
| Kernel      | Shared with host        | Own guest kernel          |
| Virtualizes | The OS                  | The hardware              |
| Start time  | Milliseconds to seconds | Seconds to minutes        |
| Footprint   | Megabytes               | Gigabytes                 |
| Isolation   | Weaker (kernel level)   | Stronger (hardware level) |

- **Image** = stack of read-only, content-addressed layers plus metadata. Shared layers are stored once. At run time a thin writable copy-on-write layer sits on top and disappears with the container, so persistent data belongs in volumes.
- **Image reference:** `registry/repository:tag`. Omitted parts default to Docker Hub and `latest`.
- **Tag vs digest:** a tag is a movable pointer; a digest (`@sha256:...`) is an immutable content hash. Avoid `latest` in production because two nodes can pull different images under the same tag.
- **Dockerfile instructions:** `FROM` (base), `RUN` (build-time command), `COPY` (add files), `EXPOSE` (document a port), `ENTRYPOINT` (fixed executable), `CMD` (overridable default arguments). Each filesystem-changing step is a cached layer, so copy dependency manifests and install before copying app code.
- **Smaller images:** alpine or distroless bases, and multi-stage builds that ship only the final artifact. Less to pull, less attack surface.
- **Runtime stack:**

```
kubelet --CRI (gRPC)--> containerd or CRI-O --OCI runtime spec--> runc --> process with namespaces + cgroups
```

|              | containerd                                   | CRI-O                                              |
| ------------ | -------------------------------------------- | -------------------------------------------------- |
| Origin       | Spun out of Docker, CNCF graduated           | Built for Kubernetes by the community, Red Hat-led |
| Scope        | General purpose, used outside Kubernetes too | Implements the CRI only                            |
| Typical home | Most managed Kubernetes services             | OpenShift                                          |

- **Dockershim:** Docker Engine never implemented CRI, so the kubelet carried an adapter. Deprecated in 1.20, removed in 1.24. `cri-dockerd` is the external adapter for anyone still wanting Docker Engine as the node runtime.
- **Trap:** Docker-built images were never affected. `docker build` produces OCI images, which containerd and CRI-O run unchanged. Only Docker Engine's role as the kubelet-driven runtime ended.
- **OCI (Open Container Initiative)**, founded in 2015 under the Linux Foundation, publishes three specs: image, runtime, distribution (registry API). runc is the reference runtime.
- **OCI vs CRI:** OCI = industry-wide artifact and low-level runtime standards. CRI = Kubernetes-only API between kubelet and a high-level runtime. Swapping them is a standard distractor, as is swapping containerd and runc.
- **Docker vs Podman:** Docker CLI talks to a privileged long-running daemon. Podman is daemonless and designed for rootless use, with a Docker-compatible CLI and the same OCI images. Related tools: buildah (build images), skopeo (inspect and copy between registries).
- **`docker run` flags:** `-d` background, `-p 8080:80` host:container port, `-e` env var, `--name`.
- **imagePullPolicy:**

| Policy       | Behavior                                    | Default when               |
| ------------ | ------------------------------------------- | -------------------------- |
| Always       | Check the registry on every container start | Tag is `latest` or omitted |
| IfNotPresent | Pull only if not cached on the node         | A specific tag is used     |
| Never        | Local cache only; fail if missing           | Never a default            |

- **Pull failures:** `ErrImagePull`, then `ImagePullBackOff` with growing retry delays. Causes: wrong name or tag, missing credentials (use image pull secrets for private registries), network. It is an image problem, not a scheduling or crash problem.

📖 Full lesson: [Containerization: Images, Container Runtimes, CRI and the OCI Explained](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/containerization-images-runtimes-oci/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

[← Back to the study guide](../README.md)
