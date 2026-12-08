# Kubernetes Ingress – Complete Notes

## 1. What is Ingress?

**Definition:**

Ingress is a Kubernetes API object that manages external HTTP and HTTPS access to services inside a Kubernetes cluster.

It allows us to access multiple applications using a single entry point through host-based and path-based routing.

### Simple Example

Suppose we have two applications:

- Student Application
- Admin Application

We can access both using one domain:

```text
https://example.com/student
https://example.com/admin
```

Ingress routes traffic to the correct Kubernetes Service.

---

## 2. Why do we need Ingress?

Without Ingress, we can expose applications using NodePort or LoadBalancer Services.

But if we have multiple applications, managing separate external access points can become difficult.

**Ingress provides:**

1. Single entry point for multiple applications.
2. Host-based routing.
3. Path-based routing.
4. HTTP and HTTPS access.
5. TLS/SSL termination support.
6. Centralized traffic management.

---

## 3. Ingress Architecture

### Traffic Flow

```text
             External User
                   |
                   |
              HTTP / HTTPS
                   |
                   v
             Ingress Controller
                   |
                   v
              Ingress Rules
                   |
          +--------+--------+
          |                 |
          v                 v
    Student Service    Admin Service
          |                 |
          v                 v
    Student Pod         Admin Pod
```

### Important Components

**1. Ingress Resource**

- Defines routing rules.
- Specifies hostnames and URL paths.
- Defines which Service receives the traffic.

**2. Ingress Controller**

- Implements the routing rules.
- Receives incoming traffic.
- Routes requests to the correct Kubernetes Services.

**Important:** Creating an Ingress resource alone does not make it work. We also need an Ingress Controller.

---

## 4. Types of Ingress Routing

### A. Host-Based Routing

Routes traffic based on the domain name.

Example:

```text
student.example.com  → Student Service
admin.example.com    → Admin Service
```

### B. Path-Based Routing

Routes traffic based on the URL path.

Example:

```text
example.com/student  → Student Service
example.com/admin    → Admin Service
```

---

## 5. What is IngressClass?

IngressClass identifies which Ingress Controller should manage an Ingress resource.

Example:

```yaml
spec:
  ingressClassName: nginx
```

Here, `nginx` is the IngressClass name.

To check available classes:

```bash
kubectl get ingressclass
```

---

## 6. Practical: Create Student and Admin Applications

### Step 1: Create Student Deployment

```bash
kubectl create deployment student-app --image=nginx
```

### Step 2: Create Admin Deployment

```bash
kubectl create deployment admin-app --image=nginx
```

### Step 3: Expose Student Application

```bash
kubectl expose deployment student-app \
  --name=student-service \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP
```

### Step 4: Expose Admin Application

```bash
kubectl expose deployment admin-app \
  --name=admin-service \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP
```

### Step 5: Verify Resources

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

---

## 7. Ingress YAML Configuration

Create a file:

`student-ingress.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: student-ingress

spec:
  ingressClassName: nginx

  rules:
  - host: student.example.com
    http:
      paths:

      - path: /student
        pathType: Prefix
        backend:
          service:
            name: student-service
            port:
              number: 80

      - path: /admin
        pathType: Prefix
        backend:
          service:
            name: admin-service
            port:
              number: 80
```

### Explanation

| Field | Meaning |
|---|---|
| `apiVersion` | Kubernetes API version |
| `kind` | Resource type |
| `metadata.name` | Ingress resource name |
| `ingressClassName` | Selects the Ingress Controller |
| `host` | Domain name |
| `path` | URL path |
| `pathType` | How Kubernetes matches the path |
| `service.name` | Destination Service |
| `service.port.number` | Destination Service port |

---

## 8. Path Types

Kubernetes supports three path types:

### 1. Exact

Matches the exact URL path.

Example:

```yaml
path: /student
pathType: Exact
```

Matches `/student`, but not `/student/profile`.

### 2. Prefix

Matches the specified path and its subpaths.

Example:

```yaml
path: /student
pathType: Prefix
```

Matches:

```text
/student
/student/profile
/student/dashboard
```

### 3. ImplementationSpecific

Matching behavior depends on the Ingress Controller implementation.

---

## 9. Apply and Verify Ingress

Apply YAML:

```bash
kubectl apply -f student-ingress.yaml
```

Check Ingress:

```bash
kubectl get ingress
```

Get detailed information:

```bash
kubectl describe ingress student-ingress
```

Check YAML:

```bash
kubectl get ingress student-ingress -o yaml
```

Delete Ingress:

```bash
kubectl delete -f student-ingress.yaml
```

---

## 10. Testing Ingress

We used KillerCoda with an NGINX Ingress Controller.

Our external hostname:

```text
1365241a6b6a2090-1-30811.papa.r.killercoda.com
```

Test Student Application:

```bash
curl -H "Host: 1365241a6b6a2090-1-30811.papa.r.killercoda.com" \
http://127.0.0.1:30811/student
```

Test Admin Application:

```bash
curl -H "Host: 1365241a6b6a2090-1-30811.papa.r.killercoda.com" \
http://127.0.0.1:30811/admin
```

