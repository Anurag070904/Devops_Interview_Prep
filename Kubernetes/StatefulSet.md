# Kubernetes StatefulSet – Complete Notes

## 1. What is StatefulSet?

A **StatefulSet** is a Kubernetes workload resource used to manage stateful applications that require:

- Stable Pod identity
- Stable network identity
- Persistent storage
- Ordered deployment and termination

StatefulSets are commonly used for applications such as:

- MySQL
- MariaDB
- MongoDB
- PostgreSQL
- Kafka
- Elasticsearch

### Simple Explanation

A StatefulSet maintains the identity of Pods even when they are deleted and recreated.

For example, a StatefulSet named `mysql` with 3 replicas creates:

```text
mysql-0
mysql-1
mysql-2
```

These Pod names remain predictable throughout the lifecycle of the StatefulSet.

If `mysql-1` is deleted, Kubernetes recreates it with the same identity.

**Important:** StatefulSet does not automatically replicate database data between Pods. Database replication must be configured separately.

---

## 2. Why Do We Need StatefulSet?

Consider an application running with three database instances.

Each instance may require:

- Its own identity
- Its own persistent storage
- A predictable network address
- Controlled startup and shutdown order

A normal Deployment manages interchangeable Pods. StatefulSet provides stable identities and storage associations.

### Common Use Cases

| Application | Why StatefulSet? |
|---|---|
| MySQL | Stable identity and persistent storage |
| MongoDB | Database node identity |
| PostgreSQL | Persistent database storage |
| Kafka | Stable broker identity |
| Elasticsearch | Persistent data and node identity |

---

## 3. StatefulSet vs Deployment

This is one of the most important Kubernetes interview questions.

| Deployment | StatefulSet |
|---|---|
| Used for stateless applications | Used for stateful applications |
| Pods are interchangeable | Pods have stable identities |
| Random Pod suffixes | Predictable ordinal names |
| Pods generally don't have individual storage associations automatically | Supports individual PVCs through volumeClaimTemplates |
| No ordered creation by default | Ordered creation by default |
| Example: Frontend, Backend | Example: MySQL, MongoDB |

### Remember

- Frontend → Deployment
- Backend → Deployment
- Database → StatefulSet

Note: StatefulSet is not restricted to databases. It can manage any application that needs stable identity or persistent storage.

---

## 4. Important Features of StatefulSet

### A. Stable Pod Identity

StatefulSet gives every Pod a predictable name.

Example:

```text
mysql-0
mysql-1
mysql-2
```

The number at the end is called the ordinal.

By default, ordinals start from 0.

### B. Stable Network Identity

Each Pod can have a stable DNS name using a Headless Service.

Example:

```text
mysql-0.mysql-headless.default.svc.cluster.local
mysql-1.mysql-headless.default.svc.cluster.local
mysql-2.mysql-headless.default.svc.cluster.local
```

Even if a Pod is recreated and receives a different IP address, its DNS name remains predictable.

### C. Persistent Storage

StatefulSet supports individual PersistentVolumeClaims for every Pod using `volumeClaimTemplates`.

### D. Ordered Deployment

By default, StatefulSet creates Pods sequentially.

```text
mysql-0 → mysql-1 → mysql-2
```

It waits for the previous Pod to become Ready before creating the next one under the default OrderedReady policy.

### E. Ordered Termination

During scale-down, Pods are normally terminated in reverse order.

```text
mysql-2 → mysql-1 → mysql-0
```

---

## 5. What is Headless Service?

A **Headless Service** is a Kubernetes Service that does not have a ClusterIP.

It is created by setting:

```yaml
clusterIP: None
```

### Normal Service vs Headless Service

| Normal Service | Headless Service |
|---|---|
| Has a ClusterIP | Does not have a ClusterIP |
| Provides a common virtual IP | Provides DNS-based Pod discovery |
| Clients access the Service IP | Clients can discover individual Pod IPs |
| Service-level load balancing | No Service-level load balancing |

