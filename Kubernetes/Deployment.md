# Kubernetes Deployment – Complete Interview Notes

## 1. What is Deployment in Kubernetes?

A **Deployment** is a Kubernetes workload resource that manages and maintains multiple replicas of Pods using ReplicaSets.

It ensures that the desired number of Pods are running at all times.

It also provides features such as:

- Scaling
- Self-healing through ReplicaSets
- Rolling updates
- Rollbacks
- Application version management

### Interview-ready definition

"A Deployment is a Kubernetes workload resource used to manage and maintain the desired number of application Pods. It manages ReplicaSets and provides features like scaling, rolling updates, and rollbacks, helping us deploy and manage applications reliably."

---

## 2. Why do we use Deployments?

Suppose we have an application running inside a Pod.

If we create a Pod directly:

- Kubernetes does not automatically recreate that Pod if it is deleted.
- Managing multiple Pods manually becomes difficult.
- Application updates and rollbacks become harder.

Using a Deployment:

- Kubernetes maintains the desired number of replicas.
- Failed or deleted Pods are replaced.
- We can scale applications easily.
- We can update application versions.
- We can roll back to previous versions.

**Real-world example:**

Suppose an e-commerce application receives thousands of requests.

Instead of running one application Pod, we create a Deployment with 3 replicas.

If one Pod fails, Kubernetes creates a replacement through its ReplicaSet.

---

## 3. Deployment Architecture

The relationship between Deployment, ReplicaSet, and Pods:

```text
             Deployment
                  |
                  |
              ReplicaSet
                  |
          -----------------
          |       |       |
        Pod-1   Pod-2   Pod-3
```

### Deployment

- Manages ReplicaSets.
- Controls application updates.
- Provides scaling and rollback capabilities.

### ReplicaSet

- Maintains the desired number of Pod replicas.
- Creates replacement Pods when the actual number is lower than the desired number.

### Pod

- The smallest deployable unit in Kubernetes.
- Contains one or more containers.
- Runs the application.

**Important interview point:**

Deployment → ReplicaSet → Pods

A Deployment does not directly create Pods. It creates a ReplicaSet, which creates and maintains the Pods.

---

## 4. Deployment YAML Example

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: web

spec:
  replicas: 3

  selector:
    matchLabels:
      app: web

  template:
    metadata:
      labels:
        app: web

    spec:
      containers:
        - name: web
          image: nginx:1.27

          ports:
            - containerPort: 80
```

### Explanation of each field

| Field | Explanation |
|---|---|
| `apiVersion` | Kubernetes API version |
| `kind` | Specifies the resource type |
| `metadata` | Contains resource information |
| `name` | Deployment name |
| `spec` | Defines the desired state |
| `replicas` | Desired number of Pods |
| `selector` | Identifies Pods managed by the Deployment |
| `matchLabels` | Matches Pods with specific labels |
| `template` | Defines the Pod template |
| `labels` | Labels assigned to created Pods |
| `containers` | Defines containers inside the Pod |
| `name` | Container name |
| `image` | Container image |
| `containerPort` | Port exposed by the container |

### Important concept: Selector and Labels

The Deployment selector must match the labels in the Pod template.

For example:

```yaml
selector:
  matchLabels:
    app: web
```

And:

```yaml
template:
  metadata:
    labels:
      app: web
