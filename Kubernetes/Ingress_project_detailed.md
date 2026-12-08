# Kubernetes Ingress – Student & Admin Dashboard Project

## 1. Project Overview

**Project Name:** Student and Admin Dashboard Routing Using Kubernetes Ingress

**Environment:** Killercoda Kubernetes Playground

**Objective:**

Deploy two independent web applications inside a Kubernetes cluster and expose both applications through a single external entry point using NGINX Ingress Controller and path-based routing.

### Applications

1. Student Dashboard
2. Admin Dashboard

### Technologies Used

- Kubernetes
- NGINX
- NGINX Ingress Controller (F5)
- Deployments
- Pods
- ClusterIP Services
- NodePort Service
- Ingress
- IngressClass
- YAML
- HTML and CSS
- Killercoda

---

# 2. Project Folder Structure

Create the following project structure:

```text
kubernetes-ingress/
│
├── student/
│   └── index.html
│
├── admin/
│   └── index.html
│
├── kubernetes/
│   │
│   ├── student-deployment.yaml
│   ├── student-service.yaml
│   │
│   ├── admin-deployment.yaml
│   ├── admin-service.yaml
│   │
│   └── ingress.yaml
│
├── screenshots/
│   ├── student-dashboard.png
│   └── admin-dashboard.png
│
└── README.md
```

### Folder Explanation

| Folder/File | Purpose |
|---|---|
| `student/` | Student dashboard HTML |
| `admin/` | Admin dashboard HTML |
| `kubernetes/` | Kubernetes resource YAML files |
| `screenshots/` | Project screenshots |
| `README.md` | Project documentation |

**Important:** HTML and CSS are written together inside each `index.html` file. We do not create separate CSS or JavaScript files.

---

# 3. Project Architecture

```text
                       USER
                        |
                        |
                   WEB BROWSER
                        |
                        |
               KILLERCODA PUBLIC URL
                        |
                        |
                  NODEPORT :30090
                        |
                        |
             NGINX INGRESS CONTROLLER
                  Namespace:
                  nginx-ingress
                        |
                        |
                  INGRESS RULES
                        |
               PATH-BASED ROUTING
                   /          \
                  /            \
             /student         /admin
                 |               |
                 |               |
         student-service    admin-service
             ClusterIP        ClusterIP
                 |               |
                 |               |
            student-app       admin-app
                Pod              Pod
                 |               |
                 |               |
          Student Dashboard  Admin Dashboard
```

### Traffic Flow

1. User opens the public application URL.
2. Request reaches the NodePort.
3. NodePort forwards traffic to the NGINX Ingress Controller.
4. Ingress Controller receives the request.
5. Controller checks hostname and URL path.
6. Ingress rules select the appropriate backend Service.
7. Service forwards traffic to the matching Pod.
8. NGINX container serves the dashboard HTML page.

**Remember:** Ingress routes traffic to Services, not directly to Pods.

---

# 4. Execution Sequence – Step by Step

This is the correct order for our practical.

| Step | Task | Resource |
|---|---|---|
| 1 | Check Kubernetes cluster | Cluster |
| 2 | Create project folders | Linux directories |
| 3 | Create Student dashboard | HTML |
| 4 | Create Admin dashboard | HTML |
| 5 | Create Student Deployment | YAML |
| 6 | Create Admin Deployment | YAML |
| 7 | Create Student Service | YAML |
| 8 | Create Admin Service | YAML |
| 9 | Verify application resources | kubectl |
| 10 | Install NGINX Ingress Controller | Controller |
| 11 | Verify Ingress Controller | Controller Pod and Service |
| 12 | Verify IngressClass | IngressClass |
| 13 | Create Ingress resource | YAML |
| 14 | Test Student Dashboard | Browser |
| 15 | Test Admin Dashboard | Browser |

## Step 1: Check Kubernetes Cluster

```bash
kubectl get nodes

kubectl get pods -A

kubectl get namespaces

kubectl version
```

Verify that the Kubernetes node is in Ready state.

## Step 2: Create Project Directories

```bash
mkdir -p ~/kubernetes-ingress/student

mkdir -p ~/kubernetes-ingress/admin

mkdir -p ~/kubernetes-ingress/kubernetes

mkdir -p ~/kubernetes-ingress/screenshots

cd ~/kubernetes-ingress
```

