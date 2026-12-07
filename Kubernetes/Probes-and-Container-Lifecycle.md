# Kubernetes Probes and Container Lifecycle

## 1. What are Probes in Kubernetes?

A Probe is a health-check mechanism used by Kubernetes to monitor containers running inside Pods.

Probes help Kubernetes determine:
- Whether an application is running properly.
- Whether an application is ready to receive traffic.
- Whether an application has completed startup.

Kubernetes provides three types of probes:

1. Liveness Probe
2. Readiness Probe
3. Startup Probe

---

## 2. Liveness Probe

### Definition (Interview Ready)

A Liveness Probe checks whether a container is still running properly. If the probe fails repeatedly, Kubernetes restarts the affected container.

### Example

Suppose a Spring Boot application becomes stuck and stops responding.

- Container is still running.
- Application is not responding.
- Liveness Probe detects the failure.
- Kubernetes restarts the container.

### Important Points

- Detects unhealthy or stuck applications.
- Restarts the affected container after consecutive failures.
- Does not directly remove the Pod from Service endpoints.
- Helps recover from application failures.

---

## 3. Readiness Probe

### Definition (Interview Ready)

A Readiness Probe checks whether a container is ready to receive incoming traffic.

If the probe fails, Kubernetes marks the Pod as NotReady and removes it from the Service's ready endpoints.

When the probe succeeds again, the Pod becomes Ready and can receive traffic.

### Example

Suppose an application takes 30 seconds to connect to its database.

During initialization:

- Container is running.
- Application is not ready.
- Readiness Probe fails.
- Kubernetes stops sending normal Service traffic to that Pod.
- Once the application becomes ready, traffic is sent again.

### Important Points

- Controls application traffic.
- Does not restart the container.
- Marks the Pod NotReady when the probe fails.
- Useful during application initialization and temporary dependency failures.

---

## 4. Startup Probe

### Definition (Interview Ready)

A Startup Probe checks whether an application inside a container has successfully started.

It protects slow-starting applications from being restarted by Liveness Probe before initialization is complete.

### Example

Suppose a Java application takes 120 seconds to start.

Without Startup Probe:
- Liveness Probe starts checking too early.
- Application has not finished initialization.
- Liveness Probe fails repeatedly.
- Kubernetes may restart the container.

With Startup Probe:
- Kubernetes waits for Startup Probe to succeed.
- Liveness and Readiness checks remain disabled until startup succeeds.
- Once startup succeeds, the other probes begin.

### Important Points

- Designed for slow-starting applications.
- Protects applications from premature restarts.
- Liveness and Readiness probes are disabled until Startup Probe succeeds.
- If Startup Probe fails repeatedly, Kubernetes restarts the container.

---

## 5. Difference Between All Three Probes

| Feature | Liveness | Readiness | Startup |
|---|---|---|---|
| Purpose | Check application health | Check traffic readiness | Check startup completion |
| Failure action | Restart container | Stop normal Service traffic | Eventually restart container |
| Removes from Service endpoints | No, not directly | Yes | No, not directly |
| Best use | Stuck applications | Traffic management | Slow startup |

Remember:

- Liveness: Should Kubernetes restart this container?
- Readiness: Should Kubernetes send traffic to this Pod?
- Startup: Has the application finished starting?

---

## 6. Probe Mechanisms

Kubernetes supports three main mechanisms for performing health checks.

### A. HTTP GET

Kubernetes sends an HTTP request to a specified endpoint.

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
```

If the HTTP response status is between 200 and 399, the probe succeeds.

### B. TCP Socket

Kubernetes checks whether a TCP connection can be established on the specified port.

```yaml
livenessProbe:
  tcpSocket:
    port: 8080
```

If the connection succeeds, the probe succeeds.

### C. Exec

Kubernetes executes a command inside the container.

```yaml
livenessProbe:
  exec:
    command:
      - cat
      - /tmp/healthy
