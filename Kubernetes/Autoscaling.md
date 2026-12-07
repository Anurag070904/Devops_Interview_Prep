# Kubernetes Autoscaling

## 1. What is Autoscaling?

Autoscaling is a Kubernetes feature that automatically adjusts the number of Pods, Pod resources, or Worker Nodes according to application workload requirements.

### Types of Autoscaling

| Type | Full Form | What it scales |
|---|---|---|
| HPA | Horizontal Pod Autoscaler | Number of Pods |
| VPA | Vertical Pod Autoscaler | CPU and Memory requests |
| CA | Cluster Autoscaler | Number of Worker Nodes |

**Remember:**
- HPA → More or fewer Pods.
- VPA → More or fewer resources per Pod.
- CA → More or fewer Worker Nodes.

---

## 2. Horizontal Pod Autoscaler (HPA)

### What is HPA?

Horizontal Pod Autoscaler automatically increases or decreases the number of Pod replicas based on metrics such as CPU and memory utilization.

**Example:**
- Normal traffic → 2 Pods.
- High traffic → HPA increases replicas to 5.
- Low traffic → HPA decreases replicas to 2.

### How HPA Works

1. Metrics Server collects CPU and memory usage.
2. HPA reads metrics through the Kubernetes Metrics API.
3. HPA compares current utilization with the target.
4. HPA updates the desired replica count.
5. Deployment or StatefulSet controller creates or removes Pods.

**Important:** HPA does not directly create Pods. It updates the desired replica count, and the workload controller manages the Pods.

### Metrics Server

Metrics Server collects recent CPU and memory usage from Kubernetes Nodes and Pods and exposes it through the Metrics API.

**Important points:**
- Communicates with Kubelet.
- Provides CPU and memory metrics.
- Used by HPA for resource-based autoscaling.
- Stores recent metrics in memory, not long-term historical data.

### HPA YAML

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: student-hpa

spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: student-backend

  minReplicas: 2
  maxReplicas: 10

  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

**Explanation:**
- `scaleTargetRef`: Specifies which workload HPA should scale.
- `minReplicas`: Minimum number of Pods.
- `maxReplicas`: Maximum number of Pods.
- `metrics`: Specifies the metric to monitor.
- `averageUtilization`: Target average CPU utilization percentage.

### CPU Utilization Calculation

HPA calculates CPU utilization against the CPU request, not the CPU limit.

Example:

- CPU request = 200m
- Actual CPU usage = 100m

CPU Utilization = (100 / 200) × 100 = **50%**

Memory utilization is also calculated against the memory request.

Example:

- Memory request = 256Mi
- Actual memory usage = 192Mi

Memory Utilization = (192 / 256) × 100 = **75%**

**Important:** Resource requests should be configured for containers when using resource utilization-based HPA.

### HPA Scaling Formula

```text
Desired Replicas =
ceil(Current Replicas × Current Metric / Target Metric)
```

Example:

- Current replicas = 4
- Current CPU utilization = 100%
- Target CPU utilization = 50%

Desired replicas = 4 × (100 / 50) = **8**

### HPA Scaling Behavior

Scaling behavior controls how quickly HPA increases or decreases Pod replicas.

It helps prevent unnecessary rapid scaling, also known as flapping.

**1. Stabilization Window**

- Scale-up stabilization window: commonly 0 seconds by default.
- Scale-down stabilization window: commonly 300 seconds by default.

**2. Scaling Policies**

They control how many Pods can be added or removed within a specified period.

Example:

```yaml
behavior:
  scaleDown:
    stabilizationWindowSeconds: 300
    policies:
      - type: Pods
        value: 2
        periodSeconds: 60

  scaleUp:
    stabilizationWindowSeconds: 0
    policies:
      - type: Pods
        value: 4
        periodSeconds: 60
```

- `Pods`: Controls an absolute number of Pods.
- `Percent`: Controls a percentage of current replicas.
- `periodSeconds`: Defines the policy evaluation period.

### HPA with Multiple Metrics

HPA can monitor multiple metrics, such as CPU and memory.

