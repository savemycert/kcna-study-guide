# Domain 2: Container Orchestration (28%)

Networking, security, troubleshooting, and storage for running workloads. Most questions are ownership matches: which component does this job, which setting blocks this risk, which status means this failure, which storage object plays this role.

## Networking

- **The network model (rules, not an implementation):** every Pod gets its own cluster-wide IP; any Pod reaches any Pod, across nodes, with no NAT; node agents reach local Pods. No port mapping between Pods, unlike `docker run -p`.
- **Same Pod = same network namespace.** Containers share the IP and use `localhost`, so two of them cannot bind the same port.
- **Pod IPs change** on every replacement. Never hard-code them; that is why Services exist.
- **CNI plugin** implements the model: attaches each Pod to the network, assigns its IP from the Pod range, and connects nodes. No working CNI → nodes stay NotReady and Pods get no IPs.

| Plugin  | Known for                                 | NetworkPolicy                           |
| ------- | ----------------------------------------- | --------------------------------------- |
| Flannel | Simple overlay, basic connectivity        | Not enforced by Flannel alone           |
| Calico  | Routed networking                         | Enforced, with extended policy features |
| Cilium  | eBPF-based networking and flow visibility | Enforced                                |

- **Service** = stable ClusterIP + DNS name for Pods matched by a label selector. Ready matching Pods become endpoints, tracked in EndpointSlices.

```yaml
kind: Service
metadata: { name: orders }
spec:
  selector: { app: orders }
  ports:
    - port: 80 # what clients call
      targetPort: 8080 # what the container listens on
```

- **kube-proxy** (every node) watches Services and EndpointSlices and programs kernel rules (iptables by default) that rewrite ClusterIP traffic to a real Pod IP. It does not assign IPs or answer DNS.
- **Service types:**

| Type                         | Reachable from                           | Mechanism                                         | Scenario cue                                |
| ---------------------------- | ---------------------------------------- | ------------------------------------------------- | ------------------------------------------- |
| ClusterIP (default)          | Inside cluster                           | Virtual IP                                        | "internal service-to-service"               |
| NodePort                     | Any node IP, port 30000–32767 by default | Same port opened on every node                    | "quick external access, dev/test"           |
| LoadBalancer                 | One external IP                          | Cloud provider provisions a load balancer         | "expose publicly on a cloud"                |
| Headless (`clusterIP: None`) | In cluster                               | DNS returns individual Pod IPs, no load balancing | "StatefulSet", "address a specific replica" |
| ExternalName                 | In cluster                               | DNS CNAME to an outside hostname                  | "internal alias for an external service"    |

- **Nesting:** LoadBalancer includes NodePort includes ClusterIP. On bare metal with no provider integration, a LoadBalancer Service stays pending.
- **CoreDNS** runs as a Deployment in `kube-system` behind a Service usually named `kube-dns`. `orders.shop.svc.cluster.local`; short name `orders` inside `shop`, `orders.shop` from elsewhere. Its only job is name resolution.
- **Ingress** = layer 7 rules (host, path, TLS termination) that route to Services. One entry point, many apps.
- **Trap:** an Ingress object with no Ingress controller does nothing. Controllers include Traefik, HAProxy, and cloud-provider controllers. Gateway API is the more expressive successor.

|                 | Service                       | Ingress            |
| --------------- | ----------------------------- | ------------------ |
| Layer           | 4 (TCP/UDP)                   | 7 (HTTP/HTTPS)     |
| Routes by       | Port                          | Hostname and path  |
| TLS termination | No                            | Yes                |
| Extra component | None (kube-proxy is built in) | Ingress controller |

- **NetworkPolicy:** namespaced, selects Pods via `podSelector`, lists allowed ingress/egress peers (Pod selectors, namespace selectors, IP blocks).
- **Default-allow until selected.** Once any policy selects a Pod, traffic in the covered direction is denied unless some policy allows it. Policies add up; there are no deny rules. `podSelector: {}` selects the whole namespace, which is how a baseline deny is written.

```yaml
kind: NetworkPolicy
metadata: { name: deny-all-inbound, namespace: shop }
spec:
  podSelector: {}
  policyTypes: ['Ingress']
```

- **Enforcement lives in the CNI plugin.** A plugin without policy support silently ignores these objects.
- **Ownership summary:** CNI = Pod IPs and routes; Service = stable address; kube-proxy = node rules; CoreDNS = names; Ingress controller = L7 proxy; NetworkPolicy = allow-list, inert without a capable CNI.

