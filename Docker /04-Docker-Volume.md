# Docker Storage -- GitHub Notes

## 1. Understanding Docker Storage

A container has a writable layer on top of its read-only image layers.
Data written only to this container layer is tied to that container's
lifecycle.

If the container is removed, its writable-layer data is removed too. To
retain data independently of a container, Docker provides storage
mounts:

1.  **Volumes** -- Docker-managed persistent storage.
2.  **Bind mounts** -- mount a specific host file or directory into a
    container.
3.  **tmpfs mounts** -- temporary memory-backed storage.

## 2. Container Writable Layer and Copy-on-Write

-   Docker image layers are read-only.
-   Each container gets its own writable layer.
-   Containers created from the same image can share the read-only image
    layers, but they do not share their writable layers.
-   Creating or changing a file in one container's writable layer does
    not automatically affect another container.
-   When a container modifies a file that exists in a read-only image
    layer, Docker's storage driver uses **Copy-on-Write (CoW)**: it
    makes the file available in the container's writable layer and
    applies the change there.
-   Removing the container removes its writable layer and the changes
    stored only there.

**Important:** CoW is about the container's writable layer. A mounted
volume or bind mount is separate storage.

## 3. Docker Volumes

### 3.1 What is a Docker volume?

A Docker volume is persistent storage managed by Docker. It exists
independently of a container's writable layer and can be mounted into
one or more containers.

Typical uses: - Database data - Application uploads - Persistent
application files - Data that must survive container replacement

A volume is not deleted automatically just because its container is
removed.

### 3.2 Named and anonymous volumes

**Named volume:** created with a human-readable name.

``` bash
docker volume create student-data

docker run -d \
  --name student-app \
  --mount type=volume,source=student-data,target=/app/data \
  nginx
```

**Anonymous volume:** Docker generates the volume name when a volume is
mounted without an explicit source name.

``` bash
docker run -d \
  --name anonymous-volume-demo \
  -v /var/lib/app-data \
  nginx
```

Both named and anonymous volumes can outlive a container. Persistence
does not mean Docker will never remove them; a user or cleanup command
can remove an unused volume.

### 3.3 `-v` and `--mount`

Short `-v` syntax:

``` bash
docker run -d \
  --name web1 \
  -v website-data:/usr/share/nginx/html \
  nginx
```

Explicit `--mount` syntax:

``` bash
docker run -d \
  --name web2 \
  --mount type=volume,source=website-data,target=/usr/share/nginx/html \
  nginx
```

For a named volume: - `-v volume-name:container-path` mounts a named
volume. - `--mount type=volume,source=volume-name,target=container-path`
is the explicit form. - With `-v`, Docker creates the named volume if it
does not exist. - With `--mount`, the source volume normally must
already exist; create it first.

### 3.4 Volume lifecycle

``` bash
# Create a volume
docker volume create app-data

# List volumes
docker volume ls

# Inspect a volume
docker volume inspect app-data

# Remove a volume (only when no container references it)
docker volume rm app-data

# Remove unused anonymous volumes
docker volume prune

# Remove all unused volumes, including named volumes
docker volume prune -a
```

A volume cannot be removed while a container still references it, even
if that container is stopped. Remove the referencing container first:

``` bash
docker rm -f student-app
docker volume rm student-data
```

Be careful with prune commands: they permanently remove eligible unused
volumes and their data.

### 3.5 Mounting a volume into a container

``` bash
docker run -d \
  --name nginx-site \
  -v website-data:/usr/share/nginx/html \
  nginx
```

-   `website-data` is the volume name.
-   `/usr/share/nginx/html` is the mount destination inside the
    container.
-   Volume mounts are read-write by default.

Read-only volume mount:

``` bash
docker run -d \
  --name nginx-readonly \
  --mount type=volume,source=website-data,target=/usr/share/nginx/html,readonly \
  nginx
```

The read-only setting applies to that particular mount. It does not make
the underlying volume globally read-only for every other container.

### 3.6 Sharing one volume between containers

``` bash
docker run -d --name app1 \
  -v shared-data:/data \
  nginx

docker run -d --name app2 \
  -v shared-data:/data \
  nginx
```

Both containers access the same volume data. A file written by one can
be read by the other, subject to permissions and application behavior.

Docker does not provide application-level locking or safe coordination
for concurrent writes. The application must handle concurrent access
correctly.

### 3.7 What happens when an empty volume is mounted?

When a **new, empty volume** is mounted over a directory that already
contains files in the image, Docker normally copies the existing
image-directory contents into the empty volume.

