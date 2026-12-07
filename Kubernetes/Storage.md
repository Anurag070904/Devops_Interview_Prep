# Kubernetes Storage – Complete Notes

## 1. What is Kubernetes Storage?

Containers are ephemeral by nature. This means data stored inside a container's writable layer can be lost when the container is removed or recreated.

Kubernetes Storage allows applications to store data and preserve it beyond the lifecycle of individual containers and Pods.

**Why do we need persistent storage?**
- To preserve database data.
- To prevent data loss when Pods restart.
- To share data between containers when required.
- To support stateful applications such as MySQL and MariaDB.

### Important Storage Components

| Component | Purpose |
|---|---|
| Volume | Provides storage to containers inside a Pod |
| PV | Represents actual storage resource |
| PVC | Requests storage |
| StorageClass | Defines how storage is provisioned |
| CSI | Connects Kubernetes with external storage systems |
| VolumeSnapshot | Creates a point-in-time copy of a volume |

---

## 2. Kubernetes Volumes

A Volume is a directory accessible to containers in a Pod.

It allows containers to store or share data.

### Types of Volumes

#### A. emptyDir

- Created when a Pod is assigned to a node.
- Initially empty.
- Can be shared between containers in the same Pod.
- Survives individual container restarts while the Pod exists.
- Deleted when the Pod is removed from the node.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared-volume-pod
spec:
  containers:
    - name: writer
      image: busybox
      command: ["sh", "-c", "echo Hello > /data/file.txt; sleep 3600"]
      volumeMounts:
        - name: shared-storage
          mountPath: /data

    - name: reader
      image: busybox
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: shared-storage
          mountPath: /data

  volumes:
    - name: shared-storage
      emptyDir: {}
```

Both containers can access the same file.

#### B. hostPath

Mounts a directory or file from the worker node's filesystem into a Pod.

Example:

```yaml
volumes:
  - name: host-storage
    hostPath:
      path: /data
      type: DirectoryOrCreate
```

**Disadvantages:**
- Pod becomes dependent on a particular node.
- Security risks.
- Not recommended for general production workloads.

---

## 3. PersistentVolume (PV)

**Interview Definition:**

A PersistentVolume is a storage resource in a Kubernetes cluster that can be provisioned manually by an administrator or dynamically through a StorageClass.

Simple meaning: PV is the actual storage resource.

### PV Example

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ""
  hostPath:
    path: /mnt/data
```

### PV Status

| Status | Meaning |
|---|---|
| Available | PV is available for a PVC |
| Bound | PV is bound to a PVC |
| Released | Previous PVC was deleted; PV is not automatically reusable |
| Failed | PV has encountered a failure |

---

## 4. PersistentVolumeClaim (PVC)

**Interview Definition:**

A PersistentVolumeClaim is a request for storage made by a user or application.

Simple meaning: PVC asks Kubernetes for storage.

### PVC Example

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: ""
  resources:
    requests:
      storage: 2Gi
```

### PVC Status

| Status | Meaning |
|---|---|
| Pending | Waiting for storage |
| Bound | Successfully connected to a PV |
| Lost | Associated PV is no longer available |

### How does a Pod use a PVC?

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mysql-pod
spec:
  containers:
    - name: mysql
      image: mysql:8
      volumeMounts:
        - name: mysql-storage
          mountPath: /var/lib/mysql

  volumes:
    - name: mysql-storage
      persistentVolumeClaim:
        claimName: mysql-pvc
```

**Important:** A PV can be bound to only one PVC at a time. Unused capacity in a bound PV cannot be claimed by another PVC.

---

## 5. Static vs Dynamic Provisioning

### Static Provisioning

An administrator manually creates PVs before users request storage.

Flow:

Admin creates PV → User creates PVC → Kubernetes binds PVC to matching PV → Pod uses PVC.

### Dynamic Provisioning

Kubernetes automatically provisions storage when a PVC requests it through a StorageClass.

Flow:

PVC → StorageClass → CSI Driver → Actual Storage → PV → Bound PVC → Pod.