### Why is it used with StatefulSet?

Stateful applications often need to communicate with specific Pods.

For example:

```text
mysql-0
mysql-1
mysql-2
```

A Headless Service enables DNS discovery of individual Pods.

### Headless Service YAML

File: `mysql-headless-service.yaml`

```yaml
apiVersion: v1
kind: Service

metadata:
  name: mysql-headless

spec:
  clusterIP: None

  selector:
    app: mysql

  ports:
    - port: 3306
      targetPort: 3306
```

### Important Points

- `clusterIP: None` makes the Service headless.
- `selector` identifies the Pods.
- `port` defines the Service port.
- `targetPort` defines the container port.

A Headless Service does not automatically perform database replication or traffic balancing.

---

## 6. What is volumeClaimTemplates?

`volumeClaimTemplates` is a StatefulSet feature that automatically creates an individual PersistentVolumeClaim (PVC) for each Pod.

### Why Do We Need It?

Imagine three MySQL Pods:

```text
mysql-0
mysql-1
mysql-2
```

Each Pod requires persistent storage.

StatefulSet automatically creates:

```text
mysql-storage-mysql-0
mysql-storage-mysql-1
mysql-storage-mysql-2
```

### Storage Architecture

```text
StatefulSet
    |
    |-- mysql-0
    |      |
    |      PVC: mysql-storage-mysql-0
    |      |
    |      PV
    |
    |-- mysql-1
    |      |
    |      PVC: mysql-storage-mysql-1
    |      |
    |      PV
    |
    |-- mysql-2
           |
           PVC: mysql-storage-mysql-2
           |
           PV
```

### Important Storage Terminology

**PV (PersistentVolume):**
A storage resource available in the Kubernetes cluster.

**PVC (PersistentVolumeClaim):**
A request for storage made by an application.

**StorageClass:**
Defines how storage can be dynamically provisioned.

**volumeClaimTemplates:**
Automatically generates individual PVCs for StatefulSet Pods.

### YAML Example

```yaml
volumeClaimTemplates:
  - metadata:
      name: mysql-storage

    spec:
      accessModes:
        - ReadWriteOnce

      resources:
        requests:
          storage: 5Gi
```

For every Pod, Kubernetes creates a separate PVC.

### Important Point

If a Pod is deleted and recreated, it can reuse its existing PVC, helping preserve its data.

However, actual data retention also depends on the backing storage and its reclaim policy.

---

## 7. Complete StatefulSet YAML Example

File: `mysql-statefulset.yaml`

```yaml
apiVersion: apps/v1
kind: StatefulSet

metadata:
  name: mysql

spec:
  serviceName: mysql-headless

  replicas: 3

  selector:
    matchLabels:
      app: mysql

  template:
    metadata:
      labels:
        app: mysql

    spec:
      containers:
        - name: mysql
          image: mysql:8.0

          ports:
            - containerPort: 3306

          volumeMounts:
            - name: mysql-storage
              mountPath: /var/lib/mysql

  volumeClaimTemplates:
    - metadata:
        name: mysql-storage

      spec:
        accessModes:
          - ReadWriteOnce

        resources:
          requests:
            storage: 5Gi
```

### YAML Explanation

| Field | Purpose |
|---|---|
| apiVersion | Kubernetes API version |
| kind | Defines the resource type |
| metadata.name | StatefulSet name |
| serviceName | Governing Headless Service |
| replicas | Number of Pods |
| selector | Identifies managed Pods |
| template | Defines Pod configuration |
| containers | Container configuration |
| volumeMounts | Mounts storage inside the container |
| volumeClaimTemplates | Creates individual PVCs |

**Important:** This is a basic storage example, not a production-ready database deployment. A real deployment also requires database credentials, appropriate configuration, resource settings, a StorageClass, and a working storage provisioner.

---

## 8. StatefulSet Update Strategies

StatefulSet supports two update strategies:

1. RollingUpdate
2. OnDelete