Verify:

```bash
tree
```

If `tree` is unavailable:

```bash
find . -maxdepth 2 -type d
```

## Step 3: Create Student Dashboard

```bash
nano student/index.html
```

Paste your Student Dashboard HTML and CSS into this file.

Save:

- CTRL + O
- Enter
- CTRL + X

## Step 4: Create Admin Dashboard

```bash
nano admin/index.html
```

Paste your Admin Dashboard HTML and CSS into this file.

Save the file.

### Important

Both dashboards must have their own `index.html` file.

```text
student/index.html
admin/index.html
```

## Step 5: Create Student Deployment

File:

`kubernetes/student-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: student-app

spec:
  replicas: 1

  selector:
    matchLabels:
      app: student

  template:
    metadata:
      labels:
        app: student

    spec:
      containers:
        - name: nginx
          image: nginx:alpine

          ports:
            - containerPort: 80

          volumeMounts:
            - name: student-content
              mountPath: /usr/share/nginx/html
              readOnly: true

      volumes:
        - name: student-content
          hostPath:
            path: /root/kubernetes-ingress/student
            type: Directory
```

### Explanation

- `apiVersion`: Kubernetes API version.
- `kind`: Resource type.
- `metadata.name`: Deployment name.
- `replicas`: Number of Pods.
- `selector`: Identifies matching Pods.
- `matchLabels`: Matches Pod labels.
- `template`: Pod configuration.
- `containers`: Defines the container.
- `image`: NGINX Alpine image.
- `containerPort`: Application port.
- `volumeMounts`: Mounts dashboard content inside the container.
- `hostPath`: Uses a directory from the Kubernetes node.

### Why hostPath?

hostPath allows a Pod to access a directory from the node's filesystem.

Our dashboard file is located at:

```text
/root/kubernetes-ingress/student/index.html
```

Inside the container, it is available at:

```text
/usr/share/nginx/html/index.html
```

## Step 6: Create Admin Deployment

File:

`kubernetes/admin-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: admin-app

spec:
  replicas: 1

  selector:
    matchLabels:
      app: admin

  template:
    metadata:
      labels:
        app: admin

    spec:
      containers:
        - name: nginx
          image: nginx:alpine

          ports:
            - containerPort: 80

          volumeMounts:
            - name: admin-content
              mountPath: /usr/share/nginx/html
              readOnly: true

      volumes:
        - name: admin-content
          hostPath:
            path: /root/kubernetes-ingress/admin
            type: Directory
```

### Explanation

This Deployment creates the Admin Pod.

It uses:

- NGINX Alpine container.
- One replica.
- Admin-specific labels.
- Admin dashboard hostPath volume.

The dashboard is served from:

```text
/usr/share/nginx/html/index.html
```

## Step 7: Create Student Service

File:

`kubernetes/student-service.yaml`

```yaml
apiVersion: v1
kind: Service

metadata:
  name: student-service

spec:
  type: ClusterIP

  selector:
    app: student

  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

### Explanation

- `kind: Service`: Creates a Kubernetes Service.
- `type: ClusterIP`: Exposes the application internally.
- `selector`: Selects Pods with label `app: student`.
- `port`: Service port.
- `targetPort`: Container port.

**Why ClusterIP?**

Because the Student application only needs internal cluster access through the Ingress Controller.

## Step 8: Create Admin Service

File:

`kubernetes/admin-service.yaml`

```yaml
apiVersion: v1
kind: Service

metadata:
  name: admin-service

spec:
  type: ClusterIP

  selector:
    app: admin

  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

### Explanation

This Service selects Pods with:

```yaml
app: admin
```

It exposes the Admin application internally through port 80.

---

# 5. Apply Application YAML Files

Now execute the YAML files in this order.

### Apply Student Deployment

```bash
kubectl apply -f kubernetes/student-deployment.yaml
```

### Apply Admin Deployment

```bash
kubectl apply -f kubernetes/admin-deployment.yaml
```

### Apply Student Service

```bash
kubectl apply -f kubernetes/student-service.yaml
```

### Apply Admin Service

```bash
kubectl apply -f kubernetes/admin-service.yaml
```

### Verify Deployments

```bash
kubectl get deployments
```

### Verify Pods

