# Docker Architecture

## 1. Introduction to Docker Architecture

Docker follows a **Client-Server Architecture**.

It allows users to communicate with Docker through the Docker Client, which sends requests to the Docker Daemon using the Docker REST API.

The Docker Daemon processes these requests and manages Docker objects such as images, containers, networks, and volumes.

### Main Components

1. Docker Client
2. Docker Daemon
3. Docker Engine
4. Docker REST API
5. containerd
6. runc
7. Docker Images
8. Docker Registry

---

## 2. Docker Client

### Definition

Docker Client is a command-line interface (CLI) that allows users to interact with Docker.

It accepts commands from users and communicates with the Docker Daemon through the Docker API.

### Responsibilities

- Accepts Docker commands.
- Sends requests to Docker Daemon.
- Displays responses from Docker Daemon.
- Can communicate with local or remote Docker Daemons.

### Examples

```bash
docker run nginx
docker ps
docker images
docker pull ubuntu
docker stop container_name
```

**Remember:** Docker Client sends instructions; it does not independently create containers.

---

## 3. Docker Daemon (dockerd)

### Definition

Docker Daemon is a background service responsible for managing Docker objects such as images, containers, networks, and volumes.

It receives requests from Docker Client through the Docker API and performs the requested operations.

### Responsibilities

- Manages Docker images.
- Creates and manages containers.
- Manages Docker networks.
- Manages Docker volumes.
- Communicates with containerd for container lifecycle operations.
- Handles Docker API requests.

### Important Point

Docker Daemon runs in the background and is represented by the process:

```bash
dockerd
```

**Remember:** Docker Daemon is responsible for managing Docker operations.

---

## 4. Docker Engine

### Definition

Docker Engine is the core containerization technology used to build, run, and manage containers.

It provides the functionality required to work with Docker containers.

### Main Components

1. Docker Client (CLI)
2. Docker Daemon (dockerd)
3. Docker REST API

### Responsibilities

- Builds Docker images.
- Runs Docker containers.
- Manages Docker networks.
- Manages Docker volumes.
- Provides communication between the client and daemon.

### Docker Engine vs Docker Daemon

| Docker Engine | Docker Daemon |
|---|---|
| Complete containerization technology | Background service |
| Provides container management capabilities | Manages Docker objects and operations |
| Broader concept | Part of Docker Engine |

**Remember:** Docker Engine is the overall technology, while Docker Daemon is its background service.

---

## 5. Docker REST API

### Definition

Docker REST API is an HTTP-based interface that allows Docker Clients and other applications to communicate with Docker Daemon.

### Responsibilities

- Handles communication between Client and Daemon.
- Allows applications to interact with Docker.
- Supports local and remote Docker management.

### Communication Methods

#### A. Unix Socket

Used when Docker Client and Docker Daemon communicate on the same Linux machine.

Default socket path:

```bash
/var/run/docker.sock
```

#### B. TCP Socket

Used when Docker Client communicates with a remote Docker Daemon.

Common ports:

| Port | Purpose |
|---|---|
| 2375 | Unencrypted Docker TCP communication |
| 2376 | TLS-encrypted Docker TCP communication |

**Security Note:** Never expose an unauthenticated Docker TCP API publicly.

---

## 6. containerd

### Definition

containerd is an industry-standard container runtime responsible for managing the complete lifecycle of containers.

It is used by Docker Engine to manage container execution and lifecycle operations.

### Responsibilities

- Manages container lifecycle.
- Manages container images.
- Manages filesystem snapshots.
- Coordinates container execution.
- Communicates with lower-level runtimes such as runc.

### Important Point

containerd can also work independently of Docker and is used by other container platforms, including Kubernetes.

---

## 7. runc

### Definition

runc is a low-level container runtime that creates and runs containers according to OCI (Open Container Initiative) specifications.

It performs the actual container setup and starts the container process.

### Responsibilities

- Creates container environments.
- Configures namespaces.
- Configures cgroups.
- Applies filesystem isolation.
- Starts container processes.

### Important Linux Concepts

#### A. Namespaces

Namespaces provide isolation between containers and the host system.

Examples:

- PID namespace – Process isolation.
- Network namespace – Network isolation.
- Mount namespace – Filesystem mount isolation.
- IPC namespace – Inter-process communication isolation.
- UTS namespace – Hostname isolation.

**Remember:** Namespaces provide isolation.

#### B. cgroups (Control Groups)

cgroups control and limit resource usage by processes.

Examples:

- CPU usage.
- Memory usage.
- Process limits.

**Remember:** cgroups control resource consumption.

---

## 8. containerd vs runc

| containerd | runc |
|---|---|
| Higher-level container runtime | Low-level container runtime |
| Manages container lifecycle | Creates and starts container processes |
| Manages images and snapshots | Configures container isolation |
| Coordinates runtime operations | Executes OCI container setup |

**Easy way to remember:**

- containerd = Manager
- runc = Executor

---

## 9. Docker Registry

### Definition