```

Both use `app: web`.

**Interview point:** If the selector does not match the Pod template labels, Kubernetes rejects the Deployment configuration.

---

## 5. How Deployment Works

Suppose we create a Deployment with:

```yaml
replicas: 3
```

Execution flow:

1. We create a Deployment using a YAML file.
2. Kubernetes creates the Deployment resource.
3. The Deployment creates a ReplicaSet.
4. The ReplicaSet creates 3 Pods.
5. Kubernetes continuously reconciles the actual state with the desired state.
6. If a Pod is deleted or fails, the ReplicaSet creates a replacement.
7. If we update the application image, the Deployment manages the rollout.

### Desired State vs Actual State

**Desired state:** What we want Kubernetes to maintain.

**Actual state:** What is currently running in the cluster.

Example:

- Desired replicas = 3
- Actual replicas = 2

The ReplicaSet detects the difference and creates another Pod.

---

## 6. Scaling in Kubernetes Deployment

Scaling means increasing or decreasing the number of application replicas.

Example:

Initially:

```yaml
replicas: 3
```

To scale to 5 replicas:

```bash
kubectl scale deployment web --replicas=5
```

To verify:

```bash
kubectl get deployments
kubectl get pods
```

To scale down:

```bash
kubectl scale deployment web --replicas=2
```

### Important interview point

Scaling increases or decreases the desired number of Pods.

**Important:** The `kubectl scale` command changes the live Deployment configuration. It does not automatically update the original YAML file. Applying an unchanged YAML file later may restore the replica count written in that file.

---

## 7. Updating an Application Image

Suppose the current image is:

```yaml
image: nginx:1.27
```

We want to update it to:

```yaml
image: nginx:1.28
```

We can use:

```bash
kubectl set image deployment/web web=nginx:1.28
```

Here:

- `deployment/web` = Deployment name.
- `web` = Container name.
- `nginx:1.28` = New image version.

Check rollout:

```bash
kubectl rollout status deployment/web
```

Kubernetes updates the Deployment's Pod template and starts a new rollout.

---

## 8. Deployment Strategies

Deployment strategies define how Kubernetes replaces existing Pods with new Pods.

Kubernetes Deployment supports two built-in strategies:

### A. RollingUpdate

RollingUpdate gradually replaces old Pods with new Pods.

Example:

We have 3 Pods running version 1.

We update the application to version 2.

Kubernetes gradually creates new Pods and terminates old Pods according to the rollout configuration.

Advantages:

- Minimizes application downtime.
- Does not terminate all existing Pods at once.
- Supports controlled application updates.

### B. Recreate

In the Recreate strategy:

1. Existing Pods are terminated.
2. New Pods are created with the updated application version.

Advantages:

- Simple update mechanism.
- Avoids running old and new versions simultaneously.

Disadvantage:

- Application downtime can occur during the update.

### YAML example

RollingUpdate:

```yaml
spec:
  strategy:
    type: RollingUpdate
```

Recreate:

```yaml
spec:
  strategy:
    type: Recreate
