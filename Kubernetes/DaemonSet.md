# Kubernetes DaemonSet – Complete Notes

## 1. What is a DaemonSet?

A DaemonSet is a Kubernetes workload resource that ensures a copy of a specific Pod runs on every eligible node in a cluster.

Whenever a new eligible node joins the cluster, the DaemonSet automatically creates a Pod on that node.

When a node is removed, the Pod associated with that node is no longer needed.

**Simple example:** If a cluster has 3 eligible worker nodes, a DaemonSet normally maintains 3 Pods, one on each node.

### Important points
- Runs one Pod per eligible node.
- Automatically handles new nodes.
- No `replicas` field is required.
- Used mainly for node-level services.
- Supports update strategies.
- Can run on control-plane nodes if scheduling rules allow it.

---

## 2. Why Do We Use DaemonSet?

DaemonSets are used when we need to run a particular service on every eligible node.

### Common use cases

| Use case | Examples |
|---|---|
| Logging | Fluent Bit, Fluentd, Filebeat |
| Monitoring | Prometheus Node Exporter |
| Networking | Calico, CNI plugins |
| Storage | CSI node plugins |
| Security | Node-level security agents |

### Real-world example

Suppose a Kubernetes cluster has 5 worker nodes.

We want to collect logs from every node.

Instead of manually deploying a logging Pod on each node, we create a DaemonSet.

Kubernetes automatically runs one logging agent Pod on every eligible node.

---

## 3. How Does a DaemonSet Work Internally?

A DaemonSet works through Kubernetes control-plane components.

### Important components

1. **API Server:** Receives and validates the DaemonSet configuration.
2. **etcd:** Stores the cluster's desired state.
3. **DaemonSet Controller:** Watches DaemonSets and ensures the required Pod exists on every eligible node.
4. **Scheduler:** Normally schedules Pods onto suitable nodes.
5. **Kubelet:** Runs the containers on its node.

### Working process

1. User creates a DaemonSet YAML file.
2. The request goes to the API Server.
3. The desired state is stored in etcd.
4. DaemonSet Controller identifies eligible nodes.
5. Kubernetes creates a Pod for each eligible node.
6. Pods are scheduled and started on their respective nodes.
7. When a new eligible node joins, the controller creates another Pod.

**Important:** DaemonSet Controller manages the desired Pod placement. In modern Kubernetes, the scheduler normally schedules DaemonSet Pods using node affinity added by the controller.

### Reconciliation loop

The DaemonSet Controller continuously compares:

- Desired state: Pods that should run on eligible nodes.
- Actual state: Pods currently running on those nodes.

If there is a difference, it takes action to make the actual state match the desired state.

---

## 4. DaemonSet Architecture

Main components involved:

- API Server
- etcd
- kube-controller-manager (DaemonSet Controller)
- kube-scheduler
- kubelet
- Worker Nodes
- DaemonSet Pods

### Architecture flow

User → API Server → etcd → DaemonSet Controller → Scheduler → Kubelet → Pod

The controller ensures that the required Pod exists on every eligible node.

---

## 5. DaemonSet vs Deployment

| Feature | DaemonSet | Deployment |
|---|---|---|
| Purpose | Node-level services | General application workloads |
| Pod placement | One per eligible node | Based on replica count and scheduling |
| Replicas field | Not required | Required |
| New node | Automatically gets a Pod if eligible | No automatic one-per-node guarantee |
| Scaling | Changes with eligible nodes | Manually or automatically through replica scaling |
| Common use | Logging, monitoring, networking | Frontend, backend, web applications |

### Interview answer

"A Deployment maintains a desired number of replicas, whereas a DaemonSet ensures that one copy of a Pod runs on every eligible node. Deployments are commonly used for application workloads, while DaemonSets are used for node-level services such as logging, monitoring and networking."

---

## 6. DaemonSet YAML Structure

Example:

```yaml
apiVersion: apps/v1
kind: DaemonSet

metadata:
  name: nginx-daemon

spec:
  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

### Explanation

- `apiVersion: apps/v1`: Kubernetes API version.
- `kind: DaemonSet`: Defines the resource type.
- `metadata.name`: Name of the DaemonSet.
- `spec.selector`: Identifies Pods managed by the DaemonSet.
- `matchLabels`: Labels that must match the Pod template.
- `template`: Defines the Pod configuration.
- `containers`: Defines containers inside the Pod.
- `image`: Container image to run.
- `containerPort`: Port exposed by the container.

**Important:** The selector labels must match the Pod template labels.

A DaemonSet does not use `spec.replicas`.

---

## 7. Important DaemonSet Commands

### Create or update

```bash
kubectl apply -f daemonset.yaml
```

### List DaemonSets

```bash
kubectl get daemonsets
kubectl get ds
```

### Get Pods

```bash
kubectl get pods -o wide
```

### Describe DaemonSet

```bash
kubectl describe ds nginx-daemon
```

### View Pod logs

```bash
kubectl logs <pod-name>
```

### Follow logs

```bash
kubectl logs -f <pod-name>
```

### Watch DaemonSet

```bash
kubectl get ds -w
```

### Change container image

```bash
kubectl set image ds/nginx-daemon nginx=nginx:1.27
```

### Check rollout status

```bash
kubectl rollout status ds/nginx-daemon
```

### View rollout history

```bash
kubectl rollout history ds/nginx-daemon
```

### Rollback

```bash
kubectl rollout undo ds/nginx-daemon
```

### Delete DaemonSet

```bash
kubectl delete ds nginx-daemon
```

---

## 8. DaemonSet Status Fields

When we execute:

```bash
kubectl get ds
```

We may see the following columns:

| Field | Meaning |
|---|---|
| DESIRED | Number of eligible nodes that should run a Pod |
| CURRENT | Number of DaemonSet Pods currently created |
| READY | Number of Pods that are ready |
| UP-TO-DATE | Number of Pods using the latest Pod template |
| AVAILABLE | Number of Pods considered available |

Example:

```text
NAME           DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE
nginx-daemon   3         3         3       3            3
```

This means all 3 eligible nodes have a ready, updated and available DaemonSet Pod.

---

## 9. Node Placement in DaemonSet

DaemonSet Pods can be restricted to specific nodes.

### A. nodeSelector

Runs Pods only on nodes having the specified labels.

Example:

```yaml
spec:
  template:
    spec:
      nodeSelector:
        disktype: ssd
```

Label a node:

```bash
kubectl label nodes <node-name> disktype=ssd
```

Check node labels:

```bash
kubectl get nodes --show-labels
```

### B. Node Affinity

Node affinity provides more advanced node selection.

Two important types:

**requiredDuringSchedulingIgnoredDuringExecution**

- Mandatory condition.
- Pod cannot be scheduled unless the condition matches.

**preferredDuringSchedulingIgnoredDuringExecution**

- Preferred condition.
- Kubernetes tries to satisfy it but can schedule elsewhere.

Example:

```yaml
spec:
  template:
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: disktype
                    operator: In
                    values:
                      - ssd
```

### C. Taints and Tolerations

**Taint:** Prevents Pods from being scheduled on a node unless they tolerate the taint.

**Toleration:** Allows a Pod to be considered for scheduling on a tainted node.

Example taint:

```bash
kubectl taint nodes <node-name> dedicated=app:NoSchedule
```

Example toleration:

```yaml
tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "app"
    effect: "NoSchedule"