### Difference

| Static | Dynamic |
|---|---|
| PV created manually | PV created automatically |
| Admin manages storage beforehand | Provisioning happens on demand |
| Requires pre-created PV | Uses StorageClass |
| More manual work | Less manual work |

---

## 6. StorageClass

**Interview Definition:**

A StorageClass provides a way to define different classes of storage and describes how storage should be dynamically provisioned.

Simple meaning: StorageClass is a blueprint for creating storage.

### AWS EBS StorageClass Example

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

### Important StorageClass Fields

**1. provisioner**

Specifies which storage provisioner or CSI driver will create the storage.

Example: `ebs.csi.aws.com`

**2. parameters**

Defines storage-specific settings.

Example: `type: gp3`

**3. reclaimPolicy**

Defines what happens to the provisioned storage when its PVC is deleted.

**4. volumeBindingMode**

Controls when volume provisioning and binding happen.

Two types:

- Immediate
- WaitForFirstConsumer

### Immediate

Storage is provisioned or bound as soon as the PVC is created.

### WaitForFirstConsumer

Instead of creating or binding a PersistentVolume (PV) the moment a PersistentVolumeClaim (PVC) is created, Kubernetes holds off until a Pod referencing that PVC is scheduled onto a node.

**Why is this useful in AWS?**

EBS volumes are Availability Zone-specific. Waiting for Pod scheduling helps ensure the volume is provisioned in a compatible Availability Zone.

### Default StorageClass

If a PVC doesn't specify a StorageClass, Kubernetes can use the default StorageClass, if configured.

**Important:** Deleting a StorageClass does not automatically delete existing PVs and PVCs.

---

## 7. Access Modes

Access modes define how a storage volume can be mounted by nodes or Pods.

| Access Mode | Full Form | Meaning |
|---|---|---|
| RWO | ReadWriteOnce | Read-write mount from one node |
| ROX | ReadOnlyMany | Read-only mount from multiple nodes |
| RWX | ReadWriteMany | Read-write mount from multiple nodes |
| RWOP | ReadWriteOncePod | Read-write mount by one Pod |

### Important Interview Points

**RWO**
- One node can mount the volume in read-write mode.
- Multiple Pods on the same node may use it if supported.
- It does NOT mean only one Pod.

**ROX**
- Multiple nodes can mount the volume in read-only mode.

**RWX**
- Multiple nodes can mount the volume in read-write mode.
- Example: AWS EFS.

**RWOP**
- Only one Pod can mount the volume in read-write mode across the cluster.
- Requires CSI support.

### AWS Examples

- AWS EBS: commonly RWO.
- AWS EFS: supports RWX.

**Remember:** Access mode support depends on the storage system and CSI driver.

---

## 8. Reclaim Policies

**Interview Definition:**

A reclaim policy defines what happens to a PersistentVolume and its underlying storage after its PVC is deleted.

### Types

#### A. Retain

- PVC is deleted.
- PV moves to Released.
- Underlying storage and data are retained.
- Admin must manually reclaim the PV before reuse.

Useful for important database data.

#### B. Delete

- PV deletion is requested.
- Dynamically provisioned underlying storage is also deleted when supported and successfully handled by the provisioner.

Be careful because data may be permanently lost.

#### C. Recycle

- Old basic volume-cleaning mechanism.
- Deprecated.
- Should not be used.

### Important

For dynamically provisioned PVs, the StorageClass reclaimPolicy determines the default policy.

---

## 9. StatefulSet Storage – volumeClaimTemplates

**Interview Definition:**

volumeClaimTemplates is a StatefulSet field that automatically creates a separate PersistentVolumeClaim for each Pod.

### Example

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql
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
          image: mysql:8
          volumeMounts:
            - name: mysql-data
              mountPath: /var/lib/mysql

  volumeClaimTemplates:
    - metadata:
        name: mysql-data
      spec:
        accessModes:
          - ReadWriteOnce
        storageClassName: gp3
        resources:
          requests:
            storage: 5Gi
