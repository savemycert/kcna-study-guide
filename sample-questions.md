# KCNA Sample Questions with Answers

20 worked practice questions for the **Kubernetes and Cloud Native Associate (KCNA) (KCNA)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [KCNA practice questions](https://www.savemycert.com/practice/kubernetes-cloud-native-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide) on SaveMyCert.

## Question 1

*Kubernetes Fundamentals*

**What is the smallest deployable unit that Kubernetes creates and manages?** Choose one.

- **a.** A container
- **b.** A node
- **c.** A ReplicaSet
- **d.** A Pod

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Kubernetes never manages bare containers directly. Containers always run inside Pods, and the Pod is the unit Kubernetes schedules and manages.
- **b** ❌ A node is a machine (virtual or physical) that runs Pods. It is cluster infrastructure, not a deployable workload unit.
- **c** ❌ A ReplicaSet is a controller that keeps a set number of Pods running. It manages Pods; it is not itself the unit that gets scheduled onto nodes.
- **d** ✅ The Pod is the smallest deployable unit in Kubernetes. It wraps one or more containers plus shared storage and networking, and everything Kubernetes schedules is a Pod.

**The concept.** In Kubernetes, the atomic unit of deployment is the Pod, not the container. A Pod wraps one or more tightly coupled containers along with shared network and storage.

**Why this is correct.** Every workload you deploy - whether through a Deployment, Job, or DaemonSet - ultimately runs as Pods, and the scheduler places whole Pods onto nodes. Containers are tempting because they are what actually run your code, but Kubernetes only ever handles them wrapped in a Pod. ReplicaSets and nodes sit above and below the Pod respectively: one manages Pods, the other hosts them.

**How to reason it out**

1. You submit a workload (for example a Deployment) to the cluster.
2. Kubernetes creates Pod objects to represent the running instances.
3. The scheduler assigns each Pod to a node, and the kubelet there starts the Pod's containers.

> **Exam tip:** The Pod - not the container - is the smallest deployable, schedulable unit in Kubernetes.

</details>

📖 Learn this topic: [Kubernetes Core Concepts: Architecture, Pods, Deployments, and Services](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-core-concepts/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 2

*Kubernetes Fundamentals*

**In the Kubernetes control plane, which component exposes the Kubernetes API and acts as the single front door that all clients and other components communicate through?** Choose one.

- **a.** kube-scheduler
- **b.** etcd
- **c.** kube-apiserver
- **d.** kubelet

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ The scheduler is a client of the API server, not a front door. It watches for unscheduled Pods through the API and writes its node choice back through the API.
- **b** ❌ etcd is the backing datastore, and only the kube-apiserver talks to it. Clients and other components never contact etcd directly.
- **c** ✅ The kube-apiserver serves the Kubernetes REST API. Every client (kubectl, controllers, the scheduler, the kubelet) interacts with the cluster exclusively through it.
- **d** ❌ The kubelet is the per-node agent that runs Pods. It talks to the API server; it does not serve the cluster API itself.

**The concept.** The kube-apiserver is the hub of a Kubernetes cluster: it exposes the REST API, validates and processes requests, and is the only path to the cluster's state.

**Why this is correct.** Everything in Kubernetes flows through the API server - kubectl commands, controller reconciliation, scheduler decisions, and kubelet status reports. etcd is a tempting answer because it holds the state, but it sits behind the API server and is never contacted directly by clients. The scheduler and kubelet are both consumers of the API, not providers of it.

**How to reason it out**

1. A client such as kubectl sends an HTTPS request to the kube-apiserver.
2. The API server authenticates, authorizes, and validates the request.
3. The API server persists any change to etcd, and other components observe it through the API.

> **Exam tip:** kube-apiserver is the single entry point to the cluster - all components and clients go through it.

</details>

📖 Learn this topic: [Kubernetes Core Concepts: Architecture, Pods, Deployments, and Services](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-core-concepts/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 3

*Kubernetes Fundamentals*

**Which Kubernetes component is the only one that reads from and writes to etcd directly?** Choose one.

- **a.** kube-apiserver
- **b.** kube-proxy
- **c.** kube-controller-manager
- **d.** kubelet

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ By design, the kube-apiserver is the only component with a direct connection to etcd. All other components read and write cluster state through the API server.
- **b** ❌ kube-proxy watches Service and endpoint information via the API server to program network rules. It does not talk to etcd.
- **c** ❌ Controllers watch and update objects through the kube-apiserver. They never open a connection to etcd themselves.
- **d** ❌ The kubelet reports Pod and node status to the kube-apiserver over the API. It has no direct access to etcd.

**The concept.** etcd is the cluster's source of truth, but access to it is deliberately funneled through a single component: the kube-apiserver.

**Why this is correct.** Centralizing etcd access in the API server means authentication, authorization, admission control, and validation happen in exactly one place before any state changes. The controller manager and kubelet are plausible distractors because they constantly read and update state, but they always do so via API requests - if they wrote to etcd directly, they would bypass every security and validation layer.

**How to reason it out**

1. A component or user submits a change through the Kubernetes API.
2. The kube-apiserver validates the request and authorizes the caller.
3. The kube-apiserver alone persists the resulting object into etcd.

> **Exam tip:** Only kube-apiserver talks to etcd - every other component goes through the API server.

</details>

📖 Learn this topic: [Kubernetes Core Concepts: Architecture, Pods, Deployments, and Services](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-core-concepts/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 4

*Kubernetes Fundamentals*

**When you run a command such as kubectl get pods, which component does kubectl actually communicate with?** Choose one.

- **a.** The etcd datastore directly
- **b.** The container runtime on the node
- **c.** The kubelet on each worker node directly
- **d.** The kube-apiserver, over HTTPS

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ etcd is only ever accessed by kube-apiserver. kubectl has no direct connection to etcd.
- **b** ❌ The container runtime is invoked by the kubelet, never directly by a client such as kubectl.
- **c** ❌ kubectl never talks to a node's kubelet directly. The kubelet is contacted by kube-apiserver, not by the client tool.
- **d** ✅ kubectl is an HTTP client for the Kubernetes API. Every command it runs becomes a REST request sent to kube-apiserver, which is the only component clients talk to.

**The concept.** kubectl is a thin client. It translates commands into REST calls against the Kubernetes API and sends them to kube-apiserver over HTTPS.

**Why this is correct.** kube-apiserver is the single front door of the cluster: it authenticates the request, checks it against RBAC, validates it, and persists or reads the result in etcd. kubectl has no other network path into the cluster - it never reaches nodes, kubelets, the container runtime, or etcd on its own.

**How to reason it out**

1. kubectl reads the active context from kubeconfig to find the cluster address and credentials.
2. kubectl builds an HTTPS request for the requested API resource and sends it to kube-apiserver.
3. kube-apiserver authenticates and authorizes the request, then reads or writes the result, typically via etcd.

> **Exam tip:** kubectl only ever talks to kube-apiserver over the Kubernetes API - it never contacts nodes, kubelets, the runtime, or etcd directly.

</details>

📖 Learn this topic: [Kubernetes Administration: kubectl, RBAC, Namespaces, and Resource Quotas](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-administration-rbac-kubectl/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 5

*Kubernetes Fundamentals*

**Which Kubernetes control plane component is responsible for selecting a node for a newly created Pod that has no node assigned?** Choose one.

- **a.** kube-controller-manager
- **b.** kube-scheduler
- **c.** etcd
- **d.** kubelet

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ The controller manager runs reconciliation loops such as the Deployment and ReplicaSet controllers; it creates Pods but does not place them on nodes.
- **b** ✅ Correct. The kube-scheduler watches for Pods with no assigned node, evaluates the cluster's nodes, and binds each Pod to the best node it finds.
- **c** ❌ etcd is the cluster's key-value datastore. It stores object state but performs no scheduling logic.
- **d** ❌ The kubelet is the node agent that starts and monitors containers on its own node after a Pod has already been assigned there; it does not choose nodes.

**The concept.** Scheduling in Kubernetes means deciding which node should run a Pod. That decision belongs to one dedicated control plane component, the kube-scheduler.

**Why this is correct.** The kube-scheduler continuously watches the API server for Pods whose nodeName is empty. For each one it filters the nodes that can run the Pod, scores the survivors, and writes a binding that assigns the Pod to the winning node. The kubelet only acts after that binding exists, the controller manager only creates and repairs objects, and etcd only stores data.

**How to reason it out**

1. A controller (for example a Deployment) creates a Pod object with no node assigned.
2. The kube-scheduler notices the unscheduled Pod and evaluates all nodes for feasibility and score.
3. The scheduler binds the Pod to the chosen node, and the kubelet on that node pulls images and starts the containers.

> **Exam tip:** The kube-scheduler assigns Pods to nodes; the kubelet then runs them on the node it was given.

</details>

📖 Learn this topic: [Kubernetes Scheduling: Requests, Node Affinity, Taints and Tolerations](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-scheduling-nodes-affinity-taints/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 6

*Kubernetes Fundamentals*

**From the perspective of the Linux kernel, what is a container?** Choose one.

- **a.** A network device that routes traffic between Pods
- **b.** A physical server reserved for a single application
- **c.** A virtual machine that runs its own dedicated guest kernel
- **d.** An isolated process that shares the host operating system kernel with other containers

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Routing traffic between Pods is handled by cluster networking components such as kube-proxy and CNI plugins, not by the container itself.
- **b** ❌ A container is a software construct, not a piece of physical hardware; many containers can run on one physical or virtual server.
- **c** ❌ Running a dedicated guest kernel is what a virtual machine does, not a container; this is the key distinction between the two technologies.
- **d** ✅ A container is not a separate machine; it is a normal process that the kernel isolates using namespaces and constrains using cgroups, while all containers on a host still share that one kernel.

**The concept.** A container is an isolated process running on a shared host kernel, not a separate machine.

**Why this is correct.** Containers rely on the host Linux kernel's namespaces and cgroups to create isolation without the overhead of a separate operating system, so a container is fundamentally just a constrained process.

**How to reason it out**

1. The host runs a single Linux kernel.
2. Namespaces give each container its own view of processes, network, and mounts.
3. Cgroups limit how much CPU and memory each container can consume.
4. The result is an isolated process, not a full separate machine.

> **Exam tip:** A container is an isolated process sharing the host kernel, unlike a VM which carries its own kernel.

</details>

📖 Learn this topic: [Containerization: Images, Container Runtimes, CRI and the OCI Explained](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/containerization-images-runtimes-oci/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 7

*Kubernetes Fundamentals*

**What role does etcd play in a Kubernetes cluster?** Choose one.

- **a.** It runs the containers for control plane workloads
- **b.** It is a distributed key-value store holding the cluster's state and configuration
- **c.** It load balances traffic between Pods
- **d.** It decides which node each Pod should run on

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Containers are run by the container runtime under the kubelet's direction. etcd stores data; it does not execute workloads.
- **b** ✅ etcd is a consistent, distributed key-value database. Every Kubernetes object - Pods, Services, ConfigMaps, and more - is persisted there, making it the cluster's source of truth.
- **c** ❌ Traffic distribution to Pods is handled by Services together with kube-proxy's network rules, not by etcd.
- **d** ❌ Node selection is the job of kube-scheduler. etcd merely stores the resulting assignment as part of the Pod object.

**The concept.** etcd is the consistent, highly available key-value datastore that backs all Kubernetes cluster data - the definitive record of the cluster's desired and observed state.

**Why this is correct.** Every API object lives in etcd, which is why losing etcd without a backup means losing the cluster's state. The distractors assign etcd active behaviors - running containers, balancing traffic, scheduling - but etcd is purely a datastore: the scheduler, kube-proxy, and the container runtime perform those actions, and etcd just records the outcomes via the API server.

**How to reason it out**

1. The kube-apiserver writes every created or updated object into etcd.
2. Controllers and the scheduler read that state (through the API server) to make decisions.
3. Because etcd holds the source of truth, backing it up is how you back up the cluster.

> **Exam tip:** etcd is the cluster's key-value source of truth - it stores state, and only the API server accesses it.

</details>

📖 Learn this topic: [Kubernetes Core Concepts: Architecture, Pods, Deployments, and Services](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-core-concepts/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 8

*Kubernetes Fundamentals*

**What is the primary purpose of a kubeconfig file?** Choose one.

- **a.** It defines the desired state of application Pods
- **b.** It configures CPU and memory limits for containers
- **c.** It stores cluster addresses, user credentials, and named contexts that kubectl uses to connect to clusters
- **d.** It stores Role and RoleBinding definitions

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Pod desired state is defined in Kubernetes manifests such as Deployments and Pods, not in kubeconfig.
- **b** ❌ Container resource limits are set in Pod specs or LimitRange objects, not in kubeconfig.
- **c** ✅ kubeconfig holds the information kubectl needs to reach a cluster and authenticate: cluster endpoints, credentials, and the contexts that combine them.
- **d** ❌ RBAC objects live inside the cluster as API resources; they are not stored in the local kubeconfig file.

**The concept.** kubeconfig is a local configuration file that tells kubectl which cluster to talk to, which identity to authenticate as, and which namespace to default to.

**Why this is correct.** Without kubeconfig, kubectl would have no way to locate the cluster's API server or prove who is making the request. It is purely client-side configuration for connecting - it holds no cluster state such as Pods, RBAC rules, or resource limits.

**How to reason it out**

1. kubectl reads the kubeconfig file (by default ~/.kube/config) on startup.
2. It resolves the active context to a cluster entry (API server address, CA data) and a user entry (credentials).
3. kubectl uses those details to send authenticated requests to kube-apiserver.

> **Exam tip:** kubeconfig is client-side connection configuration - clusters, users, and contexts - not a store of cluster resources.

</details>

📖 Learn this topic: [Kubernetes Administration: kubectl, RBAC, Namespaces, and Resource Quotas](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-administration-rbac-kubectl/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 9

*Kubernetes Fundamentals*

**The kube-scheduler places a Pod on a node in two phases. Which answer lists the phases in the correct order?** Choose one.

- **a.** Bind the Pod to a random node, then verify the node can run it and move it if not
- **b.** Evict lower priority Pods from every node, then place the new Pod on the emptiest node
- **c.** Filter the nodes that can feasibly run the Pod, then score the remaining nodes and bind the Pod to the highest scoring one
- **d.** Score every node in the cluster, then filter out the nodes with the lowest scores

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ The scheduler never binds first and checks later. Feasibility is established before binding, and Kubernetes does not move a bound Pod to fix a bad placement.
- **b** ❌ Eviction is not a standard scheduling phase. Preemption can occur for high priority Pods, but normal scheduling is filter then score, not evict then place.
- **c** ✅ Correct. Filtering removes nodes that cannot run the Pod at all, and scoring ranks the feasible nodes so the scheduler can pick the best.
- **d** ❌ This reverses the phases. Scoring only happens on nodes that already passed filtering; infeasible nodes are never scored.

**The concept.** Kube-scheduler decisions are made in two ordered phases: filtering, which produces the set of feasible nodes, and scoring, which ranks those nodes to choose the best one.

**Why this is correct.** Filtering applies hard constraints such as resource requests, nodeSelector, required affinity, and taints. Any node that fails a filter is discarded. Scoring then applies soft preferences such as preferred affinity and resource balance to the surviving nodes, and the Pod is bound to the node with the highest score.

**How to reason it out**

1. Filtering: every node is checked against the Pod's hard requirements, producing the list of feasible nodes.
2. Scoring: each feasible node receives a score based on soft preferences and scheduler plugins.
3. Binding: the scheduler assigns the Pod to the highest scoring feasible node; if no node passes filtering, the Pod stays Pending.

> **Exam tip:** The scheduler filters for feasibility first, then scores the survivors; hard rules eliminate nodes, soft rules rank them.

</details>

📖 Learn this topic: [Kubernetes Scheduling: Requests, Node Affinity, Taints and Tolerations](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-scheduling-nodes-affinity-taints/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 10

*Container Orchestration*

**In the Kubernetes flat networking model, which statement is true?** Choose one.

- **a.** Every Pod is assigned its own unique IP address, and Pods can reach each other directly without NAT
- **b.** Pods can only communicate with other Pods scheduled on the same node
- **c.** Every Pod shares the IP address of the node it runs on
- **d.** Pod-to-Pod communication always requires going through a Service

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ This is the core requirement of the Kubernetes networking model: unique Pod IPs and NAT-free Pod-to-Pod communication.
- **b** ❌ The flat model explicitly allows Pods to communicate across nodes, not just locally.
- **c** ❌ Kubernetes gives each Pod its own IP address distinct from the node's IP; Pods do not share the host network by default.
- **d** ❌ Services provide a stable access point, but Pods can talk to each other directly using their own IPs without a Service in the middle.

**The concept.** Kubernetes mandates a flat network model where every Pod gets a unique, cluster-wide routable IP address.

**Why this is correct.** The Kubernetes networking model requires that every Pod receives its own IP, and that any Pod can reach any other Pod's IP directly without address translation, regardless of which node they run on.

**How to reason it out**

1. Recall that Kubernetes networking is built on three fundamental requirements: unique Pod IPs, NAT-free Pod-to-Pod communication, and agent-to-Pod communication.
2. Eliminate options describing node-shared IPs, same-node-only communication, or a mandatory Service hop, since none matches the flat model.
3. Confirm the remaining option describes unique IPs plus direct, NAT-free reachability.

> **Exam tip:** Every Pod gets its own IP, and Pods reach each other directly without NAT, this is the foundation the rest of Kubernetes networking builds on.

</details>

📖 Learn this topic: [Kubernetes Networking: Services, kube-proxy, CNI, DNS, and Ingress](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-networking-services-cni-ingress/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 11

*Container Orchestration*

**Which component is responsible for implementing the Kubernetes Pod networking model, including assigning Pod IP addresses and enabling cross-node routing?** Choose one.

- **a.** kube-proxy
- **b.** CoreDNS
- **c.** kube-scheduler
- **d.** The CNI (Container Network Interface) plugin

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ kube-proxy programs Service routing rules on each node; it does not assign Pod IP addresses.
- **b** ❌ CoreDNS provides DNS-based name resolution inside the cluster; it plays no role in assigning Pod IPs or routing packets.
- **c** ❌ kube-scheduler decides which node a Pod runs on based on resources and constraints; it does not implement Pod networking.
- **d** ✅ The CNI plugin is what actually wires up Pod networking, assigns Pod IPs, and enables cross-node routing; core Kubernetes only defines the requirements.

**The concept.** Core Kubernetes defines the networking requirements but delegates the actual implementation to a pluggable CNI plugin.

**Why this is correct.** The CNI plugin (such as Calico, Cilium, or Flannel) is installed into the cluster specifically to satisfy the flat networking model by assigning Pod IPs and routing traffic between nodes.

**How to reason it out**

1. Recognize that Kubernetes itself does not ship a built-in network data plane.
2. Match each control-plane component to its actual job: scheduler places Pods, kube-proxy handles Service routing, CoreDNS handles name resolution.
3. Identify the CNI plugin as the component that fulfills the Pod IP assignment and cross-node routing requirement.

> **Exam tip:** The CNI plugin, not core Kubernetes, is what actually implements Pod networking.

</details>

📖 Learn this topic: [Kubernetes Networking: Services, kube-proxy, CNI, DNS, and Ingress](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-networking-services-cni-ingress/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 12

*Container Orchestration*

**In the 4Cs of Cloud Native Security model, what are the four layers, ordered from outermost to innermost?** Choose one.

- **a.** Cloud, Cluster, Container, Code
- **b.** Cluster, Cloud, Code, Container
- **c.** Cloud, Compute, Container, Compliance
- **d.** Code, Container, Cluster, Cloud

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ This is the standard 4Cs ordering: the physical or virtual infrastructure (Cloud) is outermost, then the orchestrator (Cluster), then the runtime (Container), then the application (Code) at the center.
- **b** ❌ This scrambles the layer order; the correct sequence starts with Cloud, not Cluster.
- **c** ❌ Compute and Compliance are not part of the 4Cs model; the real layers are Cloud, Cluster, Container, and Code.
- **d** ❌ This reverses the correct order; the model runs outermost Cloud to innermost Code, not the other way around.

**The concept.** The 4Cs of Cloud Native Security describe nested layers of defense in depth, from the underlying infrastructure down to the application code.

**Why this is correct.** The four layers, from outermost to innermost, are Cloud (the infrastructure provider), Cluster (the Kubernetes orchestrator), Container (the runtime), and Code (the application itself).

**How to reason it out**

1. Recall that the 4Cs model is a defense-in-depth framework, not a random list.
2. Recall the specific four terms: Cloud, Cluster, Container, Code.
3. Order them from the broadest, outermost scope (infrastructure) to the narrowest, innermost scope (application code).

> **Exam tip:** The 4Cs run Cloud, then Cluster, then Container, then Code, from the outside in.

</details>

📖 Learn this topic: [Kubernetes Security: The 4Cs, RBAC, Secrets, and Pod Security Admission](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-security-4cs-rbac-secrets/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 13

*Container Orchestration*

**kubectl get pods shows a Pod's STATUS as Pending. Which of the following best describes what this phase means?** Choose one.

- **a.** The Pod is running but one of its containers is failing its liveness probe.
- **b.** The Pod has been accepted by the cluster, but one or more of its containers has not yet been created or is not yet running.
- **c.** The kubelet has stopped reporting the Pod's status to the control plane.
- **d.** All containers in the Pod have terminated and will not be restarted.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A Pod with a container failing its liveness probe is still in the Running phase; the kubelet restarts the container rather than moving the Pod out of Running.
- **b** ✅ This is exactly what Pending means: the API server accepted the Pod object, but scheduling or container creation has not finished yet, for example the Pod is still waiting to be placed on a node or its image is still being pulled.
- **c** ❌ That situation produces the Unknown phase, where the control plane has lost contact with the node, not Pending.
- **d** ❌ That describes the Succeeded or Failed phase, not Pending. Pending only applies before containers are up and running.

**The concept.** Kubernetes reports Pod lifecycle status as one of five phases: Pending, Running, Succeeded, Failed, or Unknown, and Pending is the phase before any container in the Pod is confirmed running.

**Why this is correct.** Pending covers the whole period between the API server accepting the Pod object and the point where at least one container starts running. That includes time spent waiting to be scheduled onto a node and time spent waiting for images to be pulled or volumes to be mounted, so a Pod can sit in Pending for very different underlying reasons.

**How to reason it out**

1. The Pod object is created and accepted by the API server.
2. The scheduler looks for a node that satisfies the Pod's requirements; until it finds one, the Pod stays Pending.
3. Once scheduled, the kubelet on that node begins pulling images and creating containers; the Pod remains Pending until a container starts.
4. As soon as a container is running, the phase moves to Running.

> **Exam tip:** Pending means accepted but not yet running - check kubectl describe pod for the specific reason, such as scheduling or image pull delays.

</details>

📖 Learn this topic: [Troubleshooting Kubernetes: Pod Status, Events, Logs, and Probes](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-troubleshooting-pods-events-logs/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 14

*Container Orchestration*

**In Kubernetes, where is a volume declared for a Pod to use?** Choose one.

- **a.** In the container image's Dockerfile.
- **b.** In the Pod's spec, listing volumes and how each container mounts them.
- **c.** In a separate Volume API object independent of any Pod.
- **d.** In the node's kubelet configuration file.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Dockerfiles define what goes into an image, not runtime storage; volumes are a Kubernetes runtime concept declared in the Pod spec.
- **b** ✅ A Volume is declared inline in the Pod spec's volumes list, and each container's volumeMounts section says where to mount it.
- **c** ❌ There is no standalone Volume object in the Kubernetes API; a Volume only exists as part of a Pod spec.
- **d** ❌ The kubelet reads Pod specs to know what volumes to set up; volumes themselves are not configured through kubelet configuration files.

**The concept.** A Volume in Kubernetes is defined as part of a Pod's spec: the top-level spec.volumes list declares the volume, and each container's volumeMounts section says where to mount it inside that container.

**Why this is correct.** Unlike a PersistentVolume, a plain Volume is not a standalone cluster object - it exists only as a section of the Pod spec that describes where its data comes from, such as emptyDir, configMap, secret, or a PVC reference, and it lives and dies with how that Pod is defined.

**How to reason it out**

1. The Pod spec includes a volumes array, each entry naming a volume and its source.
2. Each container in the same Pod spec lists volumeMounts referencing those volume names.
3. The kubelet sets up the declared volumes when it creates the Pod's containers.
4. Any container that mounts the same volume name shares access to the same data.

> **Exam tip:** Volumes are declared directly inside the Pod spec, not as a separate top-level API object.

</details>

📖 Learn this topic: [Kubernetes Storage: Volumes, PersistentVolumes, PVCs, and CSI](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-storage-volumes-pv-pvc-csi/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 15

*Cloud Native Application Delivery*

**By default, which deployment strategy does a Kubernetes Deployment use when its Pod template is updated?** Choose one.

- **a.** RollingUpdate
- **b.** Recreate
- **c.** Canary
- **d.** Blue-green

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ RollingUpdate is the default Deployment strategy. It gradually replaces old Pods with new ones as the new Pods pass their readiness checks.
- **b** ❌ Recreate terminates all existing Pods before creating replacements, causing downtime. It must be set explicitly; it is not the default.
- **c** ❌ Canary is a traffic-splitting pattern usually implemented with a service mesh or a tool such as Argo Rollouts; it is not a native Deployment strategy value.
- **d** ❌ Blue-green is a deployment pattern implemented with separate environments and a traffic cut-over; it is not a value of the Deployment strategy field.

**The concept.** Kubernetes Deployments support exactly two strategy field values, RollingUpdate and Recreate, and RollingUpdate is used whenever the strategy is left unspecified.

**Why this is correct.** RollingUpdate replaces Pods incrementally: the Deployment controller creates a new ReplicaSet, scales it up in steps bounded by maxSurge and maxUnavailable, and scales the old ReplicaSet down only as new Pods become ready. This keeps the application available throughout the update, which is why it is the sensible default.

**How to reason it out**

1. You update the Pod template in a Deployment, for example a new container image.
2. The Deployment controller creates a new ReplicaSet for the updated template.
3. Because no strategy was specified, Kubernetes applies RollingUpdate and scales the new ReplicaSet up and the old one down gradually.

> **Exam tip:** RollingUpdate is the Deployment default; Recreate must be chosen explicitly and causes downtime.

</details>

📖 Learn this topic: [Cloud Native Application Delivery: GitOps, Helm, and Deployment Strategies](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-application-delivery-gitops-helm/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 16

*Cloud Native Application Delivery*

**Which Deployment strategy terminates all existing Pods before any replacement Pods are created, resulting in a period of downtime?** Choose one.

- **a.** Blue-green
- **b.** RollingUpdate
- **c.** Canary
- **d.** Recreate

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Blue-green keeps the old environment fully running until traffic is cut over to the new one; it does not tear down old Pods first.
- **b** ❌ RollingUpdate keeps old Pods serving while new ones come up, avoiding a full outage.
- **c** ❌ Canary releases a small subset of new Pods alongside the existing ones; it does not remove all old Pods first.
- **d** ✅ Recreate scales the old ReplicaSet to zero before creating any Pods from the new ReplicaSet, so there is a gap with no running Pods.

**The concept.** Recreate is the non-default Deployment strategy that prioritizes a clean cutover over availability.

**Why this is correct.** Setting strategy.type to Recreate tells the Deployment controller to scale the old ReplicaSet to zero Pods before scaling the new ReplicaSet up at all, which guarantees no two versions run at once but also guarantees a downtime window.

**How to reason it out**

1. A Deployment is configured with strategy.type: Recreate.
2. On update, the controller scales the existing ReplicaSet down to zero Pods.
3. Only after all old Pods are gone does the controller scale up the new ReplicaSet.

> **Exam tip:** Recreate trades availability for a clean, non-overlapping cutover between versions.

</details>

📖 Learn this topic: [Cloud Native Application Delivery: GitOps, Helm, and Deployment Strategies](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-application-delivery-gitops-helm/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 17

*Cloud Native Application Delivery*

**During a rolling update, kubectl get pods shows Pods from both the old and new ReplicaSet running at the same time. Why does this happen?** Choose one.

- **a.** The rollout is gated on readiness: the old ReplicaSet is scaled down only as new Pods pass their readiness checks and become available.
- **b.** The Deployment has two separate strategy fields active simultaneously.
- **c.** This always indicates a misconfiguration that must be fixed immediately.
- **d.** Kubernetes always keeps every previous ReplicaSet's Pods running permanently.

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ RollingUpdate creates a new ReplicaSet and grows it in steps, but only shrinks the old ReplicaSet as new Pods report Ready, so for part of the rollout both ReplicaSets legitimately have running Pods.
- **b** ❌ A Deployment has a single strategy field at a time; seeing two ReplicaSets is a normal effect of RollingUpdate's gradual replacement, not evidence of multiple strategies.
- **c** ❌ Seeing both ReplicaSets with Pods during a rollout is completely normal, expected behavior, not a sign of misconfiguration.
- **d** ❌ Old ReplicaSets are scaled down as the rollout progresses; their Pods are not kept running permanently.

**The concept.** A two-ReplicaSet picture during a rollout is the expected, healthy shape of a RollingUpdate in progress, not automatically a problem.

**Why this is correct.** Because the new ReplicaSet only grows as new Pods become Ready, and the old ReplicaSet only shrinks in step with that growth, both ReplicaSets normally show running Pods for some period during any healthy rollout.

**How to reason it out**

1. A Deployment update triggers creation of a new ReplicaSet.
2. The new ReplicaSet scales up as its Pods pass readiness checks.
3. The old ReplicaSet scales down at the same pace, so kubectl get pods briefly shows Pods from both.

> **Exam tip:** Two ReplicaSets both holding Pods during an update is expected RollingUpdate behavior, not inherently a fault.

</details>

📖 Learn this topic: [Debugging Application Delivery: Stuck Rollouts, Failed Releases, and Rollbacks](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-debugging-deployments-rollouts/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 18

*Cloud Native Architecture*

**Which of the three observability pillars is best described as numeric measurements, such as CPU utilization, sampled and tracked over time?** Choose one.

- **a.** Logs
- **b.** Alerts
- **c.** Metrics
- **d.** Traces

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Logs are discrete, timestamped text records of individual events, not continuous numeric trends.
- **b** ❌ Alerts are notifications triggered by rules evaluated against metrics; they are not one of the three observability pillars.
- **c** ✅ Metrics are numeric values sampled at intervals to reveal trends over time, such as CPU or memory utilization.
- **d** ❌ Traces follow a single request as it moves across services; they are not aggregated numeric trends.

**The concept.** Observability rests on three complementary pillars: metrics, logs, and traces. Each answers a different question about a running system.

**Why this is correct.** Metrics are numeric, time-stamped measurements collected at regular intervals and stored as time series. They are ideal for spotting trends, setting thresholds, and driving alerts and autoscaling decisions, but they cannot tell you the exact sequence of events or the path a single request took.

**How to reason it out**

1. An application or node exposes numeric values such as request count or memory bytes used.
2. A collection system samples those values on a schedule and timestamps each sample.
3. The samples accumulate into a time series that can be graphed or queried for trends.

> **Exam tip:** Metrics are the numeric, over-time pillar of observability; logs and traces cover events and request paths respectively.

</details>

📖 Learn this topic: [Observability in Cloud Native: Metrics, Logs, and Traces](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-observability-metrics-logs-traces/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 19

*Cloud Native Architecture*

**Which observability pillar consists of discrete, timestamped records of individual events, such as an error message or a Pod restart notice?** Choose one.

- **a.** Metrics
- **b.** Dashboards
- **c.** Logs
- **d.** Traces

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Metrics are aggregated numeric trends over time, not individual event records.
- **b** ❌ A dashboard is a visualization surface for displaying data, not one of the three observability pillars.
- **c** ✅ Logs are discrete, timestamped text entries that record individual events as they happen, such as an error or a restart.
- **d** ❌ Traces show the path and timing of a single request across services, not individual discrete event records.

**The concept.** Logs capture what happened, one event at a time, with enough detail to reconstruct a sequence of activity after the fact.

**Why this is correct.** Each log line is a discrete record tied to a specific moment in time, unlike the continuous numeric samples that make up metrics or the multi-hop timing data captured by traces.

**How to reason it out**

1. An application or the container runtime emits a line of text describing an event.
2. The event is stamped with a timestamp and often a severity level.
3. The resulting log entry can later be searched, filtered, or correlated with other data.

> **Exam tip:** Logs are the discrete, event-by-event pillar of observability.

</details>

📖 Learn this topic: [Observability in Cloud Native: Metrics, Logs, and Traces](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-observability-metrics-logs-traces/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 20

*Cloud Native Architecture*

**According to the CNCF definition of cloud native, which set of techniques enables systems that are loosely coupled, resilient, manageable, and observable?** Choose one.

- **a.** Virtual machines, monoliths, manual patching, imperative scripts, and shared databases
- **b.** Containers, service meshes, microservices, immutable infrastructure, and declarative APIs
- **c.** Containers, virtual machines, load balancers, firewalls, and CDNs
- **d.** Microservices, service meshes, serverless functions, cron jobs, and message queues

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ These are traditional, pre-cloud-native techniques; the CNCF definition explicitly favors their opposites, such as containers over VMs and immutable infrastructure over manual patching.
- **b** ✅ These are the five techniques the CNCF definition names as the building blocks of loosely coupled, resilient, manageable, and observable cloud native systems.
- **c** ❌ This is a mix of infrastructure components, not the five techniques named in the CNCF's cloud native definition.
- **d** ❌ While some of these are common cloud native patterns, they are not the specific five techniques the CNCF definition names.

**The concept.** The CNCF's definition of cloud native centers on five named techniques that together produce systems resilient to change and easy to observe and manage.

**Why this is correct.** Containers, service meshes, microservices, immutable infrastructure, and declarative APIs are the exact set the CNCF calls out as enabling loosely coupled systems that are resilient, manageable, and observable.

**How to reason it out**

1. The CNCF defines cloud native as an approach to building and running scalable applications.
2. It names containers, service meshes, microservices, immutable infrastructure, and declarative APIs as the enabling techniques.
3. Combined, these techniques produce systems that are loosely coupled, resilient, manageable, and observable.

> **Exam tip:** Memorize the five named CNCF cloud native techniques: containers, service meshes, microservices, immutable infrastructure, declarative APIs.

</details>

📖 Learn this topic: [Cloud Native Principles and the CNCF Ecosystem](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-principles-cncf-ecosystem/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

[← Back to the KCNA study guide](README.md)