### A. RollingUpdate

RollingUpdate automatically updates Pods when the Pod template changes.

Example:

Old image:

```yaml
image: mysql:8.0
```

New image:

```yaml
image: mysql:8.4
```

With the default ordered management policy, Pods are updated in reverse ordinal order.

```text
mysql-2
mysql-1
mysql-0
```

Kubernetes normally waits for the updated Pod to become Ready before proceeding to the next Pod.

YAML:

```yaml
updateStrategy:
  type: RollingUpdate
```

### B. OnDelete

With OnDelete, Kubernetes does not automatically replace existing Pods when the Pod template changes.

You must manually delete the existing Pods.

YAML:

```yaml
updateStrategy:
  type: OnDelete
```

Example:

```bash
kubectl delete pod mysql-2
```

Kubernetes recreates the Pod using the updated template.

### RollingUpdate vs OnDelete

| RollingUpdate | OnDelete |
|---|---|
| Automatic update | Manual Pod deletion |
| Updates Pods sequentially | Updates when Pods are manually deleted |
| Default strategy | Must be configured |
| Less manual work | More control over timing |

### C. Partition in RollingUpdate

Partition allows controlled updates of selected StatefulSet Pods.

Example:

```yaml
updateStrategy:
  type: RollingUpdate

  rollingUpdate:
    partition: 2
```

Suppose there are three replicas:

```text
mysql-0
mysql-1
mysql-2
```

With partition 2:

- mysql-0 → Old version
- mysql-1 → Old version
- mysql-2 → New version

Only Pods with an ordinal greater than or equal to the partition receive the update.

This is useful for controlled or canary-style deployments.

---

## 9. Scaling StatefulSet

Scaling means increasing or decreasing the number of Pods.

### A. Scale Up

Initially:

```text
replicas: 2
```

Pods:

```text
mysql-0
mysql-1
```

Command:

```bash
kubectl scale statefulset mysql --replicas=3
```

New Pods:

```text
mysql-0
mysql-1
mysql-2
```

The newly created Pod receives its own PVC.

### B. Scale Down

Initially:

```text
replicas: 3
```

Command:

```bash
kubectl scale statefulset mysql --replicas=2
```

Kubernetes terminates the highest ordinal first:

```text
mysql-2
```

Remaining Pods:

```text
mysql-0
mysql-1
```

### Important Points

- Scale-up follows ascending ordinal order.
- Scale-down follows descending ordinal order.
- PVCs are retained by default.
- Scaling up again can reuse the retained PVC.

---

## 10. What Happens When StatefulSet Is Deleted?

Command:

```bash
kubectl delete statefulset mysql
```

Normally:

- StatefulSet controller is deleted.
- Its Pods are also deleted, subject to deletion propagation.
- PVCs are retained by default.
- Underlying storage may remain available.

### PVC Retention Policy

StatefulSet supports:

`persistentVolumeClaimRetentionPolicy`

YAML:

```yaml
spec:
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain
    whenScaled: Retain
```

Two available policies:

| Policy | Meaning |
|---|---|
| Retain | Keep PVCs |
| Delete | Delete PVCs |

Example:

```yaml
persistentVolumeClaimRetentionPolicy:
  whenDeleted: Delete
  whenScaled: Retain
```

Meaning:

- When StatefulSet is deleted, delete associated PVCs.
- When StatefulSet is scaled down, retain associated PVCs.

**Important:** PVC deletion and PV deletion are different operations.

The PV reclaim policy determines what happens to the underlying storage after its claim is released:

- Retain: Keep the underlying storage for manual recovery.
- Delete: Delete the backing storage when supported by the provisioner.

Always check storage retention settings before deleting database resources.

---

## 11. Pod Management Policy

This is another important StatefulSet interview topic.

StatefulSet supports two Pod management policies:

### A. OrderedReady

This is the default policy.

Pods are created sequentially.

```text
mysql-0 → mysql-1 → mysql-2
```