Example:
- CPU recommends 6 replicas.
- Memory recommends 8 replicas.

HPA generally chooses the highest recommendation, which is 8 replicas, subject to scaling limits and metric availability.

### Custom Metrics

Custom metrics allow HPA to scale applications using application-specific metrics.

Examples:
- HTTP requests per second.
- Number of active users.
- Application-specific processing rate.

### External Metrics

External metrics allow HPA to scale workloads using metrics from outside the Kubernetes cluster.

Examples:
- Number of messages in AWS SQS.
- Metrics from external monitoring systems.

### HPA Limitations

1. Requires a metrics source.
2. CPU and memory utilization-based scaling requires resource requests.
3. Cannot exceed `maxReplicas`.
4. Does not add Worker Nodes.
5. Pods may remain Pending if the cluster does not have enough resources.

### HPA Commands

```bash
kubectl get hpa

kubectl describe hpa student-hpa

kubectl get hpa -w

kubectl top pods

kubectl top nodes

kubectl autoscale deployment student-backend \
  --cpu-percent=50 --min=2 --max=10
```

---

## 3. Vertical Pod Autoscaler (VPA)

### What is VPA?

Vertical Pod Autoscaler automatically adjusts CPU and memory resource requests based on the actual resource usage of containers.

**Example:**

Initially:

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi
```

After VPA recommendations:

```yaml
resources:
  requests:
    cpu: 500m
    memory: 512Mi
```

### VPA Components

**1. Recommender**
- Monitors resource usage.
- Analyzes CPU and memory requirements.
- Provides resource recommendations.

**2. Updater**
- Identifies Pods that need resource updates.
- Can evict existing Pods when updates require recreation.

**3. Admission Controller**
- Applies recommended resource requests when new Pods are created.

### VPA YAML

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: student-vpa

spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: student-backend

  updatePolicy:
    updateMode: "Recreate"

  resourcePolicy:
    containerPolicies:
      - containerName: "*"
        controlledResources:
          - cpu
          - memory

        minAllowed:
          cpu: 100m
          memory: 128Mi

        maxAllowed:
          cpu: 2
          memory: 2Gi
```

### VPA Update Modes

| Mode | Meaning |
|---|---|
| Off | Provides recommendations only |
| Initial | Applies recommendations when new Pods are created |
| Recreate | Can evict existing Pods so replacements receive updated requests |
| InPlaceOrRecreate | Tries in-place resource updates; falls back to recreation if needed |
| Auto | Deprecated compatibility mode; historically equivalent to Recreate |

**Important:** VPA is generally installed separately. It is not automatically available in every Kubernetes cluster.

### What is Pod Eviction?

Eviction means removing a Pod from its current Node through the Kubernetes eviction mechanism.

In VPA Recreate mode:

1. VPA identifies a Pod that needs updated resources.
2. Updater evicts the existing Pod.
3. Deployment or another workload controller creates a replacement.
4. Admission Controller applies updated resource requests.

**Important:** Eviction is not the same as force deletion. Eviction follows Kubernetes disruption rules and can respect PodDisruptionBudgets.

### VPA Limitations

1. Recreate mode may restart Pods.
2. Requires resource usage information.
3. Incorrect recommendations can affect performance.
4. Does not add Worker Nodes.
5. Can conflict with HPA if both use the same CPU or memory utilization metric.

**Why can HPA and VPA conflict?**

HPA calculates resource utilization using resource requests. If VPA changes CPU requests, the utilization percentage used by HPA also changes, which can cause unexpected scaling behavior.

### VPA Commands

```bash
kubectl get vpa

kubectl describe vpa student-vpa

kubectl get vpa student-vpa -o yaml
```

---

## 4. Cluster Autoscaler (CA)

### What is Cluster Autoscaler?

Cluster Autoscaler automatically increases or decreases the number of Worker Nodes based on Pod scheduling requirements and available cluster capacity.

### How Cluster Autoscaler Works

**Scale-up process:**

