# Docker Images and Containers

## 1. What is a Docker Image?

A **Docker Image** is a read-only template that contains the application code, dependencies, libraries, and configuration required to run an application.

- Images are used to create containers.
- Images consist of multiple read-only layers.
- Multiple containers can be created from the same image.

**Example:**
```bash
docker pull nginx
```
This downloads the Nginx image from Docker Hub.

## 2. What is a Docker Container?

A **Docker Container** is a lightweight, isolated, runnable instance of a Docker Image.

- A container is created from an image.
- It has its own writable layer.
- It provides an isolated runtime environment.
- Containers can be started, stopped, restarted, and deleted.

**Example:**
```bash
docker run -d --name my-nginx nginx
```

This creates and runs a container using the Nginx image.

## 3. Docker Image vs Docker Container

| Docker Image | Docker Container |
|---|---|
| Read-only template | Runnable instance |
| Used to create containers | Created from an image |
| Contains application files and dependencies | Runs the application |
| Consists of read-only layers | Has read-only image layers plus a writable layer |
| Multiple containers can use one image | Each container has its own writable layer |

**Real-world example:**

- Image = Blueprint of a house.
- Container = Actual house built using that blueprint.

## 4. Multiple Containers from One Image

We can create multiple containers using the same Docker image.

**Example:**
```bash
docker run -d --name nginx1 -p 8081:80 nginx

docker run -d --name nginx2 -p 8082:80 nginx

docker run -d --name nginx3 -p 8083:80 nginx
```

All three containers use the same Nginx image.

However:
- Each container has its own writable layer.
- Each container has its own isolated runtime environment.
- Changes in one container do not directly affect another container's writable layer.

## 5. Host Port vs Container Port

Docker uses port mapping to allow users to access applications running inside containers.

**Syntax:**
```bash
docker run -d -p HOST_PORT:CONTAINER_PORT nginx
```

Example:
```bash
docker run -d --name nginx1 -p 8081:80 nginx
```

- Host Port: `8081`
- Container Port: `80`

When we open:

```text
http://localhost:8081
```

The request is forwarded to port `80` inside the container.

### Important Points

- Host port belongs to the host machine.
- Container port is where the application listens inside the container.
- Multiple containers can use the same container port with different host ports.
- Host ports must be available and valid.

**Example:**

| Container | Host Port | Container Port |
|---|---:|---:|
| nginx1 | 8081 | 80 |
| nginx2 | 8082 | 80 |
| nginx3 | 8083 | 80 |

## 6. Docker Image Layers

**Definition:**

Docker Image Layers are individual read-only filesystem changes stacked on top of each other to form a complete Docker Image.

A Docker image is not necessarily one large file. It is built from multiple layers.

### Example Dockerfile

```dockerfile
FROM ubuntu:24.04

RUN apt-get update

RUN apt-get install -y nginx

COPY index.html /var/www/html/

CMD ["nginx", "-g", "daemon off;"]
```

Each filesystem-changing instruction can contribute to an image layer. Not every Dockerfile instruction creates a filesystem layer.

### Benefits of Image Layers

1. **Storage Efficiency:** Common layers can be shared between images.
2. **Faster Builds:** Docker can reuse cached layers.
3. **Reusability:** Multiple images can use the same base layers.

### Important Points

- Image layers are read-only.
- Docker reuses existing layers whenever possible.
- Image layers are shared where their content matches.

## 7. Container Writable Layer

When a container is created, Docker adds a writable layer on top of the read-only image layers.

### Architecture

```text
+-----------------------------+
|   Container Writable Layer  |
|         (Read/Write)        |
+-----------------------------+
|       Image Layer 3         |
|         (Read Only)         |
+-----------------------------+
|       Image Layer 2         |
|         (Read Only)         |
+-----------------------------+
|       Image Layer 1         |
|         (Read Only)         |
+-----------------------------+
```

### Important Points

- Every container gets its own writable layer.
- Changes made inside a container are stored in its writable layer.
- Changes do not modify the original image.
- Deleting a container also deletes its writable layer.
- Other containers created from the same image remain unaffected.

**Example:**

Suppose two containers are created from the same Nginx image.

```text
                 NGINX IMAGE
                /           \
               /             \
       Container 1       Container 2
       Writable Layer    Writable Layer
```

Both containers have separate writable layers.

## 8. Container Lifecycle

A Docker container can move through different states during its lifecycle.

### Main States

| State | Description |
|---|---|
| Created | Container is created but not started |
| Running | Container is executing |
| Paused | Container processes are temporarily paused |
| Stopped | Container is no longer running |
| Deleted | Container has been removed |

### Important Commands

```bash
# Create a container
docker create nginx

# Start a container
docker start <container_id>

# Pause a container
docker pause <container_id>

# Resume a paused container
docker unpause <container_id>

# Stop a container
docker stop <container_id>

# Remove a container
docker rm <container_id>
```

## 9. Removing Containers vs Images

Removing a container does not automatically remove its Docker image.

### Remove a Container

```bash
docker rm my-nginx
```

### Remove an Image

```bash
docker rmi nginx
```

**Important:**

- `docker rm` removes containers.
- `docker rmi` removes image references/images when no container is using the image.
- Deleting all containers does not automatically delete locally stored images.

## 10. Docker Image Management Commands

| Command | Purpose |
|---|---|
| `docker images` | Lists locally available images |
| `docker pull nginx` | Downloads an image |
| `docker inspect nginx` | Displays detailed image information |
| `docker image history nginx` | Displays image layer history |
| `docker rmi nginx` | Removes an image |
| `docker tag` | Adds another tag to an image |