```

### Interview question: What is the difference between RollingUpdate and Recreate?

"RollingUpdate gradually replaces old Pods with new Pods, helping minimize downtime. Recreate terminates all existing Pods before creating new Pods, which can cause application downtime."

---

## 9. Other Application Deployment and Traffic Strategies

These are broader rollout or traffic-management patterns. They are not additional built-in values of Kubernetes Deployment's `spec.strategy.type`.

### A. Blue-Green Deployment

Two separate application environments are maintained:

- Blue = Current production version.
- Green = New application version.

Execution:

1. Blue is serving production traffic.
2. Deploy the new version in Green.
3. Test Green.
4. Switch production traffic from Blue to Green.
5. Keep Blue available for rollback.

**Advantage:** Fast rollback by switching traffic back.

**Disadvantage:** Requires additional infrastructure resources.

### B. Canary Deployment

A new application version is gradually exposed to a small percentage of users.

Example:

- 90% traffic → Old version.
- 10% traffic → New version.

If the new version works correctly, gradually increase its traffic.

If errors occur, route traffic back to the old version.

**Advantage:** Reduces the risk of releasing a new application version.

**Disadvantage:** Requires traffic-splitting capabilities, often through an ingress controller, service mesh, or another traffic-management tool.

### C. A/B Testing

A/B testing sends different application versions to different user groups to compare their performance or user experience.

Example:

- Group A → Version 1.
- Group B → Version 2.

We compare metrics such as user engagement and conversion rates.

**Important:** A/B testing is focused on comparing user experiences, not simply gradually releasing a new version.

### D. Shadow Deployment

In Shadow Deployment, production requests are copied or mirrored to a new application version.

- Original application handles the real request.
- New application receives a copy of the request.
- New application responses are not returned to the user.
- We compare behavior and performance.

**Advantage:** Tests a new version using real production traffic without exposing its responses to users.

**Important:** Be careful with database writes and external side effects because mirrored requests can cause duplicate operations.

### Comparison

| Strategy | Main purpose |
|---|---|
| RollingUpdate | Gradually replace old Pods |
| Recreate | Replace all old Pods |
| Blue-Green | Switch between two environments |
| Canary | Gradually expose a new version |
| A/B Testing | Compare different user experiences |
| Shadow | Test a new version using mirrored traffic |

---

## 10. Rollout and Rollback

### What is Rollout?

A rollout is the process of updating an application's Deployment to a new version.

Example:

Updating:

```yaml
image: nginx:1.27
```

To:

```yaml
image: nginx:1.28
```

### Check rollout status

```bash
kubectl rollout status deployment/web
```

### View rollout history

```bash
kubectl rollout history deployment/web
```

### Roll back to the previous revision

```bash
kubectl rollout undo deployment/web
```

### Roll back to a specific revision

```bash
kubectl rollout undo deployment/web --to-revision=2
```

### Pause a rollout

```bash
kubectl rollout pause deployment/web
```

### Resume a rollout

```bash
kubectl rollout resume deployment/web
```

**Interview-ready answer:**

"Rollout is the process of updating an application to a new version. If the new version causes problems, we can use `kubectl rollout undo` to return to a previous Deployment revision."

**Important:** A rollback restores the previous Deployment Pod template. It does not automatically reverse database changes or other external side effects.

---

## 11. Important Kubernetes Deployment Commands

### Create or update Deployment

```bash
kubectl apply -f deployment.yaml
```

### List Deployments

```bash
kubectl get deployments
```

### Get detailed Deployment information

```bash
kubectl describe deployment web
```

### List ReplicaSets

```bash
kubectl get replicasets
```

### List Pods

```bash
kubectl get pods
```

### Scale Deployment

```bash
kubectl scale deployment web --replicas=5
```

### Update container image

```bash
kubectl set image deployment/web web=nginx:1.28
```

### Check rollout status

```bash
kubectl rollout status deployment/web
```

### View rollout history

```bash
kubectl rollout history deployment/web
```

### Roll back Deployment

```bash
kubectl rollout undo deployment/web
```

### Delete Deployment

```bash
kubectl delete deployment web
```

### Check available resource fields and documentation

```bash
kubectl explain deployment
kubectl explain deployment.spec
kubectl explain deployment.spec.strategy
```

### Apply YAML with server-side validation without saving the resource

```bash
kubectl apply --dry-run=server -f deployment.yaml
```

---

## 12. Probes – Application Health Checks

Kubernetes uses probes to check the health and availability of containers.

There are three main types:

### A. Liveness Probe

Checks whether the application is still functioning.

If the liveness probe fails repeatedly, Kubernetes restarts the container.

**Example:**

An application becomes stuck and stops responding. The liveness probe detects the failure and Kubernetes restarts the container.

**Remember:** Liveness = Should Kubernetes restart the container?

### B. Readiness Probe

Checks whether the application is ready to accept incoming traffic.

If the readiness probe fails:

- The Pod is marked NotReady.
- The Pod is removed from the Service's ready endpoints.
- The container is not restarted just because readiness failed.

**Example:**

An application is still initializing. Kubernetes should not send production traffic to it until it is ready.

**Remember:** Readiness = Should this Pod receive traffic?

### C. Startup Probe

Checks whether an application has successfully started.

It is useful for applications that take a long time to initialize.

Until the startup probe succeeds, Kubernetes does not run the liveness and readiness probes for that container.

**Remember:** Startup = Has the application started?

### Comparison

| Feature | Liveness | Readiness | Startup |
|---|---|---|---|
| Purpose | Check if app is functioning | Check if app can receive traffic | Check if app has started |
| Failure result | Container restart after threshold | Pod stops receiving Service traffic | Startup checks continue; container may restart after threshold |
| Used for | Recovery | Traffic control | Slow-starting apps |

### Probe methods

Kubernetes supports these probe mechanisms:

1. `httpGet` – Sends an HTTP request to an endpoint.
2. `tcpSocket` – Checks whether a TCP connection can be established.
3. `exec` – Executes a command inside the container.

For an `exec` probe, exit code 0 means success.

### YAML example

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-probes

spec:
  replicas: 2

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
          image: nginx:1.27

          ports:
            - containerPort: 80

          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 10

          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 5
```

