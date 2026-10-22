# Domain 3: Cloud Native Application Delivery (16%)

How new versions reach a cluster and what to do when one does not arrive cleanly. Expect name-the-pattern questions (rolling, recreate, blue-green, canary, GitOps, Helm, Kustomize) and stuck-rollout scenarios that ask for the next command.

## Application Delivery

- **Pipeline shape:** build (Dockerfile or buildpack → OCI image) → push (registry, specific tag such as `shop/web:1.4.2`) → deploy (apply manifests; controllers reconcile).
- **Two delivery questions:** who applies the manifests (pipeline pushes or in-cluster agent pulls), and how they are produced (hand-written, Helm templates, Kustomize patches).
- **Built-in Deployment strategies (only two):**

| Strategy                | Behavior                                                                | Downtime | Knobs                                           |
| ----------------------- | ----------------------------------------------------------------------- | -------- | ----------------------------------------------- |
| RollingUpdate (default) | New ReplicaSet grows while old shrinks; new Pods must be ready to count | None     | `maxSurge`, `maxUnavailable` (both default 25%) |
| Recreate                | Kill all old Pods, then start new ones                                  | Yes      | None; use when two versions must never overlap  |

- **Rollout commands:** `kubectl rollout status|history|undo|pause|resume deployment/web`. Rollback is quick because the previous ReplicaSet still exists at zero replicas.
- **Patterns built on top (not `strategy` values):**

| Pattern    | How                                                                                   | Rollback                    | Cost                      | Cue                                   |
| ---------- | ------------------------------------------------------------------------------------- | --------------------------- | ------------------------- | ------------------------------------- |
| Blue-green | Full second environment; switch all traffic at once (e.g. repoint a Service selector) | Switch back                 | Double capacity briefly   | "two environments", "instant cutover" |
| Canary     | Small traffic share (say 5%) on the new version, raised as metrics stay healthy       | Send traffic back to stable | Traffic-splitting tooling | "small percentage of users"           |

- **Canary needs weighted routing** a plain Service can't do: a service mesh (Istio, Linkerd) or Argo Rollouts, which can also run metric analysis and abort automatically.
- **CI vs CD:** CI turns a commit into a tested, scanned, pushed image. CD deploys it (to production automatically = continuous deployment; with approval = continuous delivery).
- **Push model:** the pipeline (Jenkins, GitHub Actions, GitLab CI, Tekton) holds cluster credentials and runs `kubectl apply` or `helm upgrade`. Weaknesses: credentials outside the cluster, drift from manual `kubectl edit` goes unnoticed, and the deployed state must be reconstructed from pipeline logs. Tekton runs pipeline steps as Pods and is a Continuous Delivery Foundation project.
- **GitOps principles:** declarative; versioned and immutable in Git; pulled automatically; continuously reconciled.
- **GitOps in practice:** ship by merging a PR that bumps the tag; roll back with `git revert`; Git history is the audit log; manual edits show up as drift and can be reverted automatically.

|                 | Push (pipeline CD)    | Pull (GitOps)             |
| --------------- | --------------------- | ------------------------- |
| Applies changes | External job          | Controller in the cluster |
| Credentials     | In CI system          | Stay in cluster           |
| Drift           | Missed until next run | Detected continuously     |
| Rollback        | Rerun an old pipeline | `git revert`              |
| Audit           | Pipeline logs         | Commit history            |

- **GitOps tools:** Argo CD (web UI with per-app sync status) and Flux (controllers configured through custom resources). Both are graduated CNCF projects and can render plain YAML, Helm, or Kustomize.
- **Helm (graduated CNCF), the package manager:**
  - Chart = `Chart.yaml` (metadata) + `values.yaml` (defaults) + `templates/` (Go templates such as `{{ .Values.replicaCount }}`).
  - Values = configuration fed into templates; one chart, many environments.
  - Release = one installed instance of a chart; install the same chart twice under two names and you get two releases.
  - Every install, upgrade, or rollback records a numbered revision.

```bash
helm install web ./web-chart -f values-prod.yaml
helm upgrade web ./web-chart --set image.tag=1.4.3
helm rollback web 2
helm uninstall web
```

- Third-party charts come from chart repositories and hubs such as Artifact Hub.
- **Kustomize:** no templates. A base of valid YAML plus per-environment overlays in `kustomization.yaml`. Built into kubectl: `kubectl apply -k overlays/prod`.