📖 Full lesson: [Kubernetes Networking: Services, kube-proxy, CNI, DNS, and Ingress](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-networking-services-cni-ingress/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

## Security

- **4Cs, outer to inner: Cloud → Cluster → Container → Code.** An inner layer cannot be more secure than the layers around it. The model is defense in depth.

| Layer     | Example controls                                                                        |
| --------- | --------------------------------------------------------------------------------------- |
| Cloud     | Cloud IAM, network perimeter, locking down control plane hosts                          |
| Cluster   | RBAC, Pod Security Admission, NetworkPolicy, Secret encryption at rest, etcd protection |
| Container | Image scanning, minimal bases, non-root, dropped capabilities                           |
| Code      | Dependency scanning, static analysis, TLS between services, input validation            |

- **Request path:** authentication → authorization (RBAC) → admission control → stored in etcd.
- **RBAC least privilege:** narrowest verbs, resources, and scope. A CI job that updates Deployments in one namespace needs a Role there, not a ClusterRoleBinding to `cluster-admin`.
- **ServiceAccounts** are Pod identities. Every namespace has a `default` one. Apps that never call the API → `automountServiceAccountToken: false`. Apps that do → a dedicated ServiceAccount bound to a minimal Role.
- **Secrets are base64-encoded, not encrypted, by default** and sit in etcd readable to anyone who can read the object. Protect them with an EncryptionConfiguration on the API server (often backed by a cloud KMS), RBAC limits on `get`/`list`, and minimal mounting. External managers such as HashiCorp Vault also appear.
- **Volume vs env delivery:** mounted Secret files pick up changes; env vars are fixed at container start and leak more easily into logs. Prefer volumes for sensitive values.
- **PodSecurityPolicy was removed in 1.25.** Replacement: **Pod Security Admission (PSA)**, a built-in admission controller applying the Pod Security Standards via namespace labels.

| Standard   | Allows                                                            | Fit                                 |
| ---------- | ----------------------------------------------------------------- | ----------------------------------- |
| Privileged | Anything                                                          | Trusted infra agents (CNI, storage) |
| Baseline   | Blocks known escalations (privileged containers, host namespaces) | Typical apps                        |
| Restricted | Requires hardening (non-root, dropped capabilities, and more)     | Sensitive workloads                 |

- **PSA modes:** `enforce` (reject), `audit` (log), `warn` (warn the client, still admit). Example label: `pod-security.kubernetes.io/enforce: restricted`.
- **securityContext hardening** (Pod-level defaults, container-level overrides):

| Field                                 | Blocks                                                     |
| ------------------------------------- | ---------------------------------------------------------- |
| `runAsNonRoot: true`                  | Running the process as root                                |
| `allowPrivilegeEscalation: false`     | Gaining privileges beyond the parent (e.g. setuid)         |
| `readOnlyRootFilesystem: true`        | Writing tools or altering binaries in the image filesystem |
| `capabilities.drop: [ALL]`            | Kernel capabilities the app does not need                  |
| `seccompProfile.type: RuntimeDefault` | Unneeded system calls                                      |

- **NetworkPolicy as a control:** stops lateral movement. Default-deny plus narrow frontend→api and api→db rules means a compromised frontend has no route to the database. Cluster layer.
- **Admission control:** after authorization, admission controllers may mutate or reject objects. Webhooks let policy engines such as OPA Gatekeeper and Kyverno enforce custom rules (trusted registries only, limits required).
- **Supply chain:** scan images for CVEs (Trivy); sign and verify images (Sigstore cosign, verified at admission); keep an SBOM so you can find which images contain a newly vulnerable library; use minimal bases and trusted registries.

📖 Full lesson: [Kubernetes Security: The 4Cs, RBAC, Secrets, and Pod Security Admission](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-security-4cs-rbac-secrets/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

## Troubleshooting

- **Four-command ladder:** `get` (what state?) → `describe` (why? read Events) → `logs` (what did the app say?) → `exec` (what does it look like inside?).

| Symptom                   | Start with                                          |
| ------------------------- | --------------------------------------------------- |
| Pending                   | `kubectl describe pod` (FailedScheduling)           |
| CrashLoopBackOff          | `kubectl logs <pod> --previous`                     |
| ImagePullBackOff          | `kubectl describe pod` (pull errors)                |
| Running but misbehaving   | `kubectl logs`, then `kubectl exec -it <pod> -- sh` |
| Service returns nothing   | `kubectl describe service`, `kubectl get endpoints` |
| Many failures on one node | `kubectl get nodes`, `kubectl describe node`        |

- **Five Pod phases:** Pending, Running, Succeeded, Failed, Unknown (node stopped reporting).
- **Trap:** the STATUS column is not the phase. CrashLoopBackOff shows on a Pod whose phase is Running; ImagePullBackOff and ContainerCreating show during Pending. A crashing long-running server restarts inside a Running Pod rather than moving to Failed.
- **Pending is normal briefly;** it matters only when it lasts.

| Reason                          | Image pulled? | Started?           | Cause and where to look                              |
| ------------------------------- | ------------- | ------------------ | ---------------------------------------------------- |
| ErrImagePull → ImagePullBackOff | No            | No                 | Bad name/tag or missing registry credentials; Events |
| ErrImageNeverPull               | Not allowed   | No                 | Pull policy Never and image not on the node          |
| ContainerCreating (stuck)       | n/a           | No                 | Often a volume that won't mount; FailedMount event   |
| CrashLoopBackOff                | Yes           | Yes, keeps exiting | Bad config, missing dependency; `logs --previous`    |
| OOMKilled                       | Yes           | Killed             | Exceeded memory limit, typically exit code 137       |

- **Event reasons:** FailedScheduling, FailedMount, Unhealthy (probe failure), Killing (restart after liveness failures), pull BackOff. Events are namespaced and short-lived (roughly an hour by default). `kubectl get events` lists them per namespace.
- **Log flags:** `-c` picks a container in multi-container Pods; `--previous` reads the crashed instance; `-f` follows; `-l app=x` spans Pods. Apps should log to stdout/stderr.
- **exec limits:** needs a running container; minimal images may have no shell.
- **Probes:**

| Probe     | Question                 | On failure                                               |
| --------- | ------------------------ | -------------------------------------------------------- |
| Liveness  | Is it stuck?             | Container restarted                                      |
| Readiness | Can it take traffic now? | Removed from Service endpoints, no restart               |
| Startup   | Done booting?            | Holds off the other two; restart only if it never passes |

- Probe mechanisms: HTTP GET, TCP connect, exec command, gRPC. A rising restart count with liveness failures can mean the probe itself is too aggressive.
- **Service with no endpoints:** selector doesn't match Pod labels (typo, label changed in a new revision) or matching Pods aren't ready. Endpoints exist but connections refused → `targetPort` mismatch.
- **NotReady node:** kubelet stopped reporting (machine down, kubelet dead, network cut). Its Pods may show Unknown and are replaced elsewhere after a timeout. Conditions: MemoryPressure, DiskPressure, PIDPressure; pressure can trigger evictions. `kubectl top nodes|pods` needs metrics-server.

📖 Full lesson: [Troubleshooting Kubernetes: Pod Status, Events, Logs, and Probes](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-troubleshooting-pods-events-logs/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

## Storage

- **Why:** a container's writable layer is gone on restart; Pod-scoped storage is gone when the Pod goes.
- **Ephemeral volumes:**

| Volume    | Backed by           | Use                                               | Caveat                                             |
| --------- | ------------------- | ------------------------------------------------- | -------------------------------------------------- |
| emptyDir  | Node disk or memory | Scratch; sharing files between a Pod's containers | Deleted with the Pod (survives container restarts) |
| configMap | ConfigMap           | Config files                                      | Read-only                                          |
| secret    | Secret              | Credentials and certs as files                    | Read-only                                          |
| hostPath  | Node filesystem     | Node agents reading host paths                    | Ties Pod to a node; security risk                  |

- **PV vs PVC:** PersistentVolume = supply (cluster-scoped, real storage, static or dynamic). PersistentVolumeClaim = demand (namespaced request by size, access mode, class). Binding is one-to-one. **Pods reference the claim, never the PV.**

```yaml
volumes:
  - name: data
    persistentVolumeClaim:
      claimName: pg-data
```

- **Access modes (exactly four):** RWO ReadWriteOnce (read-write, one **node**), ROX ReadOnlyMany, RWX ReadWriteMany (many nodes; NFS-style file storage), RWOP ReadWriteOncePod (one **Pod** cluster-wide; CSI only).
- **Trap:** RWO does not mean one Pod. Several Pods on the same node can share it.
- A PV can list several modes but mounts with one at a time; a claim only binds to a PV that supports its requested mode.
- **Reclaim policies:** Retain = PV and data kept, status Released, admin cleans up manually. Delete = PV and backing disk removed; usual for dynamically provisioned volumes. Recycle = deprecated.
- **PV status:** Available → Bound → Released.
- **StorageClass** = provisioner + parameters + reclaim policy. PVC names a class → provisioner creates the disk, wraps it in a PV, binds it. A default class serves PVCs that name none; an empty class name opts out of dynamic provisioning.
- **`volumeBindingMode: WaitForFirstConsumer`** delays creation until a Pod uses the claim, so the disk lands in the Pod's zone. Default is `Immediate`.
- **CSI** replaced in-tree volume plugins: vendors ship drivers out of tree (provisioner names like `ebs.csi.aws.com`). Newer features such as RWOP arrive through CSI. Remember the trio: CRI = runtimes, CNI = networking, CSI = storage.
- **StatefulSet `volumeClaimTemplates`:** one PVC per replica (`data-db-0`, `data-db-1`), permanently paired with that Pod. A rescheduled `db-1` remounts its own claim. Scale-down keeps PVCs by default.

📖 Full lesson: [Kubernetes Storage: Volumes, PersistentVolumes, PVCs, and CSI](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/kubernetes-storage-volumes-pv-pvc-csi/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

[← Back to the study guide](../README.md)
