# KCNA Sample Questions with Answers

20 worked practice questions for the **Kubernetes and Cloud Native Associate (KCNA)** exam. Try each one before you open the answer.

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

**kubectl, the kubelet on each node and every controller send their requests to one control plane component, which authenticates, authorizes and validates each request before it is stored. Which component is it?** Choose one.

- **a.** kube-scheduler
- **b.** etcd
- **c.** kube-apiserver
- **d.** kube-controller-manager

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ The scheduler is itself a client of that component: it watches for unscheduled Pods and submits node bindings through it. It does not receive requests from kubectl.
- **b** ❌ etcd stores the objects once they are accepted, but clients never talk to it. Only the API server reads and writes etcd.
- **c** ✅ The kube-apiserver exposes the Kubernetes REST API. kubectl, kubelets and controllers all go through it, and it authenticates, authorizes, validates and persists each request.
- **d** ❌ The controller-manager runs the control loops, which are clients of the API server. It does not front requests from kubectl or kubelets.

**The concept.** The kube-apiserver is the front end of the Kubernetes control plane. Every client - kubectl, the kubelet on each node, the scheduler and the controllers - talks to the cluster only through its REST API.

**Why this is correct.** The stem describes the component that receives requests from every other component and checks them (authentication, authorization, validation) before persisting them. That is the kube-apiserver. etcd is tempting because it is where the data ends up, but nothing except the API server talks to etcd. The scheduler and controller-manager are clients of the API server, not the endpoint other clients call.

**How to reason it out**

1. List who sends the requests: kubectl, kubelets and controllers.
2. Ask which single component all of them talk to.
3. Remember that the scheduler and controllers are clients, and etcd sits behind the API server.
4. Conclude: the kube-apiserver.

> **Exam tip:** Every request in Kubernetes goes through the kube-apiserver; nothing else is a front door.

</details>