```

### Important taint effects

| Effect | Meaning |
|---|---|
| NoSchedule | New Pods without matching toleration are not scheduled |
| PreferNoSchedule | Kubernetes tries to avoid scheduling the Pod there |
| NoExecute | New Pods without toleration are rejected, and existing non-tolerating Pods can be evicted |

**Important:** A toleration allows scheduling on a tainted node. It does not guarantee that the Pod will be scheduled there.

DaemonSet Pods receive certain default tolerations, including tolerations relevant to node conditions and control-plane scheduling. Additional placement rules still apply.

---

## 10. DaemonSet Update Strategies

DaemonSet supports two update strategies:

1. RollingUpdate
2. OnDelete

### A. RollingUpdate

This is the default update strategy.

Kubernetes gradually replaces old Pods with new Pods when the Pod template changes.

Example:

```yaml
spec:
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1

  minReadySeconds: 10
```

Important fields:

**maxUnavailable**

Maximum number of DaemonSet Pods that can be unavailable during an update.

Example: If 5 nodes are running DaemonSet Pods and `maxUnavailable` is 1, at most one Pod can be unavailable due to the rollout at a time.

**maxSurge**

Maximum number of extra Pods allowed above the desired number during the update.

Example: `maxSurge: 1` allows one additional Pod during the rollout, subject to scheduling and resource constraints.

**minReadySeconds**

Minimum number of seconds a newly created Pod must remain ready without a container crashing before it is considered available.

### B. OnDelete

Kubernetes updates the DaemonSet's Pod template but does not automatically replace existing Pods.

When an old Pod is manually deleted, the controller creates a replacement using the latest template.

Command:

```bash
kubectl delete pod <pod-name>
```

### Difference

| RollingUpdate | OnDelete |
|---|---|
| Automatic gradual update | Manual Pod deletion required |
| Replaces Pods automatically | Replaces Pods after deletion |
| Default strategy | Must be configured |

### Interview answer

"DaemonSet supports RollingUpdate and OnDelete strategies. RollingUpdate gradually replaces old Pods with new Pods automatically, while OnDelete updates existing Pods only after they are manually deleted."

---

## 11. Host Access and Security

DaemonSets commonly perform node-level operations, so they may require access to host resources.

### A. hostNetwork

```yaml
hostNetwork: true
```

Allows a Pod to share the host node's network namespace.

Normally, a Pod has its own network namespace. With hostNetwork enabled, it uses the host's network namespace.

### B. hostPID

```yaml
hostPID: true
```

Allows the Pod to share the host's process namespace and see host processes.

Useful for some node monitoring agents.

### C. hostIPC

```yaml
hostIPC: true
```

Allows the Pod to share the host's IPC namespace.

IPC means Inter-Process Communication.

### D. hostPath

Mounts a file or directory from the host node's filesystem into the Pod.

Example:

```yaml
volumes:
  - name: host-logs
    hostPath:
      path: /var/log
      type: Directory
```

Container mount:

```yaml
volumeMounts:
  - name: host-logs
    mountPath: /host/var/log
    readOnly: true
```

This allows a logging agent to read log files from the node.

### Security risks

| Setting | Access |
|---|---|
| hostNetwork | Host network |
| hostPID | Host processes |
| hostIPC | Host IPC namespace |
| hostPath | Host filesystem |

### Security best practices

- Follow the principle of least privilege.
- Use read-only hostPath mounts wherever possible.
- Avoid privileged containers unless necessary.
- Limit Linux capabilities.
- Use appropriate Pod Security Standards.
- Give only required permissions.

### Interview answer

"DaemonSets sometimes require host-level access for logging, monitoring and networking. Kubernetes provides hostNetwork, hostPID, hostIPC and hostPath for these requirements. However, they can create security risks, so we should use only the permissions that are necessary."

---

## 12. Resources and Priority

A DaemonSet runs one Pod on every eligible node. Therefore, resource usage increases as the number of eligible nodes increases.

Example:

If there are 5 eligible nodes and each DaemonSet Pod requests 200Mi memory:

```text
5 × 200Mi = 1000Mi
```

Total requested memory across the cluster is 1000Mi.

### A. Resource Requests

Requests define the resources Kubernetes uses for scheduling decisions.

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
```

- 100m CPU = 0.1 CPU core.
- 128Mi = 128 mebibytes of memory.

### B. Resource Limits

