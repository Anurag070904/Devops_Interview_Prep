# Kubernetes Ingress – Hands-on Project Notes

## 1. Project Overview

**Project Name:** Student and Admin Dashboard Routing Using Kubernetes Ingress

**Objective:** Deploy two separate web applications inside a Kubernetes cluster and expose both applications through a single external entry point using NGINX Ingress Controller and path-based routing.

### Applications

- Student Dashboard
- Admin Dashboard

Both applications use NGINX containers to serve their dashboard pages.

## 2. Technologies Used

- Kubernetes
- NGINX
- NGINX Ingress Controller
- Deployments
- Pods
- ClusterIP Services
- NodePort Service
- Ingress
- IngressClass
- YAML
- HTML and CSS
- Killercoda Playground

## 3. Project Architecture

```text
                    User / Browser
                          |
                          |
                   Public Killercoda URL
                          |
                          |
                    NodePort :30090
                          |
                          |
               NGINX Ingress Controller
                          |
                          |
                    Ingress Rules
                          |
                 Path-Based Routing
                    /          \
                   /            \
             /student          /admin
                 |                |
                 |                |
         student-service    admin-service
            (ClusterIP)       (ClusterIP)
                 |                |
                 |                |
           student-app        admin-app
              (Pod)              (Pod)
                 |                |
                 |                |
          Student Dashboard  Admin Dashboard
```

## 4. Complete Traffic Flow

1. The user opens the application URL in a browser.
2. External traffic reaches the Kubernetes NodePort.
3. NodePort forwards traffic to the NGINX Ingress Controller.
4. The Ingress Controller receives the HTTP request.
5. It checks the hostname and URL path.
6. It selects the appropriate backend Kubernetes Service.
7. The Service forwards traffic to its matching Pod.
8. The NGINX container serves the requested dashboard.

**Important:** Ingress does not directly route traffic to Pods. It routes traffic to Kubernetes Services, which forward requests to matching Pods.

## 5. What Is Kubernetes Ingress?

**Definition:**

Kubernetes Ingress is an API resource that manages external HTTP and HTTPS access to Services inside a Kubernetes cluster.

Ingress supports:

- Host-based routing
- Path-based routing
- TLS/HTTPS configuration
- Routing traffic to multiple backend Services

Example:

```text
example.com/student → student-service
example.com/admin   → admin-service
```

## 6. What Is an Ingress Controller?

**Definition:**

An Ingress Controller is the component that implements and processes the routing rules defined by Kubernetes Ingress resources.

In our project, we used the F5 NGINX Ingress Controller.

### Ingress vs Ingress Controller

| Ingress | Ingress Controller |
|---|---|
| Kubernetes API resource | Running controller software |
| Contains routing rules | Processes routing rules |
| Defines host and path | Handles incoming traffic |
| Does not process traffic itself | Implements traffic routing |

**Remember:**

- Ingress = Rules
- Ingress Controller = Executes the rules

## 7. Kubernetes Components Used

### A. Deployment

A Deployment manages application Pods and maintains the desired number of replicas.

We created:

```text
student-app
admin-app
```

Both applications used:

```yaml
image: nginx:alpine
```

**Why Deployment?**

- Manages Pods.
- Supports self-healing.
- Supports scaling.
- Supports rolling updates.

### B. Pod

A Pod is the smallest deployable unit in Kubernetes.

In our project, Pods run NGINX containers that serve the dashboard HTML pages.

### C. ClusterIP Service

ClusterIP exposes an application internally within the Kubernetes cluster.

We created:

```text
student-service
admin-service
```

**Why ClusterIP?**

The applications do not need separate public entry points. The Ingress Controller accesses them through their internal Services.

### D. NodePort Service

NodePort exposes a Service on a port of the Kubernetes nodes.

In our project:

```text
HTTP NodePort  = 30090
HTTPS NodePort = 31681
```

The Killercoda public URL provided access to the controller through its HTTP NodePort.

### E. IngressClass

IngressClass identifies which Ingress Controller should process an Ingress resource.

We used:

```yaml
ingressClassName: nginx
```

The controller class used was:

```text
nginx.org/ingress-controller
```

## 8. Path-Based Routing

Path-based routing directs incoming requests to different backend applications based on the URL path.

Our project:

| URL Path | Destination |
|---|---|
| `/student` | student-service |
| `/admin` | admin-service |

Both applications use the same hostname and external entry point.

### Why Path-Based Routing?

Imagine a company has:

- Student Portal
- Admin Portal
- Employee Portal

Instead of exposing three separate external endpoints, we can use one entry point and route traffic according to the requested URL path.

## 9. URL Rewriting

**Definition:**

URL rewriting modifies the request URI before forwarding it to the backend application.

