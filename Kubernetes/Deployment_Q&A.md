# Kubernetes Deployment: Interview Q&A

A revision guide covering concept questions, hands-on questions and scenario-based troubleshooting for Kubernetes Deployments.

## Table of Contents

1. [Quick Revision Cheat Sheet](#1-quick-revision-cheat-sheet)
2. [Basic Questions](#2-basic-questions)
3. [Intermediate Questions](#3-intermediate-questions)
4. [Advanced Questions](#4-advanced-questions)
5. [Scenario-Based Questions](#5-scenario-based-questions)
6. [Commands Cheat Sheet](#6-commands-cheat-sheet)
7. [Reference Manifest](#7-reference-manifest)
8. [Common Mistakes to Avoid in Interviews](#8-common-mistakes-to-avoid-in-interviews)

---

## 1. Quick Revision Cheat Sheet

| Item | Value / Fact |
|---|---|
| API version | `apps/v1` |
| Hierarchy | Deployment -> ReplicaSet -> Pods |
| Default strategy | RollingUpdate |
| Default `maxSurge` / `maxUnavailable` | 25% / 25% |
| Default `revisionHistoryLimit` | 10 |
| Default `progressDeadlineSeconds` | 600 seconds |
| Default `minReadySeconds` | 0 |
| Default `terminationGracePeriodSeconds` | 30 seconds |
| What triggers a rollout | Any change to `spec.template` (image, env, resources, probes, labels) |
| What does NOT trigger a rollout | Changing `replicas` (scaling) |
| Selector | Immutable after creation in `apps/v1` |
| Deployment conditions | `Available`, `Progressing`, `ReplicaFailure` |
| Best for | Stateless applications |

---

## 2. Basic Questions

### Q1. What is a Deployment in Kubernetes?

A Deployment is a controller that manages stateless applications declaratively. You define the desired state (image, replica count, update strategy) and the Deployment controller makes the cluster match it. It creates a ReplicaSet, which creates and maintains the Pods. It provides self-healing, scaling, rolling updates and rollbacks.

### Q2. Why use a Deployment instead of a bare Pod?

A bare Pod is not self-healing: if it crashes permanently or its node fails, it is gone. A Deployment keeps the desired number of replicas running, replaces failed Pods, and supports zero-downtime updates, rollbacks and scaling.

### Q3. What is the relationship between Deployment, ReplicaSet and Pod?

- The **Deployment** defines the desired state and manages updates.
- The **ReplicaSet** ensures the specified number of identical Pods is running.
- The **Pods** run the containers.

On an update, the Deployment creates a new ReplicaSet and scales it up while scaling the old one down. Old ReplicaSets stay at 0 replicas so rollback is possible.

### Q4. What is the difference between a Deployment and a ReplicaSet?

A ReplicaSet only maintains N running Pods. It has no rolling update or rollback logic. A Deployment wraps a ReplicaSet and adds update strategies, revision history and rollback. In practice you almost never create a ReplicaSet directly.

### Q5. What is a stateless application, and why do Deployments suit it?

A stateless application keeps no per-instance data between requests. State lives externally (database, Redis, object storage). Any Pod can serve any request, so Pods are interchangeable and can be killed, recreated or scaled freely, which is exactly how a Deployment treats them.

### Q6. How does a Deployment know which Pods belong to it?

Through `spec.selector.matchLabels`, which must match `spec.template.metadata.labels`. If they do not match, the API server rejects the Deployment.

### Q7. What does `kubectl apply -f deployment.yaml` do?

`apply` creates the resource if it does not exist, or updates it to match the file if it does. `-f` is short for `--filename` and tells kubectl where to read the definition from (a file, a directory, a URL, or `-` for stdin). `apply` is declarative; `create` is imperative and fails if the object already exists.

### Q8. How do you scale a Deployment?

- Manual: `kubectl scale deployment web --replicas=5`
- Declarative: change `spec.replicas` and `kubectl apply`
- Automatic: a Horizontal Pod Autoscaler (HPA)

### Q9. Deployment vs StatefulSet vs DaemonSet?

| | Deployment | StatefulSet | DaemonSet |
|---|---|---|---|
| Use for | Stateless apps | Stateful apps (databases, Kafka) | One Pod per node (log agents, monitoring) |
| Pod identity | Random names, interchangeable | Stable names (`app-0`, `app-1`) | One per node |
| Storage | Shared or none | Per-Pod persistent volume | Usually host paths |
| Startup order | Parallel | Ordered | Per node |

---

## 3. Intermediate Questions

### Q10. What deployment strategies does Kubernetes support natively?

Two:

1. **RollingUpdate** (default): replaces Pods gradually, no downtime.
2. **Recreate**: terminates all old Pods, then creates new ones. This causes downtime but guarantees two versions never run together.

### Q11. Explain `maxSurge` and `maxUnavailable`.

- `maxSurge`: how many Pods above the desired count may exist during the update (absolute number or percentage).
- `maxUnavailable`: how many Pods below the desired count may be unavailable during the update.

Percentages are rounded: surge rounds up, unavailable rounds down. Both default to 25%. They cannot both be 0.

| Goal | Setting |
|---|---|
| Zero downtime, slower | `maxSurge: 1`, `maxUnavailable: 0` |
| Faster, some capacity loss | `maxSurge: 0`, `maxUnavailable: 1` |
| Fastest | High values for both |

### Q12. When would you choose Recreate over RollingUpdate?

When the old and new versions cannot run at the same time: for example a breaking database schema change, an app that needs exclusive access to a volume or license, or a singleton worker that must not run twice. You accept downtime in exchange for consistency.

### Q13. What triggers a new rollout?

Any change to the Pod template (`spec.template`): image, environment variables, resource requests and limits, probes, labels or annotations. Changing `replicas` does not trigger a rollout. The ReplicaSet name contains a `pod-template-hash` derived from the template.

### Q14. How do you roll back a Deployment?

```bash
kubectl rollout history deployment/web
kubectl rollout undo deployment/web                  # previous revision
kubectl rollout undo deployment/web --to-revision=2  # specific revision
```

Rollback works because old ReplicaSets are retained, up to `revisionHistoryLimit`. In a GitOps setup, revert the commit instead so Git remains the source of truth.

### Q15. What is `revisionHistoryLimit`?

The number of old ReplicaSets kept for rollback. Default is 10. Setting it to 0 removes the ability to roll back.

### Q16. What is `progressDeadlineSeconds`?

The time (default 600 seconds) the controller waits for a rollout to make progress before marking the Deployment as `Progressing=False` with reason `ProgressDeadlineExceeded`. Kubernetes does not roll back automatically; it only reports the failure.

### Q17. What is `minReadySeconds`?

The minimum time a newly created Pod must be ready, without crashing, before it counts as available. It slows the rollout slightly but protects against Pods that pass readiness and then fail soon after.

### Q18. Why are readiness probes critical for rolling updates?

The rollout only proceeds once new Pods become Ready. Without a readiness probe, a Pod is considered ready as soon as the container starts, so traffic can reach an app that is still booting, and a broken release can roll out across all replicas.

### Q19. Difference between liveness, readiness and startup probes?

| Probe | Question | On failure |
|---|---|---|
| Liveness | Is the app alive? | Container is restarted |
| Readiness | Can it take traffic? | Pod removed from Service endpoints, not restarted |
| Startup | Has it finished starting? | Disables other probes until it passes; container restarted if it never does |

### Q20. How do you pause and resume a rollout, and why?

```bash
kubectl rollout pause deployment/web
kubectl set image deployment/web web=nginx:1.28
kubectl set resources deployment/web -c web --limits=memory=256Mi
kubectl rollout resume deployment/web
```

Pausing lets you batch several changes into a single rollout instead of triggering one per change.

### Q21. How do you restart all Pods of a Deployment without changing anything?

```bash
kubectl rollout restart deployment/web
```

It adds a restart annotation to the Pod template, triggering a normal rolling update.

### Q22. What are resource requests and limits?

- **Requests**: guaranteed amount, used by the scheduler to place the Pod.
- **Limits**: the maximum allowed. Exceeding the CPU limit causes throttling; exceeding the memory limit causes an `OOMKilled` restart.

QoS classes: **Guaranteed** (requests = limits), **Burstable**, **BestEffort** (none set, evicted first).

### Q23. How do you expose a Deployment?

Create a Service whose selector matches the Pod labels. ClusterIP for internal access, NodePort or LoadBalancer for external. For HTTP routing by host or path, add an Ingress.

---

## 4. Advanced Questions

### Q24. Walk me through what happens internally during a rolling update.

1. You change the Pod template and apply it.
2. The Deployment controller creates a new ReplicaSet with the new template hash.
3. It scales the new ReplicaSet up and the old one down in steps, respecting `maxSurge` and `maxUnavailable`.
4. Each new Pod must become Ready (and satisfy `minReadySeconds`) before the next old Pod is removed.
5. When done, the old ReplicaSet is at 0 replicas but kept for rollback.

### Q25. How do you implement blue/green and canary in Kubernetes?

Neither is a built-in strategy type.

**Blue/green**: run two Deployments (`app-blue`, `app-green`) with different version labels. A Service selects one version. After validating green, switch the Service selector. Rollback is switching it back.

**Canary**:
- Simple: two Deployments sharing a common label behind one Service; replica ratio (for example 9:1) approximates traffic split.
- Precise: ingress controller canary annotations, a service mesh (Istio, Linkerd) with weighted routing, or Argo Rollouts / Flagger with automated metric analysis and rollback.

### Q26. How do you achieve true zero-downtime deployments?

- RollingUpdate with `maxUnavailable: 0`
- Correct readiness probes
- At least 2 replicas, spread across nodes (topology spread or anti-affinity)
- A PodDisruptionBudget for node drains and upgrades
- Graceful shutdown: handle SIGTERM, add a `preStop` hook (for example a short sleep so endpoints update first), and set `terminationGracePeriodSeconds` long enough for in-flight requests

### Q27. What is a PodDisruptionBudget (PDB) and how does it relate to Deployments?

A PDB limits how many Pods of an application can be voluntarily disrupted at once (node drain, cluster upgrade). Example: `minAvailable: 2`. It does not protect against involuntary failures such as node crashes, and it is separate from the rolling update settings.

### Q28. Why do some requests fail during a rolling update even with readiness probes?

Pod termination and endpoint removal happen in parallel. A terminating Pod may still receive traffic for a short time because kube-proxy or the load balancer has not yet updated. Fixes: a `preStop` sleep (5 to 10 seconds), proper SIGTERM handling that drains connections, and adequate `terminationGracePeriodSeconds`.

### Q29. Can you change a Deployment's selector?

No. In `apps/v1` the selector is immutable after creation. You must delete and recreate the Deployment (or create a new one and migrate traffic). Choose labels carefully upfront, and avoid putting version-specific labels in the selector.

### Q30. How do HPA and the `replicas` field interact?

If an HPA manages a Deployment, do not hard-code `replicas` in the manifest you apply repeatedly (especially in GitOps), because each apply resets the count and fights the HPA. Remove the field or let the HPA own it.

### Q31. How do you make a Deployment pick up ConfigMap or Secret changes?

- Env vars from ConfigMaps or Secrets are read at Pod start: run `kubectl rollout restart`.
- Volume-mounted ConfigMaps update eventually, but the app must reload the files.
- Automate: put a hash of the config in a Pod template annotation so any config change triggers a rollout (Helm's `checksum/config` pattern), or use a tool like Reloader.

### Q32. How do you control where Deployment Pods run?

`nodeSelector`, node affinity, Pod affinity and anti-affinity, taints and tolerations, and `topologySpreadConstraints` to spread replicas across nodes or zones.

### Q33. Why avoid the `latest` image tag?

It is not reproducible, rollbacks become ambiguous, and changing what `latest` points to does not change the Pod template, so no rollout happens. Use immutable version tags (or digests) so each release is a distinct template and rollback is meaningful.

### Q34. What are Deployment status conditions?

- `Available`: minimum availability is met.
- `Progressing`: a rollout is in progress or completed successfully; becomes False with `ProgressDeadlineExceeded` if stuck.
- `ReplicaFailure`: Pods could not be created (quota, admission errors).

---

## 5. Scenario-Based Questions

### Scenario 1: Rollout is stuck

**Situation:** You ran `kubectl set image` and `kubectl rollout status` has been waiting for several minutes.

**Answer:**

```bash
kubectl rollout status deployment/web
kubectl describe deployment web          # check Conditions and Events
kubectl get rs                            # new ReplicaSet scaled but not ready?
kubectl get pods                          # look at the new Pods' status
kubectl describe pod <new-pod>            # events: pull errors, scheduling, probes
kubectl logs <new-pod> --previous         # if it is restarting
```

Common causes:

| Symptom | Likely cause |
|---|---|
| `ImagePullBackOff` / `ErrImagePull` | Wrong image name or tag, missing imagePullSecret, registry unreachable |
| `CrashLoopBackOff` | App crashes at startup: bad config, missing env var, failed dependency |
| Running but not Ready | Readiness probe failing (wrong path or port, slow startup) |
| `Pending` | Insufficient CPU or memory, node selector or taint mismatch, unbound PVC |
| `CreateContainerConfigError` | Missing ConfigMap or Secret reference |

Remediation: fix the cause, or `kubectl rollout undo deployment/web` to restore service first and investigate afterwards. Old Pods keep serving during a stuck rolling update, which is why users are usually unaffected.

### Scenario 2: Bad release reached production

**Situation:** A new version causes a spike in 5xx errors.

**Answer:**
1. **Restore service first**: `kubectl rollout undo deployment/<name>` (or revert the Git commit in a GitOps flow).
2. Confirm with `kubectl rollout status` and check error rates and dashboards.
3. Investigate after recovery: logs, diffs between revisions (`kubectl rollout history --revision=N`), and metrics.
4. Prevent recurrence: stronger readiness probes, canary releases with automated analysis (Argo Rollouts, Flagger), smoke tests in CI, and staged rollouts.

### Scenario 3: Users see errors during every deployment

**Situation:** The Deployment uses RollingUpdate, but there are brief 502 or 503 errors on each release.

**Answer:** Likely causes and fixes:
- No readiness probe, or a weak one: add a proper readiness probe so traffic only reaches ready Pods.
- Terminating Pods still receiving traffic: add a `preStop` hook (`sleep 10`) and handle SIGTERM so the app drains connections.
- `terminationGracePeriodSeconds` too short for long requests: increase it.
- Capacity dips during the update: set `maxUnavailable: 0` and `maxSurge: 1` (or higher).
- Add a PodDisruptionBudget and run at least 2 to 3 replicas.

### Scenario 4: Pods are OOMKilled

**Situation:** Pods keep restarting with `OOMKilled` (exit code 137).

**Answer:**
- Confirm: `kubectl describe pod <pod>` shows `Last State: Terminated, Reason: OOMKilled`.
- Check actual usage with `kubectl top pod` or Prometheus and Grafana.
- Possible causes: memory limit too low, memory leak, or JVM heap exceeding the container limit.
- Fixes: raise the memory limit and request based on real usage, fix the leak, set JVM options to respect container limits (for example `-XX:MaxRAMPercentage`), then roll out the change.
- Remember CPU over the limit is throttled, but memory over the limit gets the container killed.

### Scenario 5: ConfigMap changed but the app still uses old values

**Situation:** You updated a ConfigMap, but the running app behaves as before.

**Answer:**
- If config is consumed via env vars, values are fixed at Pod start. Run `kubectl rollout restart deployment/<name>`.
- If mounted as a volume, files refresh eventually (not instantly), and the app must re-read them.
- Long-term fix: add a checksum annotation of the config to the Pod template so changes trigger a rollout automatically (Helm), or use a reloader controller.
- Alternative: version the ConfigMap name (`web-config-v2`) and reference the new name in the Deployment so the template changes.

### Scenario 6: HPA is not scaling the Deployment

**Situation:** CPU is high but replicas stay the same.

**Answer:**
- `kubectl get hpa` and `kubectl describe hpa`: look for `unable to get metrics` or `<unknown>` targets.
- Is Metrics Server installed and working? (`kubectl top pods`)
- Do the containers define **CPU requests**? Utilization is calculated against requests; without them the HPA cannot compute a percentage.
- Is `maxReplicas` already reached, or are new Pods stuck `Pending` because the cluster is out of capacity (check Cluster Autoscaler)?
- Does a manifest in Git or CI keep resetting `replicas`?

### Scenario 7: Pods stuck in Pending

**Situation:** New replicas stay `Pending`.

**Answer:**
- `kubectl describe pod <pod>` and read the Events section.
- `Insufficient cpu/memory`: reduce requests, add nodes, or enable the Cluster Autoscaler.
- `node(s) didn't match node selector / had taints`: check `nodeSelector`, affinity and tolerations.
- `unbound PersistentVolumeClaim`: check the PVC, StorageClass and provisioner.
- Namespace `ResourceQuota` exceeded: check `kubectl describe quota`.
- Look at `ReplicaFailure` in the Deployment conditions if Pods are not even being created.

### Scenario 8: Plan a zero-downtime upgrade for a critical API

**Answer:**
- At least 3 replicas spread across nodes or zones (`topologySpreadConstraints`).
- RollingUpdate with `maxUnavailable: 0`, `maxSurge: 1`.
- Readiness probe reflecting real readiness (dependencies reachable, cache warmed), plus a startup probe for slow starters.
- `minReadySeconds` for extra safety.
- `preStop` sleep plus graceful SIGTERM handling and a sufficient grace period.
- PodDisruptionBudget (`minAvailable: 2`).
- For high risk: canary with traffic weighting and automated rollback on error-rate or latency regressions.
- Backward-compatible database migrations (expand, migrate, contract), because old and new versions run together during the rollout.

### Scenario 9: Implement a canary release with plain Kubernetes

**Answer:** Run two Deployments with a shared label, behind one Service that selects only the shared label:

```yaml
# stable: 9 replicas, labels: app=web, track=stable
# canary: 1 replica,  labels: app=web, track=canary
# Service selector: app=web   (matches both)
```

Roughly 10% of traffic goes to the canary. Monitor errors and latency, then scale the canary up and the stable down, or delete the canary to abort. Limitation: the split is only approximate and depends on replica counts, so for precise percentages use an ingress controller, Istio, or Argo Rollouts.

### Scenario 10: Blue/green cutover

**Answer:**
1. Deploy `web-green` (new version) alongside `web-blue` (live). The Service still points to blue.
2. Test green directly (a separate test Service or port-forward) and run smoke tests.
3. Switch the Service selector from `version: blue` to `version: green`:
   ```bash
   kubectl patch service web -p '{"spec":{"selector":{"app":"web","version":"green"}}}'
   ```
4. Keep blue for a while for instant rollback (switch the selector back), then delete it.

Trade-off: needs double the resources during the switch, and database compatibility must be handled.

### Scenario 11: "I changed the selector and apply fails"

**Situation:** `kubectl apply` returns `field is immutable` for `spec.selector`.

**Answer:** The selector cannot be changed on an existing Deployment. Delete and recreate it (`kubectl delete deployment web`, then apply), accepting a brief outage, or avoid downtime by creating a new Deployment with the new selector, shifting the Service to it, and deleting the old one. Also make sure the template labels still match the new selector.

### Scenario 12: Node drain during business hours

**Situation:** The ops team needs to drain a node for maintenance.

**Answer:**
- `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data` evicts Pods, and the ReplicaSet recreates them on other nodes.
- A PodDisruptionBudget ensures enough replicas remain available throughout, and the drain waits if evicting would violate it.
- Run multiple replicas spread across nodes so no node holds all of one app's Pods.
- Ensure the remaining nodes have spare capacity.

### Scenario 13: Someone accidentally deleted the Deployment

**Answer:**
- Pods and ReplicaSets are deleted with it (cascading delete), causing an outage.
- Recover by re-applying the manifest from Git (`kubectl apply -f`). This is why manifests belong in version control.
- Prevent recurrence with RBAC (restrict delete permissions), GitOps tools (Argo CD or Flux) that self-heal drift, and admission policies for protection.

### Scenario 14: Rollout succeeded but the app is broken

**Situation:** All Pods are Ready, but users report errors.

**Answer:** Kubernetes only knows what probes tell it. If the readiness probe checks something shallow (for example `/` returning 200 while the database connection is broken), the rollout will "succeed". Fix by making the readiness endpoint check critical dependencies, adding post-deployment smoke tests, using canary analysis on real metrics, and rolling back immediately with `kubectl rollout undo`.

### Scenario 15: Rotating a database password

**Answer:**
- Update the Secret (or the external secret manager, with External Secrets Operator syncing it).
- Pods using it via env vars need a restart: `kubectl rollout restart deployment/<name>`; the rolling update keeps the app available.
- If mounted as a volume, the files update eventually, but the app must reload them.
- For zero-risk rotation, support two valid credentials during the transition (add new, roll out, then revoke old).

---

## 6. Commands Cheat Sheet

```bash
# Create / update
kubectl apply -f deployment.yaml
kubectl create deployment web --image=nginx:1.27 --replicas=3

# Inspect
kubectl get deployments
kubectl get deploy,rs,pods -l app=web
kubectl describe deployment web
kubectl get deployment web -o yaml

# Update
kubectl set image deployment/web web=nginx:1.28
kubectl set resources deployment/web -c web --requests=cpu=100m,memory=128Mi
kubectl edit deployment web

# Rollout management
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout history deployment/web --revision=2
kubectl rollout undo deployment/web
kubectl rollout undo deployment/web --to-revision=2
kubectl rollout pause deployment/web
kubectl rollout resume deployment/web
kubectl rollout restart deployment/web

# Scale
kubectl scale deployment web --replicas=5
kubectl autoscale deployment web --min=2 --max=10 --cpu-percent=70

# Debug
kubectl get pods -o wide
kubectl describe pod <pod>
kubectl logs <pod>
kubectl logs <pod> --previous
kubectl exec -it <pod> -- sh
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl top pods

# Delete
kubectl delete -f deployment.yaml
kubectl delete deployment web
```

---

## 7. Reference Manifest

A production-style Deployment with a rolling update strategy, probes, resources, config and graceful shutdown:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app: web
spec:
  replicas: 3
  revisionHistoryLimit: 5
  progressDeadlineSeconds: 600
  minReadySeconds: 10
  selector:
    matchLabels:
      app: web
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: web
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: web
          image: nginx:1.27
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 250m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 256Mi
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 15
            periodSeconds: 20
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 10"]
          envFrom:
            - configMapRef:
                name: web-config
---
apiVersion: v1
kind: Service
metadata:
  name: web-svc
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: web
```

---

## 8. Common Mistakes to Avoid in Interviews

- Saying blue/green or canary are built-in Deployment strategies. They are patterns you implement, or get from tools like Argo Rollouts and Flagger.
- Saying Kubernetes rolls back automatically on a failed rollout. It only marks the Deployment as failed after `progressDeadlineSeconds`; the rollback is manual or done by tooling.
- Saying a Deployment manages Pods directly. It manages ReplicaSets, which manage Pods.
- Forgetting that scaling does not create a new revision, but any Pod template change does.
- Forgetting that the selector is immutable.
- Saying Secrets are encrypted. By default they are only base64-encoded.
- Saying readiness probes restart containers. That is liveness; readiness only removes the Pod from Service endpoints.
- Using the `latest` tag in examples.

---

## Study Tip

For each answer, structure your reply as: **definition -> how it works -> a real example or command -> a caveat or best practice**. For scenario questions, follow: **observe -> diagnose -> fix -> prevent**.