```bash
kubectl get pods -o wide
```

Expected:

```text
student-app-xxxxx   1/1   Running
admin-app-xxxxx     1/1   Running
```

### Verify Services

```bash
kubectl get svc
```

Expected:

```text
student-service   ClusterIP   ...   80/TCP
admin-service     ClusterIP   ...   80/TCP
```

### Verify Endpoints

```bash
kubectl get endpoints
```

Both Services should have backend Pod addresses.

**Checkpoint 1:** Both application Pods should be Running, and both Services should have endpoints before proceeding.

---

# 6. Install NGINX Ingress Controller

## What is an Ingress Controller?

An Ingress Controller is the actual software that processes Ingress rules and handles incoming HTTP/HTTPS traffic.

In our project, we used the F5 NGINX Ingress Controller.

### Controller Configuration

| Property | Value |
|---|---|
| Controller | F5 NGINX Ingress Controller |
| Namespace | nginx-ingress |
| IngressClass | nginx |
| Controller class | nginx.org/ingress-controller |
| HTTP NodePort | 30090 |
| HTTPS NodePort | 31681 |

### Important

The controller is infrastructure-level software, separate from our two application Deployments.

Install the controller using the same F5 NGINX installation method and version used in the Killercoda practical.

The exact original controller installation manifest or installation command is not included in the recovered project configuration, so do not replace it with a guessed controller YAML.

### Verify Controller Namespace

```bash
kubectl get namespaces
```

### Verify Controller Pod

```bash
kubectl get pods -n nginx-ingress
```

### Verify Controller Service

```bash
kubectl get svc -n nginx-ingress
```

Expected HTTP and HTTPS NodePorts:

```text
30090
31681
```

### Verify IngressClass

```bash
kubectl get ingressclass
```

Our controller class:

```text
nginx
```

Controller identifier:

```text
nginx.org/ingress-controller
```

**Checkpoint 2:** Controller Pod should be Running, controller Service should expose the expected NodePorts, and IngressClass should be available.

---

# 7. Create Ingress Resource

File:

`kubernetes/ingress.yaml`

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

Replace:

```text
YOUR-KILLERCODA-HOST
```

with the actual hostname generated by Killercoda.

### Important YAML Explanation

| Field | Purpose |
|---|---|
| `apiVersion` | Ingress API version |
| `kind` | Defines Ingress resource |
| `metadata.name` | Ingress resource name |
| `annotations` | NGINX-specific configuration |
| `ingressClassName` | Selects IngressClass |
| `rules` | Defines routing rules |
| `host` | Hostname |
| `paths` | URL paths |
| `pathType` | Matching behavior |
| `backend` | Destination Service |
| `service.name` | Backend Service |
| `port.number` | Backend Service port |

## Understanding URL Rewriting

Our incoming requests:

```text
/student
/admin
```

But both NGINX containers serve their dashboard from:

```text
/
```

Therefore, we use the F5 NGINX rewrite annotation:

```yaml
nginx.org/rewrites: "serviceName=student-service rewrite=/;serviceName=admin-service rewrite=/"
```

This instructs the controller to rewrite the URI to `/` for the respective backend Services.

**Remember:** This annotation belongs to the F5 NGINX Ingress Controller. Do not blindly copy it into a different controller implementation.

## Understanding PathType

Kubernetes supports three path types:

| PathType | Meaning |
|---|---|
| Exact | Exact URL path matching |
| Prefix | URL path prefix matching |
| ImplementationSpecific | Depends on controller implementation |

We used:

```yaml
pathType: Prefix
```

---

# 8. Apply Ingress YAML

```bash
kubectl apply -f kubernetes/ingress.yaml
```

Verify:

```bash
kubectl get ingress
```

Detailed information:

```bash
kubectl describe ingress student-admin-ingress
```

Check the controller logs:

```bash
kubectl logs deployment/nginx-ingress \
  -n nginx-ingress --tail=50
```

**Checkpoint 3:** Ingress resource should exist, and its rules should point to the correct backend Services.

---

# 9. Test Both Dashboards

Our completed Killercoda practical used HTTP NodePort 30090.

### Student Dashboard

```text
http://YOUR-KILLERCODA-HOST/student
```

### Admin Dashboard

```text
http://YOUR-KILLERCODA-HOST/admin
```