### Important probe configuration fields

| Field | Meaning |
|---|---|
| `httpGet` | Performs an HTTP health check |
| `path` | Endpoint to check |
| `port` | Port used for the check |
| `initialDelaySeconds` | Delay before the first probe |
| `periodSeconds` | Interval between probes |
| `timeoutSeconds` | Time allowed for a probe to respond |
| `failureThreshold` | Consecutive failures before the probe is considered failed |
| `successThreshold` | Consecutive successes needed to mark the probe successful |

---

## 13. Frequently Asked Kubernetes Deployment Interview Questions

### Q1. What is Deployment in Kubernetes?

A Deployment is a workload resource that manages ReplicaSets and maintains the desired number of application Pods. It provides scaling, rolling updates, and rollback capabilities.

### Q2. Why do we use Deployment instead of creating Pods directly?

A Deployment provides automated Pod management, scaling, self-healing through ReplicaSets, rolling updates, and rollback capabilities.

### Q3. What is the relationship between Deployment, ReplicaSet, and Pod?

A Deployment manages ReplicaSets, and ReplicaSets manage Pods.

### Q4. What happens if a Pod gets deleted?

The ReplicaSet detects that the actual number of Pods is below the desired number and creates a replacement Pod.

### Q5. What is the difference between Deployment and ReplicaSet?

A ReplicaSet maintains the desired number of Pod replicas. A Deployment manages ReplicaSets and provides features such as rolling updates and rollbacks.

### Q6. What is the difference between Pod and Deployment?

A Pod is the smallest deployable unit in Kubernetes. A Deployment manages Pods through ReplicaSets and provides scaling, self-healing, rolling updates, and rollback capabilities.

### Q7. How do you scale a Deployment?

We can use:

```bash
kubectl scale deployment web --replicas=5
```

### Q8. How do you update an application image?

We can use:

```bash
kubectl set image deployment/web web=nginx:1.28
```

Alternatively, update the image in the YAML file and apply it using `kubectl apply`.

### Q9. What happens if an updated Deployment fails?

We can check rollout status, Pod status, logs, and events to identify the issue. If necessary, we can roll back using:

```bash
kubectl rollout undo deployment/web
```

### Q10. What are the Deployment strategies supported by Kubernetes?

Kubernetes Deployment supports RollingUpdate and Recreate as built-in strategies.

### Q11. What is the difference between RollingUpdate and Recreate?

RollingUpdate gradually replaces old Pods with new Pods. Recreate terminates existing Pods before creating new ones, which may cause downtime.

### Q12. Does a Deployment directly create Pods?

No. A Deployment creates and manages a ReplicaSet, which creates and maintains the Pods.

### Q13. What happens when the number of actual Pods is less than the desired replicas?

The ReplicaSet creates additional Pods to reach the desired number.

### Q14. What is a rollout?

A rollout is the process of deploying an updated version of an application.

### Q15. What is rollback?

Rollback means returning a Deployment to a previous revision.

### Q16. What is the difference between liveness and readiness probes?