1. Pods are created.
2. Kubernetes Scheduler tries to schedule them.
3. Some Pods cannot be scheduled because of insufficient resources.
4. Cluster Autoscaler detects unschedulable Pods.
5. It checks whether adding a Node could help.
6. It requests additional capacity from the cloud provider.
7. A new Worker Node joins the cluster.
8. Scheduler places the Pending Pods.

**Important:** Cluster Autoscaler mainly scales based on unschedulable Pods, not simply because CPU utilization is high.

### Scale-down Process

1. Cluster Autoscaler identifies underutilized Nodes.
2. Checks whether Pods can be moved elsewhere.
3. Checks scheduling constraints and disruption rules.
4. Drains the eligible Node.
5. Cloud infrastructure removes the Node.

**Important:** Low CPU usage alone does not guarantee Node removal. PodDisruptionBudgets, local storage, and scheduling constraints can prevent scale-down.

### Cordon, Drain and Uncordon

**Cordon:**

```bash
kubectl cordon node-1
```

Marks a Node unschedulable and prevents new Pods from being scheduled on it.

**Drain:**

```bash
kubectl drain node-1 --ignore-daemonsets
```

Marks the Node unschedulable and evicts eligible Pods.

**Uncordon:**

```bash
kubectl uncordon node-1
```

Allows new Pods to be scheduled on the Node again.

| Command | Meaning |
|---|---|
| Cordon | Prevent new scheduling |
| Drain | Cordon + evict eligible Pods |
| Uncordon | Allow scheduling again |

### Cluster Autoscaler in AWS EKS

Cluster Autoscaler commonly works with AWS Auto Scaling Groups (ASGs).

Example:

```text
Minimum Nodes = 2
Desired Nodes = 2
Maximum Nodes = 5
```

If more capacity is required, Cluster Autoscaler can increase the desired Node count up to the configured maximum.

AWS Auto Scaling launches or terminates EC2 instances based on the updated capacity.

**Important:** Cluster Autoscaler does not directly create EC2 instances. It interacts with the configured infrastructure scaling mechanism.

Common ASG discovery tags:

```text
k8s.io/cluster-autoscaler/enabled = true

k8s.io/cluster-autoscaler/<cluster-name> = owned
```

### Cluster Autoscaler Limitations

1. Does not directly scale Pods.
2. Does not add Nodes simply because CPU usage is high.
3. Requires cloud provider integration and appropriate permissions.
4. Node provisioning takes time.
5. Cannot exceed the configured maximum Node count.
6. PodDisruptionBudgets can block scale-down.
7. Additional Nodes can increase cloud infrastructure costs.

---

## 5. KEDA – Kubernetes Event-Driven Autoscaling

### What is KEDA?

KEDA stands for Kubernetes Event-Driven Autoscaling.

It scales applications based on events and external event sources.

Examples:
- AWS SQS messages.
- Kafka messages.
- RabbitMQ queue length.

### How KEDA Works

1. KEDA monitors an event source.
2. It checks the number of pending events or messages.
3. It provides scaling metrics to Kubernetes.
4. HPA scales the application based on those metrics.
5. When configured, KEDA can scale workloads down to zero.

**Example:**

- SQS queue has 1,000 messages → Application scales up.
- Queue becomes empty → Application can scale down to zero.

**Remember:** KEDA works with Kubernetes autoscaling mechanisms, especially HPA.

---

## 6. Cluster Autoscaler vs Karpenter

### What is Karpenter?

Karpenter is a Kubernetes Node provisioning solution that automatically launches and terminates Worker Nodes based on workload requirements.

It is commonly used with AWS EKS.

### Difference Between Cluster Autoscaler and Karpenter

| Feature | Cluster Autoscaler | Karpenter |
|---|---|---|
| Main purpose | Adjusts Node Group size | Provisions suitable Nodes |
| Infrastructure | Usually existing Node Groups/ASGs | Dynamically selects capacity |
| Node selection | Based on configured Node Groups | Based on workload requirements and constraints |
| Scaling | Changes Node Group desired capacity | Provisions and terminates Nodes |
| AWS integration | Auto Scaling Groups | EC2 capacity provisioning |
| Flexibility | Depends on configured groups | More flexible instance selection |