```

- Exit code 0 = Success.
- Non-zero exit code = Failure.

---

## 7. Important Probe Configuration Parameters

| Parameter | Meaning |
|---|---|
| initialDelaySeconds | Time to wait before the first probe |
| periodSeconds | Interval between probe checks |
| timeoutSeconds | Maximum time allowed for a probe |
| failureThreshold | Consecutive failures required to trigger failure action |
| successThreshold | Consecutive successes required to recover from failure |

### Example

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 3
  successThreshold: 2
```

Explanation:

- Wait 10 seconds before the initial check.
- Perform checks approximately every 5 seconds.
- Allow 2 seconds for each check.
- After 3 consecutive failures, mark the Pod NotReady.
- Require 2 consecutive successes to mark it Ready again.

### Important Interview Points

1. failureThreshold means consecutive failures, not total failures throughout the container's lifetime.
2. successThreshold means consecutive successful checks.
3. For Liveness and Startup probes, successThreshold must be 1.
4. Readiness Probe supports successThreshold greater than 1.
5. Probe timing is subject to scheduling and execution delays.

---

## 8. Example Deployment With All Three Probes

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: springboot-app

spec:
  replicas: 2

  selector:
    matchLabels:
      app: springboot-app

  template:
    metadata:
      labels:
        app: springboot-app

    spec:
      containers:
        - name: springboot
          image: my-springboot-app:v1

          ports:
            - containerPort: 8080

          startupProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            periodSeconds: 10
            failureThreshold: 15

          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 10

          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            periodSeconds: 5
```

Note: Spring Boot Actuator and the corresponding health groups must be configured for these endpoints.

Startup Probe allows approximately 150 seconds of startup checking.

Once Startup Probe succeeds, Liveness and Readiness probes become active.

---

# PART 2: CONTAINER LIFECYCLE

## 9. What is Container Lifecycle?

### Definition (Interview Ready)

Container Lifecycle refers to the different stages and events that a container goes through from its creation until its termination inside a Kubernetes Pod.

Kubernetes provides lifecycle hooks to execute specific actions during container lifecycle events.

There are two main lifecycle hooks:

1. PostStart
2. PreStop

---

## 10. PostStart Hook

### Definition

PostStart is a lifecycle hook that executes immediately after a container is created.

### Use Cases

- Run initialization commands.
- Create required directories.
- Perform basic setup tasks.

Example:

```yaml
lifecycle:
  postStart:
    exec:
      command:
        - sh
        - -c
        - "echo Container Started"
```

Important: PostStart does not guarantee execution before the container ENTRYPOINT or application process starts.

---

## 11. PreStop Hook

### Definition

PreStop is a lifecycle hook that executes immediately before a container is terminated.

### Use Cases

- Finish ongoing requests.
- Perform cleanup operations.
- Stop accepting new requests.
- Prepare the application for shutdown.

Example:

```yaml
lifecycle:
  preStop:
    exec:
      command:
        - sh
        - -c
        - "sleep 10"
```

Important Points:

- PreStop runs before the container receives its normal termination signal.
- PreStop execution time is included in the termination grace period.
- It does not guarantee that all ongoing requests will finish.

---

## 12. Lifecycle Hooks YAML Example

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: lifecycle-demo

spec:
  containers:
    - name: nginx
      image: nginx

      lifecycle:

        postStart:
          exec:
            command:
              - sh
              - -c
              - "echo Container Started"

        preStop:
          exec:
            command:
              - sh
              - -c
              - "sleep 10"
```

---

## 13. Graceful Shutdown

### Definition

Graceful Shutdown is the process of stopping an application safely without abruptly interrupting ongoing operations.

### Example

Suppose Kubernetes terminates a Pod during a rolling update.

The application is processing multiple requests.

Instead of killing the container immediately, Kubernetes gives it time to finish its work.

### General Termination Flow