Use the actual public hostname and URL generated by your playground.

### Expected Results

| URL | Expected Result |
|---|---|
| `/student` | Student Dashboard |
| `/admin` | Admin Dashboard |

Both applications should work through the same external entry point.

### Our Previous Successful Test

Both dashboards were successfully accessed through the same Killercoda-generated public hostname on NodePort `30090`.

The session hostname was:

```text
7bdb33ffd9c26c8c-1-30090.papa.r.killercoda.com
```

This hostname is temporary and may expire.

---

# 10. Useful Kubernetes Commands

## Check Nodes

```bash
kubectl get nodes
```

## Check All Pods

```bash
kubectl get pods -A
```

## Check Deployments

```bash
kubectl get deployments
```

## Check Services

```bash
kubectl get svc
```

## Check Endpoints

```bash
kubectl get endpoints
```

## Check Ingress

```bash
kubectl get ingress
```

## Describe Ingress

```bash
kubectl describe ingress student-admin-ingress
```

## Check IngressClass

```bash
kubectl get ingressclass
```

## Check Controller Pods

```bash
kubectl get pods -n nginx-ingress
```

## Check Controller Services

```bash
kubectl get svc -n nginx-ingress
```

## Check Controller Logs

```bash
kubectl logs deployment/nginx-ingress \
  -n nginx-ingress --tail=50
```

## Describe Student Deployment

```bash
kubectl describe deployment student-app
```

## Describe Admin Deployment

```bash
kubectl describe deployment admin-app
```

## Apply All Application Manifests

After the controller is installed, you can apply the application resources together:

```bash
kubectl apply -f kubernetes/
```

Note: This command applies the YAML manifests in the directory, but it does not guarantee dependency ordering. For the first installation, use the numbered execution sequence above.

---

# 11. Troubleshooting

During implementation, we learned how to troubleshoot common Ingress issues.

| Problem | Possible Reason | Solution |
|---|---|---|
| 404 Not Found | Incorrect path | Check Ingress rules |
| Hostname mismatch | Wrong host configuration | Verify hostname |
| Service unavailable | Service has no healthy endpoints | Check endpoints |
| Pod not running | Container or volume issue | Describe Pod |
| Ingress not working | Controller issue | Check controller logs |
| Wrong dashboard appears | Incorrect backend mapping | Check Ingress YAML |
| Dashboard content missing | Incorrect hostPath or mount | Check volume configuration |

### Troubleshooting Commands

```bash
kubectl describe ingress student-admin-ingress

kubectl get endpoints

kubectl get pods -A

kubectl get svc -A

kubectl logs deployment/nginx-ingress \
  -n nginx-ingress --tail=100
```

### Troubleshooting Flow

```text
Browser
   |
   v
NodePort
   |
   v
Ingress Controller
   |
   v
Ingress Rules
   |
   v
ClusterIP Service
   |
   v
Pod
   |
   v
Application
```

Always troubleshoot layer by layer.

---

# 12. Important Interview Questions

### Q1. What is Kubernetes Ingress?

Ingress is a Kubernetes API resource used to manage external HTTP and HTTPS access to Services inside a cluster.

### Q2. What is an Ingress Controller?

It is the component that implements and processes Ingress routing rules.

### Q3. Difference between Ingress and Ingress Controller?

Ingress defines routing rules, while the Ingress Controller implements those rules and manages incoming traffic.

### Q4. Why did we use ClusterIP?

ClusterIP provides internal cluster networking for our backend applications.

### Q5. Why did we use NodePort?

NodePort exposes the Ingress Controller through a node port, allowing external traffic to reach it in our Killercoda environment.

### Q6. Can one Ingress route traffic to multiple applications?

Yes. One Ingress resource can contain multiple routing rules pointing to different backend Services.

### Q7. What is path-based routing?

Routing incoming requests to different backend Services based on their URL paths.

### Q8. What is host-based routing?

Routing incoming requests according to their hostname.

Example:

```text
student.example.com → student-service
admin.example.com   → admin-service
```

### Q9. What is URL rewriting?

Changing the request URI before forwarding it to a backend application.

### Q10. Does Ingress directly communicate with Pods?

No. It routes traffic to Services, and Services forward traffic to matching Pods.

### Q11. What is IngressClass?