Example: an NGINX image contains a default page in
`/usr/share/nginx/html`. Mounting a new empty volume there normally
initializes the volume with those files.

For `--mount`, the `volume-nocopy` option disables this initial copy:

``` bash
docker run -d \
  --name nginx-no-copy \
  --mount type=volume,source=website-data,target=/usr/share/nginx/html,volume-nocopy \
  nginx
```

This copy behavior applies to an empty volume. Docker does not overwrite
an already populated volume with the image directory's contents.

### 3.8 Mount obscuring

When a volume is mounted at a container path, the mounted volume's
contents appear at that path and hide the directory's underlying image
contents for as long as the mount is active.

The hidden image files are not deleted; they are simply obscured by the
mount.

### 3.9 Volume drivers

-   The default `local` volume driver stores volume data on the local
    Docker host.
-   A volume with the same name on two separate Docker hosts is not
    automatically shared; each host has its own local volume and data.
-   External storage systems can be integrated through volume drivers or
    plugins (for example, an appropriately configured network
    filesystem).
-   Sharing external storage across hosts requires correct
    driver/storage configuration and application support for concurrent
    access.

On a typical Linux Docker Engine installation, a local volume may be
stored under:

``` text
/var/lib/docker/volumes/<volume-name>/_data
```

The exact location can vary by Docker environment and daemon
configuration. Prefer Docker volume commands rather than manually
changing Docker-managed volume files.

## 4. Bind Mounts

A bind mount maps a specific path from the Docker host into a path
inside the container.

``` bash
docker run -d \
  --name dev-web \
  -v /home/user/project:/usr/share/nginx/html \
  -p 8080:80 \
  nginx
```

-   `/home/user/project` is the host path.
-   `/usr/share/nginx/html` is the container path.
-   Host changes are visible inside the container.
-   Changes made by the container are reflected on the host when the
    mount is read-write.

Explicit syntax:

``` bash
docker run -d \
  --name dev-web \
  --mount type=bind,source=/home/user/project,target=/usr/share/nginx/html \
  -p 8080:80 \
  nginx
```

Read-only bind mount:

``` bash
docker run -d \
  --name config-reader \
  --mount type=bind,source=/home/user/config,target=/app/config,readonly \
  nginx
```

**Important difference:** If the host source directory is empty,
mounting it over a non-empty image directory hides the image's files.
Docker does not copy the image directory's files into the host directory
as it normally does when initializing a new empty volume.

Bind mounts are useful for local development, source code, and
host-managed configuration. They require care because a read-write mount
can allow a container to modify or delete files in the mounted host
directory.

## 5. Docker Volumes vs Bind Mounts

  -----------------------------------------------------------------------
  Feature                 Docker volume           Bind mount
  ----------------------- ----------------------- -----------------------
  Storage location        Docker-managed          Specific host path

  Created/managed by      Docker                  User manages host path

  Common use              Database and persistent Development code and
                          app data                host configuration

  Host path dependency    Less dependent on a     Depends on the
                          chosen project path     specified host path

  Empty destination       New empty volume is     Host directory contents
  behavior                normally initialized    cover/hide image
                          from image directory    directory contents; no
                          contents                copy

  Survives container      Yes, unless the volume  Yes, unless host data
  removal                 is removed              is deleted

  Host filesystem access  Through Docker-managed  Direct access to the
                          volume                  selected host path
  -----------------------------------------------------------------------

Examples:

``` bash
# Named volume
docker volume create mysql-data
docker run -d --name mysql-db \
  -v mysql-data:/var/lib/mysql \
  mysql:8
```

``` bash
# Bind mount
docker run -d --name web-app \
  -v /home/user/project:/app \
  nginx
```

**Selection guide:** - Choose a Docker volume for data such as a
database directory that should persist independently of a container. -
Choose a bind mount when the host path itself is important, such as when
a developer edits source files on the host and wants the container to
see those edits. - Both can retain data after container removal,
provided the volume or host data is not deleted.

## 6. tmpfs Mounts

A tmpfs mount provides temporary memory-backed storage for a container.
It is not intended for persistent data.

``` bash
docker run -d \
  --name temp-container \
  --mount type=tmpfs,destination=/app/temp \
  nginx
```

Write and read a temporary file:

``` bash
docker exec temp-container sh -c \
  "echo 'Hello Docker' > /app/temp/test.txt"

docker exec temp-container cat /app/temp/test.txt
```

Set a maximum tmpfs size:

``` bash
docker run -d \
  --name temp-container \
  --mount type=tmpfs,destination=/app/temp,tmpfs-size=64m \
  nginx
```

-   `type=tmpfs` selects a tmpfs mount.
-   `destination=/app/temp` is the mount path in the container.
-   `tmpfs-size=64m` sets the maximum size to 64 MiB.

Use tmpfs for temporary files or data that only needs to exist while the
container is running. tmpfs consumes host memory, and swap/configuration
behavior means it should not be treated as an absolute guarantee that
sensitive data can never reach disk.

## 7. Interview Questions and Answers

### Q1. Why can data disappear when a container is deleted?

Data written only to the container's writable layer is tied to that
container. Removing the container removes that writable layer. Use a
volume or bind mount when data must survive container replacement.

### Q2. What is the difference between an image layer and a container writable layer?

Image layers are read-only and can be shared by containers created from
the same image. Each container has its own writable layer for changes
made by that container.

### Q3. What is Copy-on-Write in Docker?

When a container modifies a file originating in a read-only image layer,
Docker's storage driver makes a copy available in that container's
writable layer and applies the modification there. The original image
layer remains unchanged.

### Q4. Does removing a container also remove its named volume?

No. Removing a container normally leaves its named volume intact. The
volume can be reused by a replacement container and removed separately
when no container references it.

### Q5. Can Docker remove a volume that is referenced by a stopped container?

No. A stopped container can still reference the volume. Remove the
container before removing the volume.

### Q6. What is the difference between `-v` and `--mount`?

Both can mount volumes and bind mounts. `--mount` uses explicit
key-value options and is generally easier to read. For a missing named
volume, `-v` creates it automatically, whereas `--mount` normally
reports an error until the volume has been created.

### Q7. Can two containers use the same named volume?

Yes. Both containers can access the same volume data. However, Docker
does not coordinate application-level concurrent writes; the application
must handle them safely.

### Q8. If one container mounts a volume read-only and another mounts it read-write, can the read-only container see new files written by the other?

Yes, it can read the shared data, subject to normal filesystem
permissions. It cannot write through its read-only mount. The read-only
option applies to that mount, not globally to the volume.

### Q9. What happens when a new empty volume is mounted over a non-empty image directory?

Docker normally copies the image directory's existing contents into the
new empty volume. This behavior can be disabled with the `volume-nocopy`
option.

### Q10. What does mount obscuring mean?

The mounted filesystem appears at the target path and hides the target
directory's underlying image contents while mounted. The underlying
files are not deleted.

### Q11. What happens if an empty bind-mounted host directory is mounted over a directory containing files in the image?

The empty host directory hides the image directory's files. Docker does
not copy those image files into the host directory.

### Q12. Are two local volumes with the same name on different Docker hosts shared?

No. Each host has its own local volume. Cross-host sharing requires an
appropriately configured external storage backend or volume driver.

### Q13. A MySQL container must retain its database files after the container is replaced. Which mount would you choose?

A named Docker volume is a typical choice because it is Docker-managed
and independent of the container lifecycle. In production, select a
storage backend that also meets durability, backup, performance, and
availability requirements.

### Q14. A developer edits `index.html` on the host and wants NGINX to serve the change immediately without rebuilding the image. Which mount would you choose?

A bind mount is suitable because it maps the host project directory
directly into the NGINX document root.

### Q15. What is one security risk of a read-write bind mount?

The container can modify or delete files within the mounted host
directory. Avoid mounting sensitive host paths and use read-only mounts
when write access is not required.

### Q16. When would you use tmpfs instead of a volume?

Use tmpfs when data is temporary and should be held in memory rather
than retained as persistent application data. Do not use it for data
that must survive container replacement.

### Q17. Does tmpfs provide persistent storage?

No. tmpfs is temporary memory-backed storage and is not intended to
preserve data across container stop/removal or host restart.

## 8. Quick Revision

-   **Writable layer:** container-specific, removed with the container.
-   **Volume:** Docker-managed persistent storage.
-   **Named volume:** volume with a user-provided name.
-   **Anonymous volume:** volume with a Docker-generated name.
-   **Bind mount:** maps a chosen host path into a container.
-   **tmpfs:** temporary memory-backed mount.
-   **Read-only mount:** prevents writes through that particular mount.
-   **Mount obscuring:** mounted content hides the target directory's
    underlying content.
-   **Volume driver:** integrates Docker volumes with local or external
    storage backends.
-   **Persistence:** data survives container removal only while the
    volume or host data itself remains available.