Liveness checks whether the container is functioning and can trigger a restart. Readiness checks whether the Pod can accept traffic and controls whether it receives traffic through a Service.

---

## 14. Scenario-Based Interview Questions

### Scenario 1: You deployed an application with 3 replicas, but one Pod was deleted. What happens?

**Answer:**

The ReplicaSet detects that the actual number of Pods is less than the desired number. It creates a replacement Pod to maintain 3 replicas.

### Scenario 2: You updated your application image, but the new version is not working. What will you do?

**Answer:**

First, I will check the Deployment rollout status, Pod status, logs, and events to identify the issue. If the new version is faulty, I will roll back to the previous revision using `kubectl rollout undo`.

### Scenario 3: Your application is running, but users cannot access it.

**Answer:**

I will check whether the Pods are Ready, inspect their readiness probes, verify the Service endpoints, and check the application logs and network configuration.

### Scenario 4: You want to update an application without stopping all existing Pods. Which strategy will you use?

**Answer:**

I will use the RollingUpdate strategy because it gradually replaces old Pods with new Pods and helps minimize downtime.

### Scenario 5: Your application takes a long time to start. How will you handle health checks?

**Answer:**

I will configure a startup probe to allow the application sufficient time to initialize before Kubernetes begins liveness and readiness checks.

---

## 15. Important Interview Revision – Quick Summary

| Topic | Remember |
|---|---|
| Deployment | Manages ReplicaSets |
| ReplicaSet | Maintains desired Pod count |
| Pod | Smallest deployable Kubernetes unit |
| Replicas | Desired number of Pods |
| Selector | Identifies managed Pods |
| Template | Defines the Pod configuration |
| RollingUpdate | Gradually replaces Pods |
| Recreate | Terminates old Pods before creating new ones |
| Rollout | Application update process |
| Rollback | Return to previous Deployment revision |
| Liveness | Restart container if unhealthy |
| Readiness | Control traffic to the Pod |
| Startup | Allow time for application initialization |
| Blue-Green | Switch between two environments |
| Canary | Gradually release to a small user group |
| A/B Testing | Compare user experiences |
| Shadow | Mirror production requests to a new version |

---

## 16. Commands I Should Be Able to Explain in an Interview

```bash
kubectl apply -f deployment.yaml

kubectl get deployments

kubectl describe deployment web

kubectl get replicasets

kubectl get pods

kubectl scale deployment web --replicas=5

kubectl set image deployment/web web=nginx:1.28

kubectl rollout status deployment/web

kubectl rollout history deployment/web

kubectl rollout undo deployment/web

kubectl rollout pause deployment/web

kubectl rollout resume deployment/web

kubectl delete deployment web

kubectl explain deployment
```

Do not just memorize these commands. Understand what each command does and when you would use it.

---

## 17. Topics to Complete Next

The following advanced Deployment topics are useful for interview preparation and are not yet covered in detail in these notes:

- `maxSurge` and `maxUnavailable`
- Deployment revision history and `revisionHistoryLimit`
- Deployment progress deadline and `progressDeadlineSeconds`
- Troubleshooting `ImagePullBackOff`, `CrashLoopBackOff`, and `ProgressDeadlineExceeded`
- Deployment selectors, labels, and immutable selector behavior in more depth

---

## Final Interview Tip

When an interviewer asks about Kubernetes Deployment, explain in this order:

1. Definition of Deployment.
2. Why Deployment is required.
3. Deployment → ReplicaSet → Pod architecture.
4. How Deployment maintains desired replicas.
5. RollingUpdate and Recreate strategies.
6. Scaling, image updates, and rollback commands.
7. Real-world example.

**Golden interview definition:**

"A Kubernetes Deployment is a declarative workload resource that manages ReplicaSets to maintain the desired state of application Pods. It supports scaling, rolling updates, and rollbacks, making application deployment and management easier and more reliable."