### Examples

```bash
# List images
docker images

# Download an image
docker pull nginx

# Inspect an image
docker inspect nginx

# View image history
docker image history nginx

# Remove an image
docker rmi nginx
```

## 11. Docker Image Tags

A Docker image tag identifies a particular version or variant of an image.

**Syntax:**
```text
IMAGE_NAME:TAG
```

Examples:
```text
nginx:latest
nginx:1.27
nginx:stable
```

### Difference Between latest and Version Tags

- `latest` is a tag, not a guarantee that the image is the newest version.
- `1.27` identifies a particular version series.
- Tags help us select the image version or variant we need.

**Example:**
```bash
docker pull nginx:1.27
```

This downloads the Nginx image with the `1.27` tag.

## 12. Docker Image ID vs Tag

When we execute:

```bash
docker images
```

We see columns such as:

```text
REPOSITORY    TAG       IMAGE ID
nginx         latest    abc123
nginx         1.27      abc123
```

### Repository

The name of the image.

Example: `nginx`

### Tag

Identifies the image version or variant.

Example: `latest`, `1.27`

### Image ID

An identifier for the image's content/configuration.

### Can Multiple Tags Have the Same Image ID?

Yes. Multiple tags can point to the same image ID.

Example:
```bash
docker tag nginx:latest nginx:stable
```

Now `latest` and `stable` can point to the same image ID.

Adding a tag does not create another copy of the image layers.

## 13. Dangling Images

A **Dangling Image** is an image that has no repository name and no tag.

It usually appears as:

```text
REPOSITORY    TAG
<none>        <none>
```

Dangling images can occur when an image is rebuilt or replaced and an older image loses its tag.

### Find Dangling Images

```bash
docker images -f dangling=true
```

### Remove Dangling Images

```bash
docker image prune
```

**Important Difference:**

- `docker image prune` removes dangling images by default.
- `docker image prune -a` removes all images not used by existing containers, not just dangling images.

Use the `-a` option carefully.

## 14. Container Storage and Data Persistence

By default, changes made inside a container are stored in its writable layer.

If we delete the container, its writable layer is also deleted.

Therefore, data stored only in that layer is lost.

### Example: MariaDB Container

Imagine we run a MariaDB container for a Student Registration Application.

If student records are stored only inside the container's writable layer and we delete that container, those records can be lost.

To preserve important data, Docker provides persistent storage mechanisms:

1. Docker Volumes
2. Bind Mounts
3. tmpfs Mounts

### Docker Volume

A Docker Volume is a persistent storage mechanism used to store data outside a container's writable layer.

Benefits:

- Data can survive container deletion.
- Multiple containers can use the same volume when appropriate.
- Docker manages the volume's storage location.
- Useful for databases and other stateful applications.

**Example:**
```bash
docker volume create student-data

docker run -d \
  --name student-db \
  -v student-data:/var/lib/mysql \
  mysql
```

Here:
- `student-data` is the Docker Volume.
- `/var/lib/mysql` is the path inside the container.
- Database files are stored in the volume.

**Note:** This is an illustrative command. A real MySQL deployment also requires the appropriate environment variables and credentials.

---

# Interview Questions and Answers

### Q1. What is a Docker Image?

A Docker Image is a read-only template that contains application code, dependencies, libraries, and configuration required to run an application.

### Q2. What is a Docker Container?

A Docker Container is a lightweight, isolated, runnable instance of a Docker Image.

### Q3. Can we create multiple containers from one image?

Yes. We can create multiple containers from the same image. Each container has its own writable layer and isolated runtime environment.

### Q4. What are Docker Image Layers?

Docker Image Layers are individual read-only filesystem changes stacked on top of each other to form a complete Docker Image.

### Q5. What is a Container Writable Layer?

It is the writable layer added on top of the read-only image layers when a container is created. Changes made inside the container are stored here.

### Q6. What happens to the writable layer when a container is deleted?

The writable layer is deleted along with the container.

### Q7. What is the difference between a Docker Image and a Container?

An image is a read-only template, whereas a container is a runnable instance created from that image.

### Q8. What is port mapping in Docker?

Port mapping connects a port on the host machine to a port inside the container.

Example:
```bash
docker run -d -p 8081:80 nginx
```

### Q9. What is a Docker Image Tag?

A tag identifies a particular version or variant of a Docker Image.

### Q10. Is latest always the newest Docker Image?

No. `latest` is just a tag. It does not guarantee that the image is the newest version.

### Q11. Can two image tags have the same Image ID?

Yes. Multiple tags can point to the same image ID.

### Q12. What is a Dangling Image?

A dangling image is an image without a repository name and tag. It commonly appears as `<none>:<none>`.

### Q13. What is the difference between docker rm and docker rmi?

- `docker rm` removes a container.
- `docker rmi` removes an image.

### Q14. How can we preserve data even after deleting a container?

We can use Docker Volumes or Bind Mounts to store data outside the container's writable layer.

---

# Quick Revision

| Concept | Remember |
|---|---|
| Docker Image | Read-only template |
| Docker Container | Runnable instance of an image |
| Image Layers | Read-only filesystem layers |
| Writable Layer | Stores container changes |
| Host Port | Port on host machine |
| Container Port | Port inside container |
| Image Tag | Version or variant identifier |
| Image ID | Image content/configuration identifier |
| Dangling Image | Image without repository name and tag |
| Docker Volume | Persistent storage outside writable layer |

**End of Topic: Docker Images and Containers**