1. Pod termination begins.
2. Pod is marked for termination and endpoint updates happen concurrently.
3. PreStop hook executes, if configured.
4. Container receives SIGTERM.
5. Application performs graceful shutdown.
6. If the grace period expires, Kubernetes forcefully terminates the container using SIGKILL.

---

## 14. terminationGracePeriodSeconds

### Definition

terminationGracePeriodSeconds specifies how much time Kubernetes gives a Pod to terminate gracefully before forcefully terminating its containers.

Default value: 30 seconds.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: graceful-demo

spec:
  terminationGracePeriodSeconds: 60

  containers:
    - name: nginx
      image: nginx
```

Here, Kubernetes provides up to 60 seconds for graceful termination.

Important Points:

- Default is 30 seconds.
- PreStop execution time is included.
- If the grace period expires, remaining containers are forcefully terminated.
- Applications should handle SIGTERM properly.

---

## 15. SIGTERM vs SIGKILL

| SIGTERM | SIGKILL |
|---|---|
| Requests graceful termination | Forcefully terminates process |
| Can be handled by application | Cannot be caught or ignored |
| Allows cleanup operations | Does not allow normal cleanup |
| Normally sent first | Used after grace period expires |

Interview Definition:

SIGTERM requests a process to terminate gracefully, whereas SIGKILL immediately forcefully terminates a process.

---

# PART 3: RESTART POLICY

## 16. What is restartPolicy?

### Definition

restartPolicy defines when Kubernetes should restart a container after it exits.

Kubernetes supports three restart policies:

### A. Always

Restarts the container whenever it exits, regardless of exit code.

Default for Pods created by Deployments, StatefulSets and DaemonSets.

### B. OnFailure

Restarts the container only when it exits with a non-zero exit code.

Commonly used with Jobs.

### C. Never

Kubernetes does not restart the container after it exits.

Can be used with Jobs.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: restart-demo

spec:
  restartPolicy: OnFailure

  containers:
    - name: app
      image: busybox
      command: ["sh", "-c", "exit 1"]
```

Important:

- Deployment, StatefulSet and DaemonSet Pods use Always.
- Job Pods can use OnFailure or Never.
- A Pod's restartPolicy is not a setting for independently choosing different restart policies for different containers.

---

# PART 4: CRASHLOOPBACKOFF

## 17. What is CrashLoopBackOff?

### Definition (Interview Ready)

CrashLoopBackOff is a Kubernetes status indicating that a container is repeatedly crashing and Kubernetes is delaying subsequent restart attempts using exponential backoff.

### Example

Suppose a Spring Boot application has incorrect database credentials.

1. Container starts.
2. Application crashes.
3. Kubernetes attempts to restart it.
4. Application crashes again.
5. Kubernetes increases the delay between restart attempts.

This repeated behaviour results in CrashLoopBackOff.

### Common Reasons

- Incorrect application configuration.
- Database connection failures.
- Missing environment variables.
- Incorrect startup commands.
- Application bugs.
- Liveness Probe failures.
- Missing dependencies.

### Troubleshooting Commands

Check Pod status:

```bash
kubectl get pods
```

Describe the Pod:

```bash
kubectl describe pod <pod-name>
```

Check current logs:

```bash
kubectl logs <pod-name>
```

Check previous container logs:

```bash
kubectl logs <pod-name> --previous
```

Check logs of a specific container:

```bash
kubectl logs <pod-name> -c <container-name>
```

Check events:

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

Important interview tip:

When troubleshooting CrashLoopBackOff, use kubectl describe pod and kubectl logs --previous to identify why the container crashed.

---

# PART 5: TROUBLESHOOTING AND PRODUCTION BEST PRACTICES

## 18. Common Probe Mistakes

| Mistake | Possible Result |
|---|---|
| Wrong port | Probe failure |
| Wrong HTTP path | Probe failure |
| Liveness too aggressive | Unnecessary restarts |
| No Startup Probe for slow applications | Premature restarts |
| Readiness checks only process existence | Traffic sent before application is ready |
| External database dependency in Liveness | Unnecessary restarts during database outage |