In our project, incoming requests were:

```text
/student
/admin
```

But both backend NGINX applications serve their dashboards from:

```text
/
```

Therefore, we configured rewriting to forward `/` to the respective backend.

### NGINX Rewrite Annotation

```yaml
nginx.org/rewrites: "serviceName=student-service rewrite=/;serviceName=admin-service rewrite=/"
```

Explanation:

- `serviceName`: Specifies the backend Service.
- `rewrite=/`: Changes the URI forwarded to that backend to `/`.

**Why Did We Need Rewriting?**

Without appropriate rewriting, the backend might receive `/student` or `/admin` and return a 404 error if those paths do not exist in its document root.

## 10. Ingress YAML Configuration

The following is the essential routing configuration from our project.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: student-admin-ingress
  annotations:
    nginx.org/rewrites: "serviceName=student-service rewrite=/;serviceName=admin-service rewrite=/"

spec:
  ingressClassName: nginx

  rules:
    - host: YOUR-KILLERCODA-HOST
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

**Note:** Replace `YOUR-KILLERCODA-HOST` with the actual hostname used in the playground.

### Important YAML Fields

| Field | Purpose |
|---|---|
| `apiVersion` | Kubernetes API version |
| `kind` | Defines the resource type |
| `metadata.name` | Ingress resource name |
| `annotations` | Controller-specific configuration |
| `ingressClassName` | Selects the controller |
| `rules` | Defines routing rules |
| `host` | Specifies hostname |
| `paths` | Defines URL paths |
| `pathType` | Defines path matching behavior |
| `backend` | Specifies destination Service |
| `port.number` | Backend Service port |

## 11. Path Types

Kubernetes Ingress supports three path types.

| Path Type | Meaning |
|---|---|
| Exact | Matches the exact URL path |
| Prefix | Matches the URL path prefix |
| ImplementationSpecific | Matching behavior depends on the Ingress Controller |

We used:

```yaml
pathType: Prefix
```

This enables prefix-based matching.

## 12. Important Ports

| Port | Purpose |
|---|---|
| 80 | HTTP application and controller port |
| 443 | HTTPS controller port |
| 30090 | Ingress Controller HTTP NodePort |
| 31681 | Ingress Controller HTTPS NodePort |

### Port Terminology

- **Container Port:** Port inside the container.
- **Service Port:** Port exposed by a Kubernetes Service.
- **Target Port:** Port where the application listens.
- **NodePort:** Port exposed on Kubernetes nodes.

## 13. Commands Used in the Project

### Check Cluster Resources

```bash
kubectl get nodes
kubectl get pods -A
kubectl get namespaces
```

### Check Deployments

```bash
kubectl get deployments
kubectl get pods

kubectl describe deployment student-app
kubectl describe deployment admin-app
```

### Check Services

```bash
kubectl get svc

kubectl describe svc student-service
kubectl describe svc admin-service
```

### Check Ingress

```bash
kubectl get ingress

kubectl describe ingress student-admin-ingress

kubectl get ingressclass
```

### Check Ingress Controller

```bash
kubectl get pods -n nginx-ingress

kubectl get svc -n nginx-ingress

kubectl logs deployment/nginx-ingress \
  -n nginx-ingress --tail=50
```

### Apply YAML Files

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml
```

### Validate Resources

```bash
kubectl get all

kubectl get ingress -o wide

kubectl get endpoints
```

## 14. Testing the Project

We successfully tested both dashboards using Killercoda public URLs.

### Student Dashboard

```text
https://YOUR-KILLERCODA-HOST/student
```

### Admin Dashboard

```text
https://YOUR-KILLERCODA-HOST/admin
```

### Testing Results

- Student URL opened the Student Dashboard.
- Admin URL opened the Admin Dashboard.
- Both applications were accessible through the same external entry point.
- Requests reached the correct backend applications.

**Note:** Killercoda session URLs are temporary and may expire.

## 15. Troubleshooting

During implementation, we encountered configuration issues.

| Problem | Possible Reason | What to Check |
|---|---|---|
| 404 Not Found | Incorrect path or routing | Ingress rules |
| Hostname mismatch | Request host differs from Ingress host | Host configuration |
| Service unavailable | Service or endpoint problem | `kubectl get endpoints` |
| Pod not running | Container or configuration issue | `kubectl describe pod` |
| Controller not working | Controller configuration issue | Controller logs |
| Wrong dashboard appears | Incorrect backend mapping | Ingress backend rules |
| Dashboard content missing | Incorrect file mount | Volume mounts and HTML |

### Troubleshooting Commands

```bash
kubectl describe ingress student-admin-ingress

kubectl get endpoints