```

### PVC Names

For three replicas, Kubernetes creates:

- mysql-data-mysql-0
- mysql-data-mysql-1
- mysql-data-mysql-2

Naming pattern:

`<template-name>-<statefulset-name>-<ordinal>`

Each Pod receives its own PVC.

Total requested storage = 3 × 5Gi = 15Gi.

### What happens when a Pod is deleted?

- StatefulSet recreates the Pod.
- It gets the same ordinal identity.
- It normally reuses its existing PVC.
- Existing data remains available if the storage is healthy and accessible.

### What happens when StatefulSet is deleted?

By default, Pods are deleted but PVCs created through volumeClaimTemplates are retained.

### PVC Retention Policy

```yaml
spec:
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain
    whenScaled: Retain
```

Both Retain settings are defaults.

- Retain: PVC remains.
- Delete: PVC is deleted according to the selected lifecycle policy.

**Remember:** PV reclaim policy determines what happens to underlying storage after the PVC is deleted.

### Deployment vs StatefulSet Storage

| Deployment | StatefulSet |
|---|---|
| Pods are generally interchangeable | Pods have stable identities |
| No automatic per-replica PVC creation through a template | volumeClaimTemplates creates separate PVCs |
| Storage must be configured separately | Each replica can get its own storage |

---

## 10. CSI – Container Storage Interface

**Interview Definition:**

CSI is a standard interface that allows Kubernetes to communicate with external storage systems through CSI drivers.

Simple meaning: CSI connects Kubernetes with external storage providers.

### Examples

- AWS EBS CSI Driver
- AWS EFS CSI Driver
- Azure Disk CSI Driver
- Google Persistent Disk CSI Driver

### Why do we need CSI?

- Standard integration with different storage systems.
- Storage vendors can develop their own drivers.
- Independent driver maintenance and upgrades.
- Support for operations such as provisioning, attaching, mounting, snapshots and expansion, if supported.

### Important CSI Components

**1. Controller Plugin**

Responsible for controller-side storage operations, such as:
- Creating volumes.
- Deleting volumes.
- Attaching volumes.
- Creating snapshots.
- Expanding volumes.

**2. Node Plugin**

Responsible for node-side operations, such as:
- Mounting volumes.
- Unmounting volumes.
- Making storage accessible to Pods.

Simplified flow:

PVC → CSI Controller → CSI Node Plugin → Pod.

Exact operations depend on the driver and storage backend.

---

## 11. Volume Expansion

**Interview Definition:**

Volume expansion allows us to increase the size of an existing PVC without creating a new PVC, provided the StorageClass, CSI driver and storage backend support expansion.

### Step 1: Enable expansion

In StorageClass:

```yaml
allowVolumeExpansion: true
```

### Step 2: Increase PVC size

```bash
kubectl edit pvc mysql-pvc
```

Change:

```yaml
resources:
  requests:
    storage: 10Gi
```

Or use:

```bash
kubectl patch pvc mysql-pvc \
  -p '{"spec":{"resources":{"requests":{"storage":"10Gi"}}}}'
```

### Important Points

- StorageClass must allow expansion.
- CSI driver and storage backend must support expansion.
- PVC size can generally be increased, not decreased.
- Filesystem expansion may happen online or may require remounting, depending on the driver and filesystem.
- If allowVolumeExpansion is false, expansion through that StorageClass is not allowed. Enabling it later may permit expansion if all other requirements are satisfied.

---

## 12. Volume Snapshots

**Interview Definition:**

A VolumeSnapshot is a point-in-time copy of a storage volume that can be used for recovery or creating another volume.

### Three Important Resources

**1. VolumeSnapshot**

User request to create a snapshot.

**2. VolumeSnapshotClass**

Defines snapshot configuration, CSI driver and deletion policy.

**3. VolumeSnapshotContent**

Represents the actual snapshot in the storage backend.

### VolumeSnapshotClass Example

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshotClass
metadata:
  name: ebs-snapshot
driver: ebs.csi.aws.com
deletionPolicy: Delete
```