Kubernetes waits for each previous Pod to become Ready before proceeding.

Scale-down also happens in reverse order.

### B. Parallel

With Parallel policy, Kubernetes creates or terminates multiple Pods without waiting for the preceding Pod to become Ready or terminate.

YAML:

```yaml
spec:
  podManagementPolicy: Parallel
```

### Comparison

| OrderedReady | Parallel |
|---|---|
| Default policy | Optional policy |
| Sequential creation | Parallel creation |
| Waits for readiness | Does not wait for previous Pod readiness |
| Ordered termination | Parallel termination |

**Important:** Parallel does not remove stable Pod identities or individual storage associations. It only changes Pod creation and termination ordering.

---

## 12. StatefulSet Troubleshooting

As a DevOps engineer, you should know how to troubleshoot common StatefulSet issues.

### Problem 1: Pod stuck in Pending

Possible reasons:

- Insufficient CPU or memory.
- PVC is not bound.
- No available nodes.
- Storage provisioning problems.

Commands:

```bash
kubectl get pods

kubectl describe pod mysql-0
```

Check the Events section for scheduling errors.

Example:

```text
FailedScheduling
Insufficient memory
```

### Problem 2: PVC stuck in Pending

Possible reasons:

- Incorrect StorageClass.
- EBS CSI driver problem.
- Storage provisioning failure.
- No suitable node or availability zone.
- Insufficient storage capacity.

Commands:

```bash
kubectl get pvc

kubectl describe pvc mysql-storage-mysql-0

kubectl get pv

kubectl get storageclass
```

For AWS EKS, check the EBS CSI driver if you use EBS-backed storage.

### Problem 3: CrashLoopBackOff

Possible reasons:

- Incorrect database credentials.
- Invalid configuration.
- Container startup failure.
- Permission problems.
- Database initialization errors.

Commands:

```bash
kubectl logs mysql-0

kubectl logs mysql-0 --previous

kubectl describe pod mysql-0
```

### Problem 4: DNS not working

Possible reasons:

- Headless Service missing.
- Incorrect Service selector.
- Pod labels do not match.
- Pod is not Ready.
- CoreDNS problem.

Commands:

```bash
kubectl get svc

kubectl get endpointslices

kubectl get pods --show-labels

kubectl get pods -n kube-system
```

Test DNS:

```bash
kubectl run dns-test \
  --image=busybox:1.36 \
  --restart=Never \
  -- sleep 3600
```

```bash
kubectl exec dns-test -- nslookup mysql-headless
```

Clean up:

```bash
kubectl delete pod dns-test
```

---

## 13. Important StatefulSet Commands

### Basic Commands

```bash
# Create StatefulSet
kubectl apply -f mysql-statefulset.yaml

# List StatefulSets
kubectl get statefulsets

# Short form
kubectl get sts

# Get Pods
kubectl get pods

# Describe StatefulSet
kubectl describe sts mysql

# Delete StatefulSet
kubectl delete sts mysql
```

### Scaling Commands

```bash
# Scale up
kubectl scale sts mysql --replicas=3

# Scale down
kubectl scale sts mysql --replicas=2
```

### Storage Commands

```bash
# List PVCs
kubectl get pvc

# List PVs
kubectl get pv

# Describe PVC
kubectl describe pvc mysql-storage-mysql-0

# List StorageClasses
kubectl get storageclass
```

### Troubleshooting Commands

```bash
# Check Pod status
kubectl get pods

# Check Pod details and events
kubectl describe pod mysql-0

# Check container logs
kubectl logs mysql-0

# Check previous container logs
kubectl logs mysql-0 --previous

# Check Services
kubectl get svc

# Check EndpointSlices
kubectl get endpointslices

# Check all resources
kubectl get all
```

---

## 14. Important StatefulSet Interview Questions and Answers

### Q1. What is StatefulSet in Kubernetes?

StatefulSet is a Kubernetes workload resource used to manage stateful applications. It provides stable Pod identities, stable network identities, persistent storage and ordered deployment and termination.