Limits define the maximum resources a container can use.

```yaml
resources:
  limits:
    cpu: "500m"
    memory: "256Mi"
```

- CPU limit: 0.5 CPU core.
- Memory limit: 256Mi.

### C. PriorityClass

PriorityClass gives Pods a scheduling priority.

Example:

```yaml
spec:
  template:
    spec:
      priorityClassName: system-node-critical
```

Important points:

- Higher-priority Pods can be scheduled ahead of lower-priority Pods.
- Preemption may remove lower-priority Pods when necessary.
- Priority does not guarantee scheduling.
- Node resources and scheduling constraints still apply.

`system-node-critical` is a built-in very high-priority class. Use it only for workloads that genuinely need that level of priority.

### D. ResourceQuota

ResourceQuota controls aggregate resource consumption within a namespace.

Example:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: app-quota
  namespace: monitoring
spec:
  hard:
    requests.cpu: "2"
    requests.memory: 2Gi
```

If namespace quota is exhausted, creation of additional DaemonSet Pods may fail.

### Interview answer

"DaemonSet Pods consume CPU and memory on every eligible node. We use requests and limits to manage resource consumption. PriorityClass controls scheduling priority, while ResourceQuota limits aggregate resource usage within a namespace."

---

## 13. Communication with DaemonSet Pods

There are four common communication patterns.

### A. Push Model

DaemonSet Pods push collected data to a central service.

Example:

- Fluent Bit collects logs from every node.
- Fluent Bit sends logs to a central logging backend.

This is a common logging architecture.

### B. Node Lookup

An application identifies its own node and discovers the DaemonSet Pod running on that node.

This can be done using:

- Downward API to get the application's node name.
- Kubernetes API to find the DaemonSet Pod whose `spec.nodeName` matches that node.

### C. Service

A Service can expose all matching DaemonSet Pods.

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: agent-service
spec:
  selector:
    app: node-agent
  ports:
    - port: 8080
      targetPort: 8080
```

Applications can access the Service using its DNS name.

**Important:** A normal Service can route traffic to any matching ready Pod. It does not guarantee same-node communication.

### D. DNS / Headless Service

A headless Service is created using:

```yaml
spec:
  clusterIP: None
```

It can provide DNS discovery of individual Pod endpoints.

Useful when an application needs to discover individual DaemonSet Pods instead of accessing them through one virtual Service IP.

### Interview answer

"DaemonSet Pods can communicate through a push model, Kubernetes API-based node lookup, Services or headless Services. A normal Service does not guarantee that traffic reaches the DaemonSet Pod on the same node."

---

## 14. DaemonSet Limitations

1. No fixed replica count.
2. Resource consumption increases with eligible node count.
3. Node selectors, affinity, taints and tolerations can affect placement.
4. Not suitable for normal application replica scaling.
5. Host access can create security risks.
6. Resource shortages can prevent Pods from becoming ready.
7. DaemonSet Pods may not run on every node if nodes are ineligible or have incompatible constraints.

---

## 15. DaemonSet Troubleshooting

### Check DaemonSet

```bash
kubectl get ds -A
```

### Check Pods

```bash
kubectl get pods -o wide -n <namespace>
```

### Describe DaemonSet

```bash
kubectl describe ds <name> -n <namespace>
```

### Check Pod events

```bash
kubectl describe pod <pod-name> -n <namespace>
```

### Check logs

```bash
kubectl logs <pod-name> -n <namespace>
```

### Check nodes

```bash
kubectl get nodes --show-labels
```

### Check taints

```bash
kubectl describe node <node-name>
```

### Common problems

| Problem | Possible reason |
|---|---|
| Pod Pending | Insufficient resources or scheduling constraints |
| ImagePullBackOff | Incorrect image name, tag or registry credentials |
| CrashLoopBackOff | Application or container configuration issue |
| Pod not created on a node | Node selector, affinity, taint or node eligibility issue |
| Pod not Ready | Readiness probe or application issue |
| DaemonSet update stuck | New Pods cannot become available or scheduling is blocked |