```yaml
# overlays/prod/kustomization.yaml
resources: ['../../base']
images:
  - { name: acme/cart, newTag: '2.3.0' }
replicas:
  - { name: cart, count: 4 }
```

- **Choosing:** Helm to package, version, distribute, or consume third-party software. Kustomize to vary manifests you own without a template language. They combine (Kustomize can post-process Helm output).
- **Cloud Native Buildpacks** (CNCF) build OCI images from source without a Dockerfile.

📖 Full lesson: [Cloud Native Application Delivery: GitOps, Helm, and Deployment Strategies](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-application-delivery-gitops-helm/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

## Debugging

- **Different question from Pod troubleshooting:** did the new version arrive, and is it serving?
- **Rolling updates are gated on readiness.** If new Pods never become Ready, the rollout stalls and the old ReplicaSet keeps serving. Usually a stuck rollout, not an outage.
- **Watch it:** `kubectl rollout status deployment/web` never returns on a stall. `kubectl get deployment` shows UP-TO-DATE stuck low while AVAILABLE reflects old Pods. `kubectl get replicasets` shows two ReplicaSets, old mostly full and new small and unready: the signature of a stalled update.
- **Deployment conditions:**

| Condition   | Asks                            | Notes                                                                                                       |
| ----------- | ------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Available   | Is enough capacity serving now? | Desired minus `maxUnavailable` must be ready                                                                |
| Progressing | Is the rollout moving or done?  | False with reason `ProgressDeadlineExceeded` after `progressDeadlineSeconds` (default 600) without progress |

- **Trap:** ProgressDeadlineExceeded is only a status. Kubernetes does not roll back, delete the new ReplicaSet, or stop retrying. Available=True with Progressing=False = app up, rollout failed.
- **Why the new Pods aren't Ready:**

| New Pods show                   | Likely cause                                                | Confirm with          |
| ------------------------------- | ----------------------------------------------------------- | --------------------- |
| ImagePullBackOff / ErrImagePull | Tag typo, image never pushed, registry auth                 | `describe pod` Events |
| Running, 0/1 Ready              | Readiness probe failing (port, path, dependency)            | `describe pod`, logs  |
| Pending                         | Requests don't fit; `maxSurge` needs extra room mid-rollout | Scheduler events      |
| CrashLoopBackOff                | New version dies on start                                   | `logs --previous`     |
| CreateContainerConfigError      | Referenced ConfigMap or Secret missing                      | `describe pod` Events |

- **Rollback:** `kubectl rollout history deployment/web` (add `--revision=N` for detail), `kubectl rollout undo deployment/web` (previous) or `--to-revision=N`. A rollback is itself a rolling update and gets a new revision number.
- **`revisionHistoryLimit`** defaults to 10 retained ReplicaSets; 0 makes undo impossible. The CHANGE-CAUSE column fills only if the `kubernetes.io/change-cause` annotation is set.
- **Match remedy to cause:** undo won't fix missing capacity or a missing Secret.
- **Worked cue:** one new Pod in ImagePullBackOff, three old Pods Running and Ready, users unaffected → fix the tag and reapply (fix forward) or `rollout undo`.
- **Helm release debugging:** `helm status <release>`, `helm history <release>`, `helm rollback <release> <revision>`.
  - Revision states: deployed, superseded, failed, pending-upgrade (interrupted run; blocks further upgrades until resolved, usually by rollback).
  - Rollback adds a new revision rather than erasing history.
  - `helm upgrade --wait` waits for resources to be ready before reporting success; `--atomic` rolls back automatically on failure or timeout.
  - **Trap:** without waiting, Helm can report a successful upgrade while the Deployment underneath is stuck. Helm applied manifests; Kubernetes couldn't realize them.
- **After it "succeeds":** compare error rate, latency, and traffic against the pre-deploy baseline. A step change aligned with the deploy time is the classic bad-release signal even when probes pass. Metrics say something regressed; logs from new Pods (`kubectl logs deployment/web`) say what. Mixed old/new output mid-rollout is expected.
- **Probe quality matters:** a readiness check that touches real dependencies blocks more bad releases than one that always returns 200.

📖 Full lesson: [Debugging Application Delivery: Stuck Rollouts, Failed Releases, and Rollbacks](https://www.savemycert.com/revision/kubernetes-cloud-native-associate/cloud-native-debugging-deployments-rollouts/?utm_source=github&utm_medium=readme&utm_campaign=kcna-study-guide)

[← Back to the study guide](../README.md)