**Easy Explanation:**

- Cluster Autoscaler → Works mainly with existing Node Groups and adjusts their size.
- Karpenter → Dynamically provisions suitable Nodes based on Pending Pod requirements and configured constraints.

---

## 7. HPA vs VPA vs CA vs KEDA

| Feature | HPA | VPA | CA | KEDA |
|---|---|---|---|---|
| Scales | Pod replicas | Pod resources | Worker Nodes | Pods using events |
| Main trigger | Workload metrics | Resource usage | Unschedulable Pods | Events |
| Adds Nodes? | No | No | Yes | No, not directly |
| Changes Pod requests? | No | Yes | No | No, not directly |
| Scale to zero | Not with ordinary resource-based HPA configuration | No | Not applicable | Supported |

---

## 8. Important Interview Questions

**Q1. What is Kubernetes Autoscaling?**

Autoscaling automatically adjusts the number of Pods, Pod resources, or Worker Nodes according to workload requirements.

**Q2. What is the difference between HPA and VPA?**

HPA increases or decreases the number of Pod replicas, whereas VPA adjusts CPU and memory resource requests for Pods.

**Q3. What is the difference between HPA and Cluster Autoscaler?**

HPA scales the number of Pods, whereas Cluster Autoscaler scales the number of Worker Nodes.

**Q4. Does HPA create Worker Nodes?**

No. HPA only adjusts the desired number of Pod replicas. Cluster Autoscaler or another Node provisioning solution handles Node capacity.

**Q5. What is Metrics Server?**

Metrics Server collects recent CPU and memory usage from Kubernetes Nodes and Pods and exposes it through the Metrics API.

**Q6. Why are resource requests important for HPA?**

HPA uses resource requests as the denominator when calculating CPU or memory utilization percentages.

**Q7. What is VPA Recommender?**

It analyzes resource usage and recommends suitable CPU and memory requests for containers.

**Q8. What is Pod eviction in VPA?**

It removes an existing Pod through the Kubernetes eviction mechanism so a replacement Pod can be created with updated resource requests.

**Q9. When does Cluster Autoscaler scale up?**

It scales up when Pods cannot be scheduled because of insufficient cluster capacity and adding a suitable Node could help.

**Q10. Does Cluster Autoscaler scale based on CPU utilization?**

Not directly. Its primary scale-up trigger is unschedulable Pods.

**Q11. What is KEDA?**

KEDA is a Kubernetes event-driven autoscaling solution that scales workloads based on events from sources such as Kafka, RabbitMQ, and AWS SQS.

**Q12. What is the difference between Karpenter and Cluster Autoscaler?**

Cluster Autoscaler primarily adjusts existing Node Groups, whereas Karpenter dynamically provisions suitable Nodes based on workload requirements.

---

## 9. Quick Revision

| Component | Remember |
|---|---|
| HPA | Scales Pod count |
| VPA | Adjusts CPU and Memory requests |
| Cluster Autoscaler | Scales Worker Nodes |
| KEDA | Event-driven autoscaling |
| Karpenter | Dynamic Node provisioning |
| Metrics Server | Provides recent CPU and Memory metrics |
| Recommender | VPA resource recommendations |
| Updater | VPA Pod updates and eviction |
| Admission Controller | Applies VPA recommendations to new Pods |

### Chapter Checklist

- [x] Autoscaling fundamentals
- [x] HPA architecture and working
- [x] Metrics Server
- [x] HPA YAML and scaling formula
- [x] HPA behavior and stabilization
- [x] Multiple metrics
- [x] Custom and external metrics
- [x] VPA architecture and components
- [x] VPA update modes
- [x] Pod eviction
- [x] Cluster Autoscaler
- [x] Scale-up and scale-down
- [x] Cordon, drain and uncordon
- [x] KEDA
- [x] Cluster Autoscaler vs Karpenter

**End of Kubernetes Autoscaling Notes.**