### VolumeSnapshot Example

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: mysql-snapshot
spec:
  volumeSnapshotClassName: ebs-snapshot
  source:
    persistentVolumeClaimName: mysql-pvc
```

### Snapshot Deletion Policy

- Delete: Underlying snapshot is deleted when its VolumeSnapshotContent is deleted.
- Retain: Underlying snapshot is preserved when its VolumeSnapshotContent is deleted.

### Restore PVC from Snapshot

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-restored-pvc
spec:
  storageClassName: gp3
  dataSource:
    name: mysql-snapshot
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```

This creates a new PVC using the snapshot as its source. It does not overwrite the original PVC.

### Prerequisites

- Volume snapshot CRDs.
- Snapshot controller.
- CSI driver with snapshot support.

---

## 13. Snapshot vs Backup

| Snapshot | Backup |
|---|---|
| Point-in-time copy of a volume | Broader data protection strategy |
| Often stored in the same cloud provider | Can be stored separately |
| Useful for quick volume recovery | Useful for long-term recovery and disaster protection |
| May be storage-specific | Can include database dumps, files and application data |

### Example

For a Student Registration Application:

1. Take periodic EBS snapshots.
2. Take database dumps using mysqldump.
3. Store database backups in a separate protected S3 location.
4. For regional disaster recovery, maintain backups in another AWS Region.

**Important:** A snapshot is not automatically an application-consistent database backup. Database consistency, retention and restore testing matter.

---

# 14. Kubernetes Storage Troubleshooting

## A. PVC stuck in Pending

**Meaning:** PVC is waiting for storage.

Common reasons:
- No matching PV.
- Incorrect or missing StorageClass.
- CSI driver issue.
- Provisioning failure.
- Availability Zone or volume binding issue.
- WaitForFirstConsumer waiting for a Pod.

Commands:

```bash
kubectl get pvc
kubectl describe pvc <pvc-name>
kubectl get storageclass
kubectl get pv
kubectl get pods -n kube-system
```

**Most important first command:**

`kubectl describe pvc <pvc-name>`

Check the Events section.

## B. PVC Bound but Pod Pending

PVC is successfully bound, but Pod cannot be scheduled.

Possible reasons:
- Insufficient CPU or memory.
- Availability Zone mismatch.
- Node selector or taint issues.
- Volume node affinity conflict.
- Node pod capacity reached.

Command:

```bash
kubectl describe pod <pod-name>
```

Check Events.

## C. Volume Mount Failure

PVC and PV may be bound, but the Pod cannot mount the volume.

Common reasons:
- Volume attachment failure.
- CSI Node Plugin problem.
- Permission or filesystem issue.
- Availability Zone mismatch.
- RWO volume already attached to another node.

Commands:

```bash
kubectl describe pod <pod-name>
kubectl get pvc
kubectl get volumeattachment
kubectl get pods -n kube-system
```

## D. PVC stuck in Terminating

Common reason: PVC protection finalizer.

Example:

```yaml
metadata:
  finalizers:
    - kubernetes.io/pvc-protection
```

**Purpose:** Prevents a PVC from being deleted while it is actively being used by a Pod.

Commands:

```bash
kubectl describe pvc <pvc-name>
kubectl get pvc <pvc-name> -o yaml
kubectl get pods -A
```

Once the PVC is no longer in use, Kubernetes can remove the finalizer and complete deletion.

## E. PV stuck in Released

Common reason: Reclaim policy is Retain.

- Previous PVC was deleted.
- PV still contains old data.
- PV is not automatically available for a new PVC.

Commands:

```bash
kubectl get pv
kubectl describe pv <pv-name>
```

Admin must manually reclaim or prepare the storage before reuse.

## F. PV stuck in Terminating

Possible reasons:
- PV protection finalizer.
- PVC still bound.
- CSI cleanup issue.
- Backend storage deletion issue.

Commands:

```bash
kubectl describe pv <pv-name>
kubectl get pv <pv-name> -o yaml
kubectl get pvc -A
```

Never remove finalizers without understanding why deletion is blocked.

## G. VolumeAttachment issue