kubectl get pods -A

kubectl logs deployment/nginx-ingress \
  -n nginx-ingress

kubectl describe pod POD_NAME
```

### Troubleshooting Flow

```text
Browser
   |
NodePort
   |
Ingress Controller
   |
Ingress Rules
   |
ClusterIP Service
   |
Pod
   |
Application
```

Always troubleshoot layer by layer instead of randomly changing YAML files.

## 16. Interview Questions and Answers

### Q1. What is Kubernetes Ingress?

Ingress is a Kubernetes API resource used to manage external HTTP and HTTPS access to Services inside a cluster.

### Q2. What is an Ingress Controller?

An Ingress Controller is a component that implements and processes the routing rules defined by Ingress resources.

### Q3. What is the difference between Ingress and Service?

A Service provides stable network access to Pods, whereas Ingress manages external HTTP/HTTPS routing to Services.

### Q4. Why did we use ClusterIP Services?

We used ClusterIP because our application Services only needed internal cluster access. External traffic entered through the Ingress Controller.

### Q5. Why did we use NodePort?

NodePort exposed the Ingress Controller through a port on the Kubernetes nodes, allowing external access in our Killercoda environment.

### Q6. Can one Ingress route traffic to multiple applications?

Yes. One Ingress resource can contain multiple routing rules that direct traffic to different backend Services.

### Q7. What is path-based routing?

It routes incoming requests to different backend Services according to their URL paths.

### Q8. What is host-based routing?

It routes incoming requests based on their hostname.

Example:

```text
student.example.com → student-service
admin.example.com   → admin-service
```

### Q9. What is URL rewriting?

URL rewriting changes the request URI before forwarding it to the backend application.

### Q10. Does Ingress directly communicate with Pods?

No. Ingress routes traffic to Kubernetes Services, which forward requests to matching Pods.

### Q11. What is IngressClass?

IngressClass identifies which Ingress Controller should process a particular Ingress resource.

### Q12. What happens if the backend Service has no healthy endpoints?

The Ingress Controller cannot successfully forward traffic to a healthy backend Pod, and users may receive an error.

### Q13. What is the difference between Exact and Prefix?

Exact matches a complete path, whereas Prefix matches a path prefix.

### Q14. Can we configure HTTPS in Ingress?

Yes. Ingress supports TLS configuration using certificates and a Kubernetes TLS Secret.

### Q15. Why is Ingress useful in production?

It provides centralized HTTP/HTTPS routing, supports multiple applications behind a shared entry point, and simplifies external application access.

## 17. Project Summary

| Component | Implementation |
|---|---|
| Playground | Killercoda |
| Ingress Controller | F5 NGINX Ingress Controller |
| Controller Namespace | nginx-ingress |
| IngressClass | nginx |
| Ingress Resource | student-admin-ingress |
| Student Deployment | student-app |
| Admin Deployment | admin-app |
| Student Service | student-service |
| Admin Service | admin-service |
| Service Type | ClusterIP |
| Controller Exposure | NodePort |
| HTTP NodePort | 30090 |
| HTTPS NodePort | 31681 |
| Routing | Host-based and Path-based |
| URL Rewriting | NGINX Rewrite Annotation |

## 18. Key Learnings

By completing this hands-on practical, I gained experience with:

- Deploying multiple applications in Kubernetes.
- Exposing applications through ClusterIP Services.
- Installing and configuring NGINX Ingress Controller.
- Understanding IngressClass.
- Configuring path-based routing.
- Configuring URL rewriting.
- Exposing the controller through NodePort.
- Debugging real-world routing issues.
- Testing applications through public URLs.

## 19. GitHub Repository Structure

Recommended folder structure:

```text
Devops/
└── Kubernetes/
    └── Ingress-Project/
        ├── README.md
        │
        ├── manifests/
        │   ├── student-deployment.yaml
        │   ├── student-service.yaml
        │   ├── admin-deployment.yaml
        │   ├── admin-service.yaml
        │   └── ingress.yaml
        │
        ├── screenshots/
        │   ├── student-dashboard.png
        │   └── admin-dashboard.png
        │
        └── notes/
            └── Kubernetes-Ingress-Notes.md
```

### Git Commands

```bash
git add .

git commit -m "Add Kubernetes Ingress hands-on project"

git push origin main
```

---

## 20. Final Conclusion

This project helped me understand how Kubernetes Ingress works through practical implementation rather than just theoretical learning.

I successfully deployed two independent web applications and exposed them through a single entry point using NGINX Ingress Controller.

I also gained practical experience with routing, URL rewriting, Services, Deployments, troubleshooting, and Kubernetes networking.

**Keep Learning. Keep Building. Keep Growing! 🚀**