---

## 16. Important DaemonSet Interview Questions

### Basic

**Q1. What is a DaemonSet?**

A DaemonSet ensures that a copy of a specific Pod runs on every eligible node in a Kubernetes cluster.

**Q2. Why do we use DaemonSet?**

For node-level services such as logging, monitoring, networking and storage agents.

**Q3. Does DaemonSet require replicas?**

No. It automatically maintains one Pod per eligible node.

**Q4. What happens when a new node joins the cluster?**

The DaemonSet controller automatically creates a Pod on the new node if it is eligible.

**Q5. Can DaemonSet run on control-plane nodes?**

Yes, if scheduling rules and tolerations allow it.

### Intermediate

**Q6. What is the difference between DaemonSet and Deployment?**

Deployment manages a desired replica count, while DaemonSet maintains one Pod on every eligible node.

**Q7. What are the update strategies?**

RollingUpdate and OnDelete.

**Q8. What is maxUnavailable?**

It defines the maximum number of DaemonSet Pods that can be unavailable during a RollingUpdate.

**Q9. What is maxSurge?**

It defines the maximum number of extra Pods allowed above the desired count during an update.

**Q10. Can we use nodeSelector in DaemonSet?**

Yes. It restricts DaemonSet Pods to nodes having the specified labels.

### Advanced

**Q11. Why does a logging agent need hostPath?**

To access log files stored on the node's filesystem.

**Q12. What is hostNetwork?**

It allows a Pod to share the host's network namespace.

**Q13. What is the difference between hostNetwork and hostPID?**

hostNetwork shares the host network namespace, while hostPID shares the host process namespace.

**Q14. How does ResourceQuota affect DaemonSet?**

It can restrict resource consumption in a namespace and prevent creation of additional Pods when quota is exhausted.

**Q15. Does PriorityClass guarantee DaemonSet scheduling?**

No. It affects scheduling priority and possible preemption, but does not guarantee resources or placement.

**Q16. How can an application find the DaemonSet Pod on its own node?**

It can identify its node using the Downward API and query the Kubernetes API for the matching DaemonSet Pod.

**Q17. Does a normal Service guarantee same-node communication?**

No. A normal Service can route traffic to any matching ready endpoint.

---

## 17. Quick Revision

| Concept | Remember |
|---|---|
| DaemonSet | One Pod per eligible node |
| Deployment | Desired number of replicas |
| DaemonSet Controller | Ensures Pods exist on eligible nodes |
| Reconciliation loop | Compares desired and actual state |
| nodeSelector | Select nodes using labels |
| Node Affinity | Advanced node selection |
| Taint | Repels non-tolerating Pods |
| Toleration | Allows scheduling on tainted nodes |
| RollingUpdate | Automatic gradual update |
| OnDelete | Manual deletion triggers replacement |
| maxUnavailable | Maximum unavailable Pods |
| maxSurge | Extra Pods during rollout |
| hostNetwork | Shares host network namespace |
| hostPID | Shares host process namespace |
| hostIPC | Shares host IPC namespace |
| hostPath | Mounts host filesystem |
| Requests | Scheduling resource requirement |
| Limits | Maximum container resource usage |
| PriorityClass | Scheduling priority |
| ResourceQuota | Namespace resource restriction |
| Push Model | Agent sends data centrally |
| Node Lookup | Discover agent on same node |
| Service | Exposes matching Pods |
| Headless Service | Discovers individual endpoints |

## 18. Final Interview Definition

"A DaemonSet is a Kubernetes workload resource that ensures one copy of a Pod runs on every eligible node in the cluster. It is mainly used for node-level services such as logging, monitoring, networking and storage agents. It automatically creates Pods when new eligible nodes join and supports RollingUpdate and OnDelete update strategies."

---

**End of DaemonSet Notes**

Use these notes for interview revision and practical understanding.
