# KCNA Study Guide: Kubernetes and Cloud Native Associate (KCNA)

A free, open study guide for the **Kubernetes and Cloud Native Associate (KCNA) (KCNA)** exam: revision notes for every domain, side-by-side comparisons of commonly confused services, a glossary, 20 worked sample questions, and the official syllabus as a checklist with a full free lesson for every topic.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide), where you can read every lesson free, [practice with explained questions](https://www.savemycert.com/practice/kubernetes-cloud-native-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide) and [take timed mock exams](https://www.savemycert.com/mocks/kubernetes-cloud-native-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide).

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [What is in this repo](#what-is-in-this-repo)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Kubernetes Fundamentals](#domain-1-kubernetes-fundamentals)
  - [Domain 2: Container Orchestration](#domain-2-container-orchestration)
  - [Domain 3: Cloud Native Application Delivery](#domain-3-cloud-native-application-delivery)
  - [Domain 4: Cloud Native Architecture](#domain-4-cloud-native-architecture)
- [How to study for KCNA](#how-to-study-for-kcna)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | KCNA |
| Level | Foundational |
| Questions | ~60 |
| Time limit | 90 min |
| Passing score | 75% |
| Format | Multiple choice |
| Exam fee | $250 |
| Valid for | 2 years |

Exam details change. Always confirm them in the official [KCNA certification page and curriculum](https://training.linuxfoundation.org/certification/kubernetes-cloud-native-associate/) from The Linux Foundation.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Kubernetes Fundamentals](#domain-1-kubernetes-fundamentals) | 44% | 4 |
| 2 | [Container Orchestration](#domain-2-container-orchestration) | 28% | 4 |
| 3 | [Cloud Native Application Delivery](#domain-3-cloud-native-application-delivery) | 16% | 2 |
| 4 | [Cloud Native Architecture](#domain-4-cloud-native-architecture) | 12% | 3 |

That is 4 domains and 13 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

## What is in this repo

| File | What it gives you |
|---|---|
| [Domain 1 notes](notes/domain-1-kubernetes-fundamentals.md) | Kubernetes Fundamentals: condensed revision notes per topic |
| [Domain 2 notes](notes/domain-2-container-orchestration.md) | Container Orchestration: condensed revision notes per topic |
| [Domain 3 notes](notes/domain-3-cloud-native-application-delivery.md) | Cloud Native Application Delivery: condensed revision notes per topic |
| [Domain 4 notes](notes/domain-4-cloud-native-architecture.md) | Cloud Native Architecture: condensed revision notes per topic |
| [Commonly confused services](comparisons.md) | Side-by-side tables of the services questions set against each other |
| [Glossary](glossary.md) | Every in-scope term and service in one sentence |
| [Sample questions](sample-questions.md) | 20 worked questions with answers and reasoning |
| [Exam-day guide](exam-day-guide.md) | Booking, testing options, scoring, results and retakes |

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the complete, free lesson.

### Domain 1: Kubernetes Fundamentals

**Weight: 44%.** The Kubernetes object model, cluster administration, scheduling, and containerization. Official weighting 44%.

📝 Revision notes: [Domain 1: Kubernetes Fundamentals](notes/domain-1-kubernetes-fundamentals.md)

- [ ] **Kubernetes Core Concepts**
  <br>The Kubernetes architecture and object model: control plane vs worker nodes, the API server and etcd, controllers and desired-state reconciliation, and the core resources (Pods, ReplicaSets, Deployments, Services, namespaces) with declarative configuration.
  - 📖 Lesson: [Kubernetes Core Concepts: Architecture, Pods, Deployments, and Services](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-core-concepts/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)
  - Must know: A Pod is the smallest deployable unit; its containers share one network namespace (one IP) and can share volumes.
  - Must know: The kube-apiserver is the front door: kubectl, the kubelet, and all controllers talk to the cluster only through it.
- [ ] **Administration**
  <br>Managing a Kubernetes cluster: kubectl and the API, the cluster components (kube-apiserver, kube-scheduler, kube-controller-manager, kubelet, kube-proxy), role-based access control (RBAC) basics, namespaces, and resource quotas.
  - 📖 Lesson: [Kubernetes Administration: kubectl, RBAC, Namespaces, and Resource Quotas](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-administration-rbac-kubectl/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)
  - Must know: Every kubectl command is an HTTPS request to the kube-apiserver; kubectl never talks to nodes or etcd directly.
  - Must know: kubectl apply is declarative and idempotent; create, run, scale, and expose are imperative one-off commands with no file as source of truth.
- [ ] **Scheduling**
  <br>How the scheduler places Pods onto nodes: resource requests and limits, node selectors, affinity and anti-affinity, taints and tolerations, and scheduling constraints.
  - 📖 Lesson: [Kubernetes Scheduling: Requests, Node Affinity, Taints and Tolerations](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-scheduling-nodes-affinity-taints/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)
  - Must know: The kube-scheduler works in two phases: filter out infeasible nodes, then score the feasible ones and bind the Pod to the winner.
  - Must know: Requests drive scheduling and reserve capacity; limits are enforced at runtime and play no part in placement.
- [ ] **Containerization**
  <br>Container fundamentals underpinning Kubernetes: images and registries, container runtimes and the Container Runtime Interface (CRI), Open Container Initiative (OCI) standards, and building and running containers.
  - 📖 Lesson: [Containerization: Images, Container Runtimes, CRI and the OCI Explained](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/containerization-images-runtimes-oci/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)
  - Must know: A container is an isolated process on a shared host kernel: namespaces control what it sees, cgroups control what it uses.
  - Must know: Containers virtualize the operating system; VMs virtualize the hardware and each carry their own guest kernel.

### Domain 2: Container Orchestration

**Weight: 28%.** Networking, security, troubleshooting, and storage for orchestrated workloads. Official weighting 28%.

📝 Revision notes: [Domain 2: Container Orchestration](notes/domain-2-container-orchestration.md)

- [ ] **Networking**
  <br>The Kubernetes networking model: Pod-to-Pod networking, Services and kube-proxy, cluster DNS, the Container Network Interface (CNI), Ingress, and network policies.
  - 📖 Lesson: [Kubernetes Networking: Services, kube-proxy, CNI, DNS, and Ingress](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-networking-services-cni-ingress/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)
  - Must know: Every Pod gets its own IP address, and Pods communicate across nodes without NAT; that flat model is implemented by the CNI plugin, not by Kubernetes itself.
  - Must know: A Service provides a stable virtual IP and DNS name in front of ephemeral Pods, selected by labels and tracked through EndpointSlices.
- [ ] **Security**
  <br>Cloud-native and Kubernetes security basics: the 4Cs of cloud-native security, RBAC and service accounts, Secrets, and the container, network, and policy security surface.
  - 📖 Lesson: [Kubernetes Security: The 4Cs, RBAC, Secrets, and Pod Security Admission](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-security-4cs-rbac-secrets/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)
  - Must know: The 4Cs are Cloud, Cluster, Container, Code: nested layers of defense in depth, where each inner layer depends on the security of the layers outside it.
  - Must know: RBAC is additive and allow-only: Roles and ClusterRoles grant verbs on resources, bindings attach them to subjects, and anything not granted is denied.
- [ ] **Troubleshooting**
  <br>Diagnosing workloads and clusters: reading Pod status and events, kubectl logs / describe / exec, and identifying common failure modes across Pods, Services, and nodes.
  - 📖 Lesson: [Troubleshooting Kubernetes: Pod Status, Events, Logs, and Probes](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-troubleshooting-pods-events-logs/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)
  - Must know: The five Pod phases are Pending, Running, Succeeded, Failed, and Unknown; the STATUS column of kubectl get pods shows more specific reasons like CrashLoopBackOff.
  - Must know: ImagePullBackOff means the image cannot be pulled (bad name, tag, or credentials); CrashLoopBackOff means the image ran but the container keeps exiting.
- [ ] **Storage**
  <br>Kubernetes storage: Volumes, PersistentVolumes and PersistentVolumeClaims, StorageClasses and dynamic provisioning, and the Container Storage Interface (CSI).
  - 📖 Lesson: [Kubernetes Storage: Volumes, PersistentVolumes, PVCs, and CSI](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-storage-volumes-pv-pvc-csi/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)
  - Must know: A Volume is declared in the Pod spec and (for ephemeral types like emptyDir) lives and dies with the Pod; emptyDir survives container restarts but not Pod deletion.
  - Must know: PersistentVolumes are the cluster-scoped supply of storage; PersistentVolumeClaims are namespaced requests that bind to them one-to-one, and Pods reference the claim, never the PV.

### Domain 3: Cloud Native Application Delivery

**Weight: 16%.** Delivering and debugging applications on cloud-native platforms. Official weighting 16%.

📝 Revision notes: [Domain 3: Cloud Native Application Delivery](notes/domain-3-cloud-native-application-delivery.md)

- [ ] **Application Delivery**
  <br>Delivering applications on Kubernetes: deployment strategies and rollouts, GitOps and CI/CD fundamentals, package management with Helm, and the application definition and image-build landscape.
  - 📖 Lesson: [Cloud Native Application Delivery: GitOps, Helm, and Deployment Strategies](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-application-delivery-gitops-helm/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)
  - Must know: RollingUpdate is the default Deployment strategy; Recreate stops all old Pods first and causes downtime
  - Must know: Blue-green and canary are patterns, not strategy field values; canary traffic splitting typically needs a service mesh or Argo Rollouts
- [ ] **Debugging**
  <br>Debugging application delivery: inspecting Deployments and rollouts, diagnosing failed releases, and using observability signals during delivery.
  - 📖 Lesson: [Debugging Application Delivery: Stuck Rollouts, Failed Releases, and Rollbacks](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-debugging-deployments-rollouts/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)
  - Must know: A rolling update only progresses as new Pods pass readiness probes; a bad release stalls while the old ReplicaSet keeps serving
  - Must know: kubectl rollout status hangs on a stuck rollout; kubectl get replicasets shows the telltale two-ReplicaSet picture

### Domain 4: Cloud Native Architecture

**Weight: 12%.** Observability, cloud-native principles and the CNCF ecosystem, and community collaboration. Official weighting 12%.

📝 Revision notes: [Domain 4: Cloud Native Architecture](notes/domain-4-cloud-native-architecture.md)

- [ ] **Observability**
  <br>Observability pillars — metrics, logs, and traces; Prometheus and the observability tooling landscape; and cost and performance monitoring.
  - 📖 Lesson: [Observability in Cloud Native: Metrics, Logs, and Traces](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-observability-metrics-logs-traces/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)
  - Must know: Metrics measure trends over time, logs record discrete events, traces follow one request across services.
  - Must know: Prometheus pulls metrics by scraping HTTP endpoints and stores them as labeled time series queried with PromQL.
- [ ] **Cloud Native Ecosystem and Principles**
  <br>Cloud-native principles (autoscaling, serverless, microservices, immutability, declarative APIs) and the CNCF project and ecosystem landscape.
  - 📖 Lesson: [Cloud Native Principles and the CNCF Ecosystem](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-principles-cncf-ecosystem/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)
  - Must know: The CNCF definition names five techniques: containers, service meshes, microservices, immutable infrastructure, and declarative APIs.
  - Must know: Cloud native systems aim to be loosely coupled, resilient, manageable, and observable, with change driven by automation.
- [ ] **Cloud Native Community and Collaboration**
  <br>How the cloud-native community works: CNCF project maturity levels (Sandbox, Incubating, Graduated), governance, open-source collaboration, and the roles and personas in the ecosystem.
  - 📖 Lesson: [CNCF Community, Project Maturity Levels, and Open Source Governance](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cncf-community-project-maturity-governance/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)
  - Must know: The CNCF is a project of the Linux Foundation and a vendor-neutral home for cloud native open source; Kubernetes was its first hosted project.
  - Must know: CNCF projects have exactly three maturity levels, in order: Sandbox, Incubating, Graduated.

## How to study for KCNA

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. Every lesson is free on the [KCNA revision notes](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide).
2. **Practice straight after reading.** Answer [KCNA practice questions](https://www.savemycert.com/practice/kubernetes-cloud-native-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [KCNA mock exam](https://www.savemycert.com/mocks/kubernetes-cloud-native-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)** under the real time limit. Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [KCNA cheat sheet](https://www.savemycert.com/cheat-sheet/kubernetes-cloud-native-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked KCNA questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [KCNA certification page and curriculum](https://training.linuxfoundation.org/certification/kubernetes-cloud-native-associate/): the official source (The Linux Foundation)
- [KCNA certification overview](https://www.savemycert.com/certifications/kubernetes-cloud-native-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)
- [KCNA revision notes](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide): every lesson, free to read
- [KCNA practice questions](https://www.savemycert.com/practice/kubernetes-cloud-native-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide): with an explanation on every option
- [KCNA mock exams](https://www.savemycert.com/mocks/kubernetes-cloud-native-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide): full-length and timed
- [KCNA cheat sheet](https://www.savemycert.com/cheat-sheet/kubernetes-cloud-native-associate/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by The Linux Foundation. Kubernetes and Cloud Native Associate (KCNA) and KCNA are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