📖 Learn this topic: [Kubernetes Core Concepts: Architecture, Pods, Deployments, and Services](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-core-concepts/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 3

*Kubernetes Fundamentals*

**Which Kubernetes component is the only one that reads from and writes to etcd directly?** Choose one.

- **a.** kube-apiserver
- **b.** kubelet
- **c.** kube-proxy
- **d.** kube-controller-manager

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ By design, the kube-apiserver is the only component with a direct connection to etcd. All other components read and write cluster state through the API server.
- **b** ❌ The kubelet reports Pod and node status to the kube-apiserver over the API. It has no direct access to etcd.
- **c** ❌ kube-proxy watches Service and endpoint information via the API server to program network rules. It does not talk to etcd.
- **d** ❌ Controllers watch and update objects through the kube-apiserver. They never open a connection to etcd themselves.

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

**An administrator runs kubectl logs for a container in a Pod that is running on worker node node-3. To which component does kubectl send this request?** Choose one.

- **a.** The etcd datastore that holds the cluster state
- **b.** The container runtime running on worker node node-3
- **c.** The kubelet agent running on worker node node-3
- **d.** The kube-apiserver in the cluster's control plane

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ etcd stores API objects, not container logs, and only kube-apiserver talks to etcd. kubectl never connects to it.
- **b** ❌ The container runtime is driven by the kubelet on the node, never directly by a client tool such as kubectl.
- **c** ❌ Tempting because the logs physically live on node-3, but kubectl has no direct path to a kubelet. The kube-apiserver contacts the kubelet on the client's behalf.
- **d** ✅ Correct. kubectl is a client of the Kubernetes API, so even node-level commands such as logs and exec go to kube-apiserver, which authorizes them and then relays to the kubelet on node-3.

**The concept.** kubectl is a thin client of the Kubernetes API: every command, including logs and exec, becomes an HTTPS request to kube-apiserver.

**Why this is correct.** kube-apiserver is the cluster's single entry point. For kubectl logs it authenticates the caller, checks RBAC (the pods/log subresource) and then fetches the log stream from the kubelet on the target node, proxying it back. The kubelet and the runtime are where the logs come from, which makes them tempting, but neither is reachable from kubectl directly, and etcd holds only API objects.

**How to reason it out**

1. Recall that kubectl only knows the API server address from its kubeconfig context.
2. Note that a node-level command still needs authentication and RBAC, which only the API server performs.
3. The API server then relays to the kubelet on the node, which reads the container's logs from the runtime.

> **Exam tip:** Every kubectl command goes to kube-apiserver; node-level commands like logs and exec are relayed to the kubelet by the API server.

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

**From the Linux kernel's point of view, what is a running container?** Choose one.

- **a.** A guest operating system that boots its own kernel on a hypervisor
- **b.** A unikernel image compiled together with a minimal kernel
- **c.** A chroot directory that a process is confined to by the host
- **d.** An isolated process that runs on the same kernel as the host

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ That describes a virtual machine. A container never boots a kernel of its own; it runs on the host's.
- **b** ❌ A unikernel links the application with its own library kernel and boots like a VM. Containers do not carry a kernel at all.
- **c** ❌ chroot only changes the visible root directory. A container also gets its own PID, network and other namespaces plus cgroup limits, so it is far more than a chroot.
- **d** ✅ Correct. A container is an ordinary process (or group of processes) that the shared host kernel isolates with namespaces and constrains with cgroups.

**The concept.** A container is an isolated process on the host kernel, not a separate machine.

**Why this is correct.** The kernel sees a container as a normal process placed in its own namespaces and cgroups. Nothing in a container boots or carries a kernel, which rules out the VM and unikernel answers; chroot is only one small piece of the isolation a container gets.

**How to reason it out**

1. Ask whether anything in the option boots its own kernel; if so it is a VM-style construct.
2. Recall that a container shares the host kernel.
3. Recall that namespaces and cgroups, not just a changed root directory, make the process a container.
4. Pick the option describing an isolated process on the shared kernel.

> **Exam tip:** To the kernel, a container is just an isolated, constrained process on the shared host kernel.

</details>

📖 Learn this topic: [Containerization: Images, Container Runtimes, CRI and the OCI Explained](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/containerization-images-runtimes-oci/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 7

*Kubernetes Fundamentals*

**Which description matches the job etcd does in Kubernetes?** Choose one.

- **a.** Picks the node on which each newly created Pod will run
- **b.** Stores every API object as consistent key-value data
- **c.** Caches container images close to nodes so Pods start faster
- **d.** Spreads Service traffic across the healthy backend Pods

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Node selection is the kube-scheduler's job. The scheduler records its decision through the API server, which stores it in etcd, but etcd makes no decisions.
- **b** ✅ etcd is the consistent, distributed key-value store behind the API server. Every object you create - Pods, Deployments, Services, Secrets - is persisted there.
- **c** ❌ Images are pulled from a container registry by the container runtime on each node. etcd holds no images.
- **d** ❌ That is the Service data path, implemented by kube-proxy rules on each node. etcd is not in the traffic path.

**The concept.** etcd is the consistent, distributed key-value store that holds the whole cluster state. The API server is the only component that reads and writes it.

**Why this is correct.** etcd is the cluster's single source of truth: every API object is stored there as key-value data, which is why backing up etcd is how you back up a cluster. Placement (the scheduler), traffic distribution (kube-proxy) and image distribution (registries and the runtime) are other components' jobs; etcd only stores the records those jobs produce.

**How to reason it out**

1. Recall that etcd is a datastore, not an active controller.
2. Rule out options that make decisions or move traffic or images.
3. Pick the option that describes persistent storage of API objects.

> **Exam tip:** etcd stores the cluster state; it does not schedule, route or run anything.

</details>

📖 Learn this topic: [Kubernetes Core Concepts: Architecture, Pods, Deployments, and Services](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-core-concepts/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 8

*Kubernetes Fundamentals*

**A developer's workstation has a file at ~/.kube/config that kubectl reads on every command. What does this file store?** Choose one.

- **a.** The default CPU and memory limits applied to containers created by kubectl
- **b.** The desired state of the Deployments and Pods running in each cluster
- **c.** The API server addresses, user credentials and contexts that kubectl uses
- **d.** The Roles and RoleBindings that decide what each user may do in a cluster

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Per-container defaults come from a LimitRange object in a namespace, not from anything on the client.
- **b** ❌ Desired state lives in manifests applied to the cluster and is persisted in etcd, not in the client-side kubeconfig file.
- **c** ✅ Correct. kubeconfig lists clusters (API server URLs and CA data), users (credentials) and contexts that pair them, which is how kubectl knows where to connect and as whom.
- **d** ❌ RBAC objects are API resources stored inside the cluster. kubeconfig carries credentials, but the permissions attached to them are evaluated by the API server.

**The concept.** A kubeconfig file is kubectl's connection profile: clusters, users and the contexts that combine them.

**Why this is correct.** kubectl needs two things before it can send a request: where the API server is and which credentials to present. kubeconfig supplies both, plus named contexts that let one workstation switch between clusters. Everything else in the options - desired state, RBAC grants and default limits - lives inside the cluster as API objects.

**How to reason it out**

1. Ask whether the item is client-side connection information or cluster-side state.
2. Connection information (server URL, CA data, credentials, context) belongs in kubeconfig.
3. Workloads, RBAC objects and LimitRanges are API objects stored in the cluster.

> **Exam tip:** kubeconfig tells kubectl where to connect and as whom; everything about what runs or who is allowed lives in the cluster.

</details>

📖 Learn this topic: [Kubernetes Administration: kubectl, RBAC, Namespaces, and Resource Quotas](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-administration-rbac-kubectl/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 9

*Kubernetes Fundamentals*

**The kube-scheduler decides where a new Pod runs in two phases. Which answer describes those phases in the correct order?** Choose one.

- **a.** Bind the Pod to any available node, then check feasibility and rebind it if the check fails
- **b.** Evict lower-priority Pods from busy nodes, then bind the new Pod to the emptiest node
- **c.** Filter out the nodes that cannot run the Pod, then score the rest and bind it to the best one
- **d.** Score every node in the cluster, then drop each node whose score falls below a set cut-off

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ The scheduler never binds first and checks afterwards. Binding is the final step, written only after a node has passed filtering and won scoring.
- **b** ❌ Preemption is a fallback the scheduler tries only after filtering finds no feasible node for a higher-priority Pod; it is not one of the two normal phases.
- **c** ✅ Correct. Filtering removes infeasible nodes (insufficient requests, unmatched selectors, untolerated taints); scoring ranks the survivors and the Pod is bound to the highest-scoring node.
- **d** ❌ Scoring comes second, and only feasible nodes are scored. A low score never removes a node; only failing a filter (resources, selectors, taints, ports) does.

**The concept.** Each scheduling cycle has two phases: filtering finds the nodes that can run the Pod at all, and scoring ranks those feasible nodes so the scheduler can pick the best one.

**Why this is correct.** Filtering is a pass/fail test applied to every node: does it have enough unrequested CPU and memory for the Pod's requests, do its labels satisfy the nodeSelector and required affinity, does the Pod tolerate its taints? Only nodes that pass are scored, using soft factors such as preferred affinity and resource balance, and the Pod is bound to the winner. Scoring cannot rescue a node that failed a filter, preemption is only a fallback when no node is feasible, and binding is always the last step, never the first.

**How to reason it out**

1. Filtering: drop every node that fails a hard requirement of the Pod.
2. Scoring: rank the remaining feasible nodes by soft preferences and balance.
3. Binding: assign the Pod to the highest-scoring node; the kubelet there starts it.
4. If filtering leaves no node, the Pod stays Pending (and preemption may be attempted for higher-priority Pods).

> **Exam tip:** Filter first (can it run here?), then score (where is it best?), then bind.

</details>

📖 Learn this topic: [Kubernetes Scheduling: Requests, Node Affinity, Taints and Tolerations](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-scheduling-nodes-affinity-taints/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 10

*Container Orchestration*

**Pod A on node 1 opens a TCP connection to Pod B on node 2 using Pod B's IP address. No Service is involved. Under the Kubernetes network model, how does Pod B see this connection?** Choose one.

- **a.** It arrives from Pod A's own IP address, with no address translation along the way
- **b.** It is relayed by kube-proxy on node 2, which rewrites the destination to Pod B's address
- **c.** It arrives with node 1's IP as its source, as Pods send traffic using their node's address
- **d.** It is dropped at node 2, since cross-node Pod traffic has to target a Service's cluster IP

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The model requires every Pod to have its own cluster-wide IP and to reach every other Pod, on any node, without NAT, so Pod B sees Pod A's real address.
- **b** ❌ kube-proxy only handles traffic sent to Service virtual IPs. A connection addressed straight to a Pod IP is routed by the network the CNI plugin set up, not rewritten by kube-proxy.
- **c** ❌ Pods do not borrow their node's address: each Pod has its own IP, and the model requires Pod-to-Pod traffic to keep it. Masquerading to the node IP is the single-host Docker habit, not the Kubernetes model.
- **d** ❌ No Service is needed for Pod-to-Pod traffic. Services add a stable name and virtual IP in front of Pods, but any Pod can reach any other Pod's IP directly, on any node.

**The concept.** Kubernetes defines a flat network: every Pod gets its own IP address, and every Pod can reach every other Pod on any node without network address translation.

**Why this is correct.** Because the model forbids NAT between Pods, the packet reaches Pod B carrying Pod A's own IP as its source. The tempting wrong answers import other mechanisms: hiding behind the node IP is how containers behave on a single Docker host, a Service is an optional stable front door rather than a requirement, and kube-proxy only acts on traffic addressed to a Service's virtual IP.

**How to reason it out**

1. Note that the connection targets a Pod IP directly, not a Service.
2. Recall the model's rules: unique Pod IPs and Pod-to-Pod reachability across nodes without NAT.
3. Eliminate options that add NAT, a mandatory Service or kube-proxy to direct Pod traffic.
4. Conclude Pod B sees Pod A's real IP.

> **Exam tip:** Pod to Pod means real IP to real IP, across nodes, with no NAT in between.

</details>

📖 Learn this topic: [Kubernetes Networking: Services, kube-proxy, CNI, DNS, and Ingress](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-networking-services-cni-ingress/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 11

*Container Orchestration*

**After a new cluster is bootstrapped with kubeadm, every node reports NotReady and newly created Pods never receive an IP address. Which component has most likely not been installed yet?** Choose one.

- **a.** The CoreDNS add-on in the kube-system namespace
- **b.** kube-proxy on each of the worker nodes
- **c.** The kube-scheduler on the control plane node
- **d.** A CNI network plugin such as Calico or Flannel

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ CoreDNS answers name lookups. It runs as ordinary Pods that themselves need Pod networking, so it cannot be what gives Pods their IPs.
- **b** ❌ kube-proxy implements Service virtual IPs. Without it Services break, but Pods still get IPs from the CNI plugin and nodes can become Ready.
- **c** ❌ A missing scheduler leaves Pods Pending and unassigned, but it does not make the nodes themselves report NotReady.
- **d** ✅ The CNI plugin assigns Pod IPs and wires the Pod network. Until one is installed, the kubelet reports the network as not ready, so nodes stay NotReady and Pods get no address.

**The concept.** Kubernetes defines the network model but delegates its implementation to a Container Network Interface (CNI) plugin, which attaches each Pod to the network and assigns its IP.

**Why this is correct.** Both symptoms point to the same gap. The kubelet marks a node NotReady while its network plugin is not ready, and Pod IP assignment is the CNI plugin's job, so a fresh kubeadm cluster stays in this state until a plugin such as Calico, Cilium or Flannel is applied. A missing scheduler would leave Pods Pending without making nodes NotReady; kube-proxy and CoreDNS sit on top of Pod networking rather than providing it.

**How to reason it out**

1. List the two symptoms: nodes NotReady, and Pods without IPs.
2. Ask which component both assigns Pod IPs and gates node readiness.
3. Rule out the scheduler (placement only), kube-proxy (Services only) and CoreDNS (names only).
4. Pick the CNI plugin.

> **Exam tip:** No CNI plugin means no Pod IPs and NotReady nodes: kubeadm leaves installing one to you.

</details>

📖 Learn this topic: [Kubernetes Networking: Services, kube-proxy, CNI, DNS, and Ingress](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-networking-services-cni-ingress/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 12

*Container Orchestration*

**In the 4Cs of Cloud Native Security model, what are the four layers, ordered from outermost to innermost?** Choose one.

- **a.** Cloud, Cluster, Container, Code
- **b.** Cloud, Cluster, Code, Container
- **c.** Code, Container, Cluster, Cloud
- **d.** Cloud, Container, Cluster, Code

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. The infrastructure (Cloud) surrounds Kubernetes (Cluster), which runs workload images and runtimes (Container), which run the application itself (Code).
- **b** ❌ Code and Container are swapped. The application code runs inside the container, so Code is the innermost layer.
- **c** ❌ This is the right set of layers listed from the inside out. The model starts at the outermost layer, the Cloud, and ends with Code at the center.
- **d** ❌ Cluster and Container are swapped. Containers run inside a cluster, so the Cluster layer sits outside the Container layer.

**The concept.** The 4Cs of Cloud Native Security describe four nested layers of defense in depth, from the infrastructure down to the application.

**Why this is correct.** Each layer runs inside the one before it: application Code runs inside a Container, containers run inside a Cluster, and the cluster runs on a Cloud or datacenter. Reading that nesting from the outside in gives Cloud, Cluster, Container, Code. The distractors use the right four words but swap one adjacent pair or reverse the whole list.

**How to reason it out**

1. Recall the four layer names: Cloud, Cluster, Container, Code.
2. Ask what runs inside what: code in a container, a container in a cluster, a cluster on a cloud.
3. List them from the widest scope to the narrowest.

> **Exam tip:** Outside in: Cloud, then Cluster, then Container, then Code.

</details>

📖 Learn this topic: [Kubernetes Security: The 4Cs, RBAC, Secrets, and Pod Security Admission](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-security-4cs-rbac-secrets/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 13

*Container Orchestration*

**A newly created Pod's phase is reported as Pending and stays that way for a few seconds. What does this phase say about the Pod?** Choose one.

- **a.** Its containers have each terminated, and the kubelet will not restart them again.
- **b.** The cluster has accepted it, but at least one container is not yet set up and running.
- **c.** It is bound to a node, and one of its containers is failing a liveness probe check.
- **d.** The node it was placed on has stopped reporting the Pod's current state to the control plane.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ That describes the terminal phases, Succeeded or Failed. A Pending Pod has not got its containers running yet, so nothing has terminated.
- **b** ✅ Pending means the API server accepted the Pod object while scheduling, image pulls or container creation are still under way. A short Pending period is part of every normal start.
- **c** ❌ Probes only run against started containers, so a Pod with a failing liveness probe is in the Running phase; the kubelet restarts the container inside it.
- **d** ❌ Losing contact with the node gives the Unknown phase, not Pending.

**The concept.** Every Pod reports one of five phases: Pending, Running, Succeeded, Failed or Unknown. Pending is the phase before all of a Pod's containers are set up and running.

**Why this is correct.** Pending covers everything between the API server accepting the Pod and its containers running: waiting for the scheduler to bind it to a node, pulling images and creating containers. It is normal for a moment on every start and only signals a problem when it persists. The tempting distractors describe the other phases: all containers terminated is Succeeded or Failed, a failing liveness probe happens to a Running Pod, and a node that stopped reporting yields Unknown.

**How to reason it out**

1. Recall that the phase is a high-level summary of where the Pod is in its lifecycle.
2. Pending means accepted but not all containers running yet: scheduling, image pull or container creation is still in progress.
3. Match each distractor to the phase it really describes: terminated containers are Succeeded/Failed, a liveness failure is Running, lost node contact is Unknown.
4. Treat Pending as a problem only when it persists.

> **Exam tip:** Pending = accepted but not yet running; it is normal briefly and a problem only when it lasts.

</details>

📖 Learn this topic: [Troubleshooting Kubernetes: Pod Status, Events, Logs, and Probes](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-troubleshooting-pods-events-logs/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 14

*Container Orchestration*

**A container in a Pod needs a volume mounted at /cache. Where is that volume itself defined so the kubelet can set it up?** Choose one.

- **a.** As a standalone Volume object created with kubectl apply
- **b.** In the Pod spec's volumes list, mounted through volumeMounts
- **c.** In the kubelet configuration file on each worker node
- **d.** In a VOLUME instruction in the container image's Dockerfile

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ There is no standalone Volume resource in the Kubernetes API. Standalone storage objects are PersistentVolumes, and even those reach a Pod only through a volume entry in its spec.
- **b** ✅ Correct. A volume is declared in the Pod spec's volumes list, and each container that uses it names it in its volumeMounts with a mount path.
- **c** ❌ The kubelet sets volumes up from the Pod specs it is given; its own configuration file does not declare per-Pod volumes.
- **d** ❌ A Dockerfile VOLUME instruction only marks a path in the image. Kubernetes does not turn it into a Pod volume; storage a Pod mounts is declared in the Pod spec.

**The concept.** In Kubernetes a volume is part of the Pod definition: spec.volumes declares each volume and its source, and each container's volumeMounts says where to mount it.

**Why this is correct.** Volumes exist so data can outlive a single container instance, whose own writable filesystem disappears when it is replaced. The Pod spec is where that storage is declared, whether it is an emptyDir, a configMap, a secret or a reference to a PersistentVolumeClaim. There is no separate Volume API object, kubelet configuration does not hold per-Pod volumes, and an image's VOLUME instruction does not create Kubernetes storage.

**How to reason it out**

1. Recall that the Pod spec is the unit the kubelet acts on.
2. Find where storage is declared: spec.volumes names each volume and its source.
3. Find where it is used: each container lists volumeMounts with a mount path.
4. Rule out options that place the definition outside the Pod spec.

> **Exam tip:** Volumes are declared in the Pod spec's volumes list and mounted with each container's volumeMounts.

</details>

📖 Learn this topic: [Kubernetes Storage: Volumes, PersistentVolumes, PVCs, and CSI](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-storage-volumes-pv-pvc-csi/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 15

*Cloud Native Application Delivery*

**A Deployment manifest sets no strategy field. An engineer changes the container image tag and applies the manifest. How does Kubernetes replace the running Pods?** Choose one.

- **a.** It scales a new ReplicaSet up as it scales the old one down
- **b.** It starts a full second copy, then switches traffic at once
- **c.** It sends a small share of traffic to one new Pod first
- **d.** It deletes the old Pods first, then creates the new Pods

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. With no strategy set, a Deployment uses RollingUpdate: it creates a new ReplicaSet for the changed Pod template and shifts replicas over gradually, bounded by maxSurge and maxUnavailable (25% each by default).
- **b** ❌ That describes a blue-green release, a pattern you build yourself (for example by repointing a Service selector). It is not a value of the Deployment strategy field and never happens by default.
- **c** ❌ That describes a canary release, which needs a service mesh or a controller such as Argo Rollouts to hold a traffic split. A plain Deployment has no canary behaviour.
- **d** ❌ That is the Recreate strategy. It only applies when strategy.type is set to Recreate explicitly; it is not what happens when the field is left out.

**The concept.** RollingUpdate is the default Deployment strategy: a changed Pod template produces a new ReplicaSet that replaces the old one gradually.

**Why this is correct.** When strategy is omitted, Kubernetes fills in strategy.type: RollingUpdate with maxSurge and maxUnavailable of 25%. The controller creates a new ReplicaSet and scales it up while scaling the old one down, so the application keeps serving. Recreate must be chosen explicitly, and blue-green and canary are release patterns built on top of Kubernetes rather than behaviours of a plain Deployment.

**How to reason it out**

1. Note that the manifest leaves the strategy field empty, so the default applies.
2. Recall that the default is RollingUpdate and that the only other built-in value is Recreate.
3. Match RollingUpdate to its mechanism: a new ReplicaSet grows while the old one shrinks.
4. Discard the blue-green and canary descriptions, which need extra tooling or manual steps.

> **Exam tip:** No strategy set means RollingUpdate: a new ReplicaSet scales up while the old one scales down.

</details>

📖 Learn this topic: [Cloud Native Application Delivery: GitOps, Helm, and Deployment Strategies](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-application-delivery-gitops-helm/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 16

*Cloud Native Application Delivery*

**A legacy service holds an exclusive lock on a shared data file, so two versions of it must never run at the same time. A short outage during each release is acceptable. Which release approach meets this requirement?** Choose one.

- **a.** RollingUpdate with maxSurge set to 0
- **b.** RollingUpdate with maxUnavailable set to 0
- **c.** Blue-green with two Deployments and a selector switch
- **d.** Deployment strategy type set to Recreate

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ With no surge the controller removes an old Pod before adding a new one, but it still replaces Pods a few at a time, so old and new Pods run side by side for most of the rollout.
- **b** ❌ With maxUnavailable at 0 the controller must start a new Pod before it removes an old one, so old and new versions are guaranteed to overlap, which is exactly what the lock forbids.
- **c** ❌ Blue-green runs the full new environment beside the old one before the Service selector is switched, so both versions hold the file at the same time, which the lock forbids.
- **d** ✅ Correct. Recreate scales the old ReplicaSet to zero and waits for those Pods to terminate before creating any new Pod, so the two versions never coexist; the cost is the downtime the stem accepts.

**The concept.** Recreate is the opt-in Deployment strategy that removes all old Pods before creating new ones, trading availability for a clean cut-over.

**Why this is correct.** Every RollingUpdate variant, whatever its maxSurge and maxUnavailable values, replaces Pods in steps and therefore runs old and new versions together for a while. Only Recreate terminates the whole old ReplicaSet first. The stem accepts a short outage, which is the price Recreate charges. Blue-green also fails: both complete environments run side by side before the traffic switch.

**How to reason it out**

1. Identify the hard constraint: versions must never overlap.
2. Recall that RollingUpdate always overlaps versions during the rollout; maxSurge and maxUnavailable only change the pace.
3. Pick the one strategy that stops all old Pods before starting new ones.
4. Confirm the accepted outage matches the downtime Recreate causes.

> **Exam tip:** If two versions must never run together and downtime is acceptable, use Recreate.

</details>

📖 Learn this topic: [Cloud Native Application Delivery: GitOps, Helm, and Deployment Strategies](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-application-delivery-gitops-helm/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 17

*Cloud Native Application Delivery*

**During a rolling update, kubectl get pods lists Pods from both the old and the new ReplicaSet running side by side. Which statement explains this?** Choose one.

- **a.** The old ReplicaSet shrinks only as new Pods become Ready and count as available
- **b.** The old ReplicaSet keeps its Pods until revisionHistoryLimit old revisions are stored
- **c.** The old Pods stay until the Service selector is switched over to the new Pods
- **d.** The old ReplicaSet is removed only after progressDeadlineSeconds has fully elapsed

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. The Deployment controller scales the new ReplicaSet up in steps and scales the old one down only as new Pods become available, so both run together mid-update.
- **b** ❌ revisionHistoryLimit only caps how many scaled-down old ReplicaSets are retained for rollback. It has no say in when old Pods are removed during an update.
- **c** ❌ That describes a blue/green cut-over. In a rolling update the Service selector matches both versions, and the controller, not a selector change, retires old Pods.
- **d** ❌ progressDeadlineSeconds is a no-progress timeout that sets a condition. A healthy update replaces old Pods long before it, and the deadline never deletes anything.

**The concept.** A rolling update is gated on readiness: the old version shrinks only as the new version becomes available.

**Why this is correct.** The controller creates a new ReplicaSet, adds Pods within maxSurge, and removes old Pods within maxUnavailable only as new Pods pass readiness. Seeing both versions running is the normal shape of an update in progress. revisionHistoryLimit and progressDeadlineSeconds are real fields but govern rollback history and stall reporting, and a selector switch is the blue/green pattern.

**How to reason it out**

1. Recall that a Deployment update creates a second ReplicaSet.
2. Recall that old Pods are removed only as new Pods become available.
3. Rule out fields that govern history retention or stall reporting.
4. Conclude that two ReplicaSets with running Pods is expected mid-update.

> **Exam tip:** Mid-rollout, two ReplicaSets with running Pods is normal: old Pods leave only as new ones become available.

</details>

📖 Learn this topic: [Debugging Application Delivery: Stuck Rollouts, Failed Releases, and Rollbacks](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-debugging-deployments-rollouts/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 18

*Cloud Native Architecture*

**An SRE wants a dashboard of each service's request rate and CPU use over the past week, plus an alert when the rate crosses a threshold. Which observability pillar provides this data?** Choose one.

- **a.** Log entries
- **b.** Kubernetes Events
- **c.** Metrics
- **d.** Trace spans

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Log entries record individual events in detail. Counting them could approximate a rate, but they are costly to aggregate and are not the natural source for week-long numeric trends.
- **b** ❌ Kubernetes Events report object state changes such as scheduling or restarts; they are short-lived and carry no CPU or request-rate series.
- **c** ✅ Correct. Metrics are numeric samples stored as time series, cheap to aggregate over long windows and the usual input for dashboards and threshold alerts.
- **d** ❌ Trace spans follow single requests across services to show where time went; they do not provide aggregated rates and utilization over a week.

**The concept.** Observability data falls into three pillars: metrics, logs and traces, each answering a different question.

**Why this is correct.** Metrics are numeric measurements sampled over time and stored as time series. Because they are just numbers with labels, they are cheap to keep for long periods, easy to aggregate and the natural source for trend dashboards and threshold alerts. Logs carry detail about single events, traces show one request's path, and Kubernetes Events record object state changes rather than numeric trends.

**How to reason it out**

1. Notice the need: numeric values (rate, CPU) over a long window.
2. Notice the second need: a threshold alert.
3. Match numeric trends and thresholds to the metrics pillar.

> **Exam tip:** Trends and thresholds across many requests come from metrics.

</details>

📖 Learn this topic: [Observability in Cloud Native: Metrics, Logs, and Traces](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-observability-metrics-logs-traces/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 19

*Cloud Native Architecture*

**A payment Pod returned a 500 error at 14:03. The developer needs the exact error message and stack trace the application printed at that moment. Which observability data should they look at?** Choose one.

- **a.** Events
- **b.** Metrics
- **c.** Logs
- **d.** Traces

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Kubernetes Events describe changes to objects, such as a Pod being scheduled or a container restarting; they do not contain what the application printed.
- **b** ❌ Metrics would show the error rate rising, but they are aggregated numbers and do not keep the text of an individual error.
- **c** ✅ Correct. Logs are timestamped records of discrete events and hold the detail of a specific moment, such as an exception message and stack trace.
- **d** ❌ A trace shows which services the request touched and how long each took, which can locate the failing hop, but it is not where the application's printed stack trace lives.

**The concept.** Logs capture the detail of individual events; metrics and traces summarize or connect them.

**Why this is correct.** Logs are timestamped records of discrete events, often text or structured JSON, and they carry the full detail of one moment, such as the message and stack trace of an exception. Metrics only count the errors, traces show the request's path and timing, and Kubernetes Events record object lifecycle changes made by Kubernetes, not output from the application.

**How to reason it out**

1. Notice the need: the exact text the application printed.
2. Rule out aggregated numbers (metrics) and request timelines (traces).
3. Rule out Kubernetes Events, which come from the control plane, not the application.
4. Choose logs.

> **Exam tip:** The exact detail of one event, such as an error message, lives in logs.

</details>

📖 Learn this topic: [Observability in Cloud Native: Metrics, Logs, and Traces](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-observability-metrics-logs-traces/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

## Question 20

*Cloud Native Architecture*

**The CNCF definition of cloud native lists technologies and architectures that cloud native systems typically combine. Which of these is NOT on that list?** Choose one.

- **a.** Service meshes
- **b.** GitOps workflows
- **c.** Immutable infrastructure
- **d.** Declarative APIs

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Service meshes are on the list the definition gives, alongside containers, multi-tenancy, microservices, immutable infrastructure, serverless and declarative APIs.
- **b** ✅ Correct. GitOps is a popular cloud native delivery practice, but the CNCF definition does not list it.
- **c** ❌ Immutable infrastructure is named in the definition: components are replaced with new versions rather than changed in place.
- **d** ❌ Declarative APIs are named in the definition: you state the desired outcome and the system reconciles toward it.

**The concept.** The CNCF definition (v1.1) lists containers, service meshes, multi-tenancy, microservices, immutable infrastructure, serverless and declarative APIs.

**Why this is correct.** Version 1.1 of the definition lists containers, service meshes, multi-tenancy, microservices, immutable infrastructure, serverless and declarative APIs, and describes loosely coupled systems that are secure, resilient, manageable, sustainable and observable. GitOps builds on declarative APIs and is widely used in cloud native delivery, which is what makes it tempting, but the definition does not name it. The same trap applies to message queues and CI/CD pipelines.

**How to reason it out**

1. Recall the techniques the CNCF definition lists.
2. Check each option against that list.
3. Remember that popular practices built on top of those techniques, such as GitOps, are not on the list.
4. Pick the option that is missing from the definition.

> **Exam tip:** CNCF definition: containers, service meshes, multi-tenancy, microservices, immutable infrastructure, serverless, declarative APIs. GitOps is not listed.

</details>

📖 Learn this topic: [Cloud Native Principles and the CNCF Ecosystem](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-principles-cncf-ecosystem/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

---

[← Back to the KCNA study guide](README.md)