### Q2. What is the difference between Deployment and StatefulSet?

Deployment manages interchangeable Pods, whereas StatefulSet manages Pods with stable identities and persistent storage associations.

### Q3. Why do we use Headless Service with StatefulSet?

A Headless Service enables individual Pod discovery through DNS records. It helps stateful applications communicate with specific Pods.

### Q4. What is volumeClaimTemplates?

It is a StatefulSet feature that automatically creates individual PVCs for each Pod.

### Q5. What happens if a StatefulSet Pod is deleted?

Kubernetes recreates the Pod with the same ordinal identity and can reuse its existing PVC.

### Q6. What happens when we scale down a StatefulSet?

Kubernetes normally terminates Pods in descending ordinal order. Their PVCs are retained by default.

### Q7. What happens when a StatefulSet is deleted?

The StatefulSet and its Pods are deleted, but PVCs are retained by default.

### Q8. What are the StatefulSet update strategies?

RollingUpdate and OnDelete.

### Q9. What is a partition in StatefulSet?

Partition controls which ordinal Pods receive updates during a RollingUpdate.

### Q10. Can StatefulSet Pods have separate storage?

Yes. We use volumeClaimTemplates to create an individual PVC for each Pod.

### Q11. What is the default Pod management policy?

OrderedReady.

### Q12. What is the difference between OrderedReady and Parallel?

OrderedReady creates Pods sequentially and waits for readiness. Parallel allows Pods to be created without waiting for preceding Pods to become Ready.

### Q13. Does StatefulSet automatically replicate database data?

No. StatefulSet manages Pod identity and storage associations. Database replication must be configured separately.

### Q14. What happens to a PVC when a Pod is deleted?

The PVC normally remains available and can be reused when the Pod is recreated.

### Q15. How do you troubleshoot a Pending StatefulSet Pod?

I use kubectl describe pod to inspect events, check resource availability, inspect PVC status and verify the StorageClass and storage provisioner.

---

## 15. Quick Revision – StatefulSet

| Concept | Remember |
|---|---|
| StatefulSet | Manages stateful applications |
| Pod identity | mysql-0, mysql-1, mysql-2 |
| Headless Service | clusterIP: None |
| volumeClaimTemplates | Individual PVCs |
| PV | PersistentVolume |
| PVC | PersistentVolumeClaim |
| StorageClass | Storage provisioning configuration |
| RollingUpdate | Automatic sequential update |
| OnDelete | Manual Pod deletion |
| Partition | Controls update eligibility |
| Scale up | Ascending order by default |
| Scale down | Descending order by default |
| PVC retention | Retained by default |
| OrderedReady | Default Pod management policy |
| Parallel | Parallel Pod creation and termination |

## 16. Final Interview Definition

If the interviewer asks, "Explain StatefulSet in Kubernetes," you can answer:

"StatefulSet is a Kubernetes workload resource used to manage stateful applications such as MySQL, MongoDB and Kafka. It provides stable Pod identities, stable network identities and persistent storage.

Unlike Deployment, StatefulSet maintains predictable Pod names such as mysql-0, mysql-1 and mysql-2.

It also supports ordered deployment, scaling, termination and individual PersistentVolumeClaims using volumeClaimTemplates.

StatefulSets are commonly used with Headless Services to provide stable DNS-based Pod discovery."

---

## Conclusion

StatefulSet is especially useful when applications need stable identity and persistent storage.

The most important concepts to remember for interviews are:

1. StatefulSet vs Deployment
2. Stable Pod identity
3. Headless Service
4. volumeClaimTemplates
5. RollingUpdate vs OnDelete
6. Scaling and deletion behaviour
7. PVC retention
8. Troubleshooting

**Interview preparation tip:** Understand the reason behind every StatefulSet configuration instead of memorizing YAML. Be ready to explain what happens when a Pod is deleted, recreated, scaled or updated.