IngressClass identifies which Ingress Controller should process an Ingress resource.

### Q12. What happens if a Service has no endpoints?

The Ingress Controller has no healthy backend Pod to forward traffic to, and requests can fail.

### Q13. What is the difference between Exact and Prefix?

Exact matches the complete URL path. Prefix matches a URL path prefix.

### Q14. Can we configure HTTPS using Ingress?

Yes. Ingress supports TLS using certificates stored in Kubernetes TLS Secrets.

### Q15. Why is Ingress useful in production?

It centralizes HTTP/HTTPS routing and allows multiple applications to share an external entry point.

---

# 13. Important Concepts to Remember

| Component | Responsibility |
|---|---|
| Deployment | Manages application Pods |
| Pod | Runs containers |
| Service | Provides stable networking |
| ClusterIP | Internal cluster access |
| NodePort | Exposes a Service through a node port |
| Ingress | Defines HTTP/HTTPS routing rules |
| Ingress Controller | Processes routing rules |
| IngressClass | Identifies the controller |
| Annotation | Provides controller-specific configuration |
| URL Rewriting | Modifies the request URI |

### Most Important Execution Sequence

```text
1. Check Kubernetes Cluster
          |
          v
2. Create Project Directories
          |
          v
3. Create Dashboard HTML Files
          |
          v
4. Student Deployment
          |
          v
5. Admin Deployment
          |
          v
6. Student Service
          |
          v
7. Admin Service
          |
          v
8. Verify Pods and Services
          |
          v
9. Install NGINX Ingress Controller
          |
          v
10. Verify Controller and IngressClass
          |
          v
11. Create Ingress Resource
          |
          v
12. Test Both Dashboards
```

---

# 14. Production Considerations

Our project is a learning practical using a single-node Killercoda environment.

For production environments, remember:

1. Avoid relying on hostPath for application content across multiple nodes.
2. Use ConfigMaps for suitable static configuration and website content, or use custom application images.
3. Use a suitable LoadBalancer or other supported external entry point.
4. Configure TLS certificates for HTTPS.
5. Use appropriate resource requests and limits.
6. Monitor Ingress Controller health and logs.
7. Configure replicas and availability according to workload requirements.
8. Use the correct controller-specific annotations and supported Ingress API features.

**Important:** hostPath is node-specific. If a Pod moves to another node, the same directory might not exist there.

---

# 15. Final Project Summary

| Property | Value |
|---|---|
| Project | Student and Admin Dashboard |
| Platform | Killercoda |
| Kubernetes Version | v1.37.1 (initial cluster check) |
| Application Image | nginx:alpine |
| Student Deployment | student-app |
| Admin Deployment | admin-app |
| Student Service | student-service |
| Admin Service | admin-service |
| Service Type | ClusterIP |
| Controller | F5 NGINX Ingress Controller |
| Controller Namespace | nginx-ingress |
| IngressClass | nginx |
| Controller Class | nginx.org/ingress-controller |
| Ingress Resource | student-admin-ingress |
| HTTP NodePort | 30090 |
| HTTPS NodePort | 31681 |
| Routing | Host-based and Path-based |
| Rewriting | NGINX Rewrite Annotation |
| Dashboard Storage | hostPath |
| Result | Both dashboards successfully accessible |

---

# 16. GitHub Upload

Recommended repository structure:

```text
Devops/
└── Kubernetes/
    └── Ingress-Project/
        │
        ├── README.md
        │
        ├── student/
        │   └── index.html
        │
        ├── admin/
        │   └── index.html
        │
        ├── kubernetes/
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

# 17. Final Conclusion

In this hands-on project, I successfully deployed two independent web applications inside a Kubernetes cluster and exposed them through a single external entry point using the F5 NGINX Ingress Controller.

I gained practical experience with:

- Kubernetes Deployments and Pods
- ClusterIP and NodePort Services
- NGINX Ingress Controller
- IngressClass
- Host-based and path-based routing
- URL rewriting
- YAML configuration
- Troubleshooting real Kubernetes networking issues

This practical helped me understand how external traffic reaches applications inside a Kubernetes cluster.

**Keep Learning. Keep Building. Keep Growing! 🚀**

#DevOps #Kubernetes #Ingress #NGINX #LearningByDoing