### Important Production Best Practice

Avoid making Liveness Probe depend on external services such as databases.

Why?

If the database goes down, Liveness Probe may fail and unnecessarily restart every application container.

Use:

- Liveness to detect an application that is stuck or unable to recover.
- Readiness to control whether the application should receive traffic.
- Startup to protect slow-starting applications.

Design health endpoints according to the actual application requirements.

---

## 19. Important Troubleshooting Commands

| Command | Purpose |
|---|---|
| kubectl get pods | Check Pod status |
| kubectl describe pod POD | Inspect events and probe failures |
| kubectl logs POD | View current logs |
| kubectl logs POD --previous | View previous container logs |
| kubectl get events --sort-by=.metadata.creationTimestamp | Inspect events |
| kubectl get endpoints SERVICE | Check Service endpoints |
| kubectl get endpointslices | Inspect EndpointSlices |
| kubectl exec -it POD -- sh | Enter a running container |

---

# PART 6: IMPORTANT INTERVIEW QUESTIONS

### Q1. What is the difference between Liveness and Readiness Probe?

Liveness checks whether a container is healthy and should continue running. Readiness checks whether the application is ready to receive traffic.

### Q2. Can we use all three probes together?

Yes. Startup, Liveness and Readiness probes can be configured together.

### Q3. Does Readiness Probe restart a container?

No. It only controls whether the Pod receives normal Service traffic.

### Q4. What happens when Liveness Probe fails?

After the configured failure threshold is reached, Kubernetes restarts the affected container.

### Q5. What happens if Startup Probe fails?

After the configured failure threshold is reached, Kubernetes restarts the container.

### Q6. What is CrashLoopBackOff?

It indicates repeated container crashes with increasing delays between restart attempts.

### Q7. What is the default termination grace period?

30 seconds.

### Q8. What is the difference between SIGTERM and SIGKILL?

SIGTERM requests graceful termination, while SIGKILL forcefully terminates the process.

### Q9. What is the difference between PostStart and PreStop?

PostStart executes after container creation, while PreStop executes before container termination.

### Q10. Will Kubernetes restart the entire Pod if one container's Liveness Probe fails?

No. Kubernetes restarts only the affected container. Other containers in the same Pod continue running.

### Q11. What happens when a Readiness Probe fails?

The Pod becomes NotReady and is removed from the Service's ready endpoints.

### Q12. Why do we use Startup Probe?

To give slow-starting applications enough time to initialize before Liveness and Readiness checks begin.

### Q13. What is successThreshold?

It specifies the number of consecutive successful probe checks required to consider a previously failing probe successful again.

### Q14. What is failureThreshold?

It specifies the number of consecutive failures required before Kubernetes considers a probe failed.

### Q15. Does Kubernetes delete a Pod when a container crashes?

Not necessarily. Kubernetes can restart the affected container inside the existing Pod, depending on its restart policy and controller.

---

# PART 7: QUICK REVISION

| Concept | Remember |
|---|---|
| Liveness Probe | Restart container |
| Readiness Probe | Control traffic |
| Startup Probe | Check application startup |
| PostStart | After container creation |
| PreStop | Before container termination |
| Graceful Shutdown | Safely stop application |
| terminationGracePeriodSeconds | Time allowed for graceful termination |
| SIGTERM | Graceful termination request |
| SIGKILL | Forceful termination |
| Always | Restart whenever container exits |
| OnFailure | Restart after non-zero exit |
| Never | Do not restart container |
| CrashLoopBackOff | Repeated crashes with backoff |

## Final Interview Tip

Remember these three questions:

1. Should I restart the container? → Liveness.
2. Should I send traffic to the Pod? → Readiness.
3. Has my application finished starting? → Startup.

If you understand these three differences, you have a strong foundation for Kubernetes Probes interviews.

**End of Notes – Kubernetes Probes and Container Lifecycle**