The Host header is important because our Ingress rule matches that hostname.

---

## 11. What is Rewrite in Ingress?

Sometimes the incoming URL path needs to be changed before sending the request to the backend.

Example:

```text
Incoming request: /student
Backend request:  /
```

In our practical, we used the F5 NGINX Ingress Controller annotation:

```yaml
metadata:
  annotations:
    nginx.org/rewrites: "serviceName=student-service rewrite=/;serviceName=admin-service rewrite=/"
```

This tells the F5 NGINX controller to rewrite requests for the respective Services to `/`.

**Note:** Rewrite annotations are controller-specific. Different controllers may use different annotations and syntax.

---

## 12. Ingress vs NodePort vs LoadBalancer

| Feature | Ingress | NodePort | LoadBalancer |
|---|---|---|---|
| Purpose | HTTP/HTTPS routing | Exposes a port on nodes | External load balancer |
| Host routing | Yes | No, not natively | No, not natively |
| Path routing | Yes | No, not natively | No, not natively |
| Single entry point for multiple HTTP apps | Yes | Not by itself | Not by itself |
| TLS support | Yes, through controller | Application/controller dependent | Usually handled separately or through an additional proxy |

---

## 13. Important Commands

| Command | Purpose |
|---|---|
| `kubectl get ingress` | List Ingress resources |
| `kubectl describe ingress` | Detailed Ingress information |
| `kubectl get ingressclass` | List IngressClasses |
| `kubectl get pods -A` | List Pods in all namespaces |
| `kubectl get svc -A` | List Services in all namespaces |
| `kubectl apply -f file.yaml` | Apply Ingress YAML |
| `kubectl delete -f file.yaml` | Delete Ingress YAML |
| `kubectl logs deployment/nginx-ingress -n nginx-ingress` | Check controller logs |

---

## 14. Common Troubleshooting

### Problem 1: Ingress returns 404

Possible reasons:

- Incorrect hostname.
- Incorrect URL path.
- Incorrect backend Service name.
- Incorrect routing configuration.

Check:

```bash
kubectl describe ingress student-ingress
```

### Problem 2: Ingress Controller is not working

Check:

```bash
kubectl get pods -n nginx-ingress
kubectl logs deployment/nginx-ingress -n nginx-ingress
```

### Problem 3: Service has no endpoints

Check:

```bash
kubectl get endpoints
```

If endpoints are empty, check the Service selector and Pod labels.

### Problem 4: Ingress rejected due to missing host

Our F5 NGINX controller required a hostname because it was not configured to allow empty hosts.

Example error:

```text
spec.rules[0].host: Required value
```

Fix: Add a valid hostname under `spec.rules`.

---

## 15. HTTPS and TLS in Ingress

Ingress can also manage HTTPS traffic.

A TLS Secret stores the certificate and private key.

Example:

```yaml
spec:
  tls:
  - hosts:
    - student.example.com
    secretName: student-tls

  rules:
  - host: student.example.com
    http:
      paths:
      - path: /student
        pathType: Prefix
        backend:
          service:
            name: student-service
            port:
              number: 80
```

Create TLS Secret:

```bash
kubectl create secret tls student-tls \
  --cert=tls.crt \
  --key=tls.key
```

The Ingress Controller uses the certificate to handle HTTPS connections.

---

## 16. Interview Questions and Answers

**Q1. What is Kubernetes Ingress?**

Ingress is a Kubernetes API object that manages external HTTP and HTTPS access to Services inside a cluster.

**Q2. What is an Ingress Controller?**

An Ingress Controller implements Ingress rules and routes incoming traffic to the correct Services.

**Q3. Is Ingress a Service?**

No. Ingress is a Kubernetes API resource used to define HTTP and HTTPS routing rules.

**Q4. Can we create Ingress without an Ingress Controller?**

We can create the Ingress resource, but routing will not work without a controller implementing its rules.

**Q5. What is host-based routing?**

It routes requests based on the requested domain name.

**Q6. What is path-based routing?**

It routes requests based on the URL path.

**Q7. What is IngressClass?**

IngressClass identifies which Ingress Controller should handle an Ingress resource.

**Q8. What is TLS in Ingress?**

TLS enables secure HTTPS communication using certificates and private keys stored in a Kubernetes Secret.

**Q9. What is the difference between Ingress and Ingress Controller?**

Ingress defines the routing rules, while the Ingress Controller implements those rules and handles incoming traffic.

**Q10. Can one Ingress route traffic to multiple Services?**

Yes. One Ingress resource can define multiple host and path rules that route traffic to different Services.

---

## 17. Quick Revision

- Ingress = Defines HTTP/HTTPS routing rules.
- Ingress Controller = Implements the routing rules.
- IngressClass = Identifies the controller.
- Host-based routing = Routes using domain names.
- Path-based routing = Routes using URL paths.
- Prefix = Matches a path and its subpaths.
- Exact = Matches the exact path.
- TLS = Enables HTTPS.
- Rewrite = Changes the request path before forwarding.
- Backend = Kubernetes Service receiving the traffic.

**Remember:** Ingress is the traffic routing layer between external HTTP/HTTPS users and Kubernetes Services.