A Docker Registry is a storage and distribution system used to store and distribute Docker images.

### Examples

- Docker Hub
- Amazon Elastic Container Registry (ECR)
- GitHub Container Registry (GHCR)
- Private Docker Registry

### Docker Hub

Docker Hub is a popular public Docker Registry where developers can upload, download, and share Docker images.

### Important Commands

```bash
# Download an image
docker pull nginx

# Upload an image
docker push username/image-name

# List local images
docker images
```

**Remember:** Registry stores images; Docker Engine uses images to create containers.

---

## 10. Complete Docker Architecture Workflow

Suppose we execute:

```bash
docker run -d -p 8080:80 nginx
```

### Execution Sequence

1. User executes the Docker command.
2. Docker Client receives the command.
3. Docker Client sends a request through the Docker REST API.
4. Docker Daemon receives and processes the request.
5. Docker checks whether the Nginx image exists locally.
6. If the image is unavailable, Docker pulls it from the configured Docker Registry.
7. Docker Daemon coordinates with containerd.
8. containerd manages the container creation and lifecycle.
9. runc creates the container environment and starts the container process.
10. Nginx starts running inside the container.

### Architecture Flow

```text
             USER
               |
               v
       +----------------+
       | Docker Client  |
       |     (CLI)      |
       +----------------+
               |
               v
       +----------------+
       |  Docker REST   |
       |      API       |
       +----------------+
               |
               v
       +----------------+
       | Docker Daemon  |
       |    dockerd     |
       +----------------+
               |
               v
       +----------------+
       |   containerd   |
       +----------------+
               |
               v
       +----------------+
       |      runc      |
       +----------------+
               |
               v
       +----------------+
       | Running        |
       | Container      |
       +----------------+
```

**Note:** This is a simplified conceptual flow. Docker uses additional internal components, including containerd shims, during container execution.

---

## 11. Important Interview Questions and Answers

### Q1. What is Docker Architecture?

Docker follows a client-server architecture where Docker Client communicates with Docker Daemon through the Docker API to build, run, and manage containers.

### Q2. What is Docker Client?

Docker Client is a command-line interface that allows users to communicate with Docker Daemon.

### Q3. What is Docker Daemon?

Docker Daemon is a background service responsible for managing Docker images, containers, networks, and volumes.

### Q4. What is Docker Engine?

Docker Engine is the core containerization technology used to build, run, and manage containers.

### Q5. What is Docker REST API?

Docker REST API is an HTTP-based interface used for communication between Docker Client and Docker Daemon.

### Q6. What is containerd?

containerd is a container runtime responsible for managing container lifecycle operations, images, and snapshots.

### Q7. What is runc?

runc is a low-level OCI-compliant runtime responsible for creating and starting containers.

### Q8. What is the difference between containerd and runc?

containerd manages the container lifecycle, whereas runc performs the low-level container creation and execution.

### Q9. What is the difference between namespaces and cgroups?

Namespaces provide isolation, whereas cgroups control and limit resource consumption.

### Q10. What is Docker Registry?

Docker Registry is a storage and distribution system used to store and share Docker images.

### Q11. What is Docker Hub?

Docker Hub is a public Docker Registry where users can upload, download, and share Docker images.

### Q12. Can Docker Client communicate with a remote Docker Daemon?

Yes. Docker Client can communicate with a remote Docker Daemon through the Docker API over a network using TCP.

### Q13. Can containerd work without Docker?

Yes. containerd is an independent container runtime that can be used by other container platforms, including Kubernetes.

### Q14. What happens if Docker Daemon stops?

Already-running containers can continue running because containerd manages their lifecycle independently. However, Docker management commands may fail while the daemon is unavailable.

---

## 12. Important Commands for Practical Learning

```bash
# Check Docker version
docker --version

# Check Docker information
docker info

# Check Docker service
sudo systemctl status docker

# Check containerd service
sudo systemctl status containerd

# List running containers
docker ps

# List all containers
docker ps -a

# List Docker images
docker images

# Download an image
docker pull nginx

# Run a container
docker run -d -p 8080:80 nginx
```

---

## 13. Quick Revision

| Component | Main Responsibility |
|---|---|
| Docker Client | Sends Docker commands |
| Docker Daemon | Manages Docker operations |
| Docker Engine | Provides containerization functionality |
| REST API | Enables Client-Daemon communication |
| containerd | Manages container lifecycle |
| runc | Creates and starts container processes |
| Docker Image | Template used to create containers |
| Docker Registry | Stores and distributes images |
| Docker Hub | Popular public image registry |
| Namespaces | Provide isolation |
| cgroups | Control resource usage |

---

## 14. Learning Summary

In Docker Architecture, we learned how different components work together to create and manage containers.

The complete process starts with a Docker Client command, which reaches Docker Daemon through the Docker API. Docker Daemon coordinates with containerd, which uses runc to create and start container processes.

Understanding Docker Architecture is important for working with Docker, Kubernetes, and DevOps infrastructure.

**Next Topic: Docker Images and Containers.**