VolumeAttachment represents a request to attach a storage volume to a node.

Commands:

```bash
kubectl get volumeattachment
kubectl describe volumeattachment <attachment-name>
```

Common issues:
- FailedAttachVolume.
- Multi-Attach error.
- AZ mismatch.
- CSI controller issue.
- Missing AWS IAM permissions.

---

# 15. Most Important Storage Commands

| Command | Purpose |
|---|---|
| kubectl get pv | List PersistentVolumes |
| kubectl get pvc | List PersistentVolumeClaims |
| kubectl describe pv NAME | Inspect PV details |
| kubectl describe pvc NAME | Inspect PVC details and Events |
| kubectl get sc | List StorageClasses |
| kubectl describe sc NAME | Inspect StorageClass |
| kubectl get volumeattachment | List VolumeAttachments |
| kubectl get volumesnapshot | List snapshots |
| kubectl get volumesnapshotclass | List snapshot classes |
| kubectl get volumesnapshotcontent | List snapshot contents |
| kubectl get pods -n kube-system | Check system and CSI Pods |
| kubectl describe pod NAME | Troubleshoot scheduling and mounting |

---

# 16. Important Interview Questions

### Q1. Why do we need Persistent Storage in Kubernetes?

Containers are ephemeral, so persistent storage preserves important application data even when containers or Pods are recreated.

### Q2. What is the difference between PV and PVC?

PV represents the actual storage resource, whereas PVC is a request for storage.

### Q3. What is Dynamic Provisioning?

Dynamic Provisioning automatically creates storage when a PVC requests it through a StorageClass.

### Q4. What is StorageClass?

StorageClass defines how storage should be dynamically provisioned.

### Q5. What is WaitForFirstConsumer?

It delays volume provisioning or binding until a Pod using the PVC is scheduled onto a node.

### Q6. Difference between RWO and RWOP?

RWO allows read-write mounting from one node. RWOP restricts read-write mounting to one Pod.

### Q7. Difference between Retain and Delete?

Retain preserves underlying storage after PVC deletion. Delete requests deletion of dynamically provisioned storage when supported.

### Q8. Why does StatefulSet use volumeClaimTemplates?

It creates a separate PVC for every StatefulSet Pod, providing dedicated persistent storage.

### Q9. What is CSI?

CSI is a standard interface that allows Kubernetes to integrate with external storage systems through drivers.

### Q10. Can we increase PVC size?

Yes, if StorageClass allows expansion and the CSI driver and storage backend support it.

### Q11. Difference between Snapshot and Backup?

Snapshot is a point-in-time copy of a volume, while backup is a broader strategy for protecting data and recovering from failures.

### Q12. How do you troubleshoot a Pending PVC?

First use `kubectl describe pvc` and inspect Events. Then check StorageClass, PV availability, CSI driver and provisioning errors.

### Q13. What happens when we delete a StatefulSet Pod?

StatefulSet recreates it with the same identity and normally reuses its existing PVC.

### Q14. What is VolumeAttachment?

It is a Kubernetes resource that represents a request to attach a volume to a particular node.

---

# 17. Final Revision – Remember These Points

1. Container writable layer is ephemeral.
2. emptyDir is deleted when its Pod is removed.
3. PV represents actual storage.
4. PVC requests storage.
5. StorageClass defines dynamic provisioning.
6. Dynamic Provisioning creates PV automatically.
7. WaitForFirstConsumer helps with topology-aware provisioning.
8. RWO means one node, not one Pod.
9. RWOP means one Pod.
10. Retain preserves underlying storage.
11. StatefulSet volumeClaimTemplates creates one PVC per replica.
12. CSI connects Kubernetes with external storage.
13. Volume expansion requires driver and backend support.
14. Snapshot is a point-in-time copy.
15. PVC protection prevents deletion while PVC is in use.
16. Released PV requires manual reclamation.
17. VolumeAttachment helps manage volume attachment to nodes.
18. `kubectl describe pvc` is a key first troubleshooting command.

**End of Kubernetes Storage Notes.**

