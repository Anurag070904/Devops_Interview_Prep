# Dockerfile Notes --- Complete Learning Guide

## 1. What is a Dockerfile?

A **Dockerfile** is a text file that contains instructions to build a
Docker image.

A Docker image is a packaged template containing the application, its
dependencies, runtime, and required files. A container is a running
instance of that image.

### Basic flow

``` text
Application files + Dockerfile
            |
            | docker build
            v
        Docker Image
            |
            | docker run
            v
        Container
```

**Interview definition:**

> A Dockerfile is a text-based instruction file used to automate the
> process of building a Docker image.

------------------------------------------------------------------------

## 2. Important Dockerfile Instructions

### `FROM`

Defines the base image. It is usually the first instruction in a
Dockerfile.

``` dockerfile
FROM nginx:alpine
```

-   `nginx` is the image name.
-   `alpine` is the tag, identifying an Alpine-based Nginx image.
-   Every normal build stage starts with a `FROM` instruction.

**Interview definition:** `FROM` specifies the base image on which the
new image will be built.

### `WORKDIR`

Sets the working directory for subsequent instructions such as `RUN`,
`COPY`, and `CMD`.

``` dockerfile
WORKDIR /app
```

Docker creates the directory if it does not already exist. It is similar
to changing directories with `cd`, but it sets the working directory
inside the image.

### `COPY`

Copies files or directories from the build context into the image.

``` dockerfile
COPY index.html /usr/share/nginx/html/
COPY . .
```

-   The first path is the source in the build context.
-   The second path is the destination inside the image.
-   `COPY . .` copies the current build-context contents into the
    current working directory in the image.

Prefer `COPY` for ordinary file copying because its behavior is
straightforward.

### `ADD`

Copies files into the image, and has extra behavior compared with
`COPY`.

``` dockerfile
ADD archive.tar.gz /app/
```

`ADD` can automatically extract supported local tar archives. It also
supports remote URLs, but remote downloads are usually better handled
with `RUN curl` or `RUN wget` when you need to verify the downloaded
file.

**Rule of thumb:** Use `COPY` by default. Use `ADD` when you
specifically need its extra behavior, such as local tar extraction.

### `RUN`

Executes a command while the image is being built.

``` dockerfile
RUN apt-get update
RUN apt-get install -y curl
```

It is commonly used to install packages, dependencies, or create files.

**Important:** `RUN` happens at image-build time, not each time a
container starts.

### `CMD`

Specifies the default command or arguments used when a container starts.

``` dockerfile
CMD ["nginx", "-g", "daemon off;"]
```

-   `nginx` starts the Nginx server.
-   `-g` passes a global Nginx directive.
-   `daemon off;` keeps Nginx in the foreground, allowing the
    container's main process to remain running.

The exec form (JSON-array form) is generally preferred:

``` dockerfile
CMD ["executable", "argument1", "argument2"]
```

A command supplied after the image name in `docker run` replaces the
image's default `CMD`.

### `ENTRYPOINT`

Defines the main executable for the container.

``` dockerfile
ENTRYPOINT ["echo", "Hello"]
```

You can combine `ENTRYPOINT` with `CMD`:

``` dockerfile
ENTRYPOINT ["echo", "Hello"]
CMD ["Anurag"]
```

Running the image normally prints:

``` text
Hello Anurag
```

Running it with an extra argument:

``` bash
docker run image-name Docker
```

prints:

``` text
Hello Docker
```

Here, `ENTRYPOINT` remains the main command and the runtime argument
replaces the default `CMD` argument.

### `EXPOSE`

Documents the port on which the application is expected to listen inside
the container.

``` dockerfile
EXPOSE 80
```

`EXPOSE` does **not** publish the port to the host by itself. Publish a
port with `docker run -p`.

``` bash
docker run -d -p 8080:80 nginx
```

This maps host port `8080` to container port `80`.

### `ENV`

Sets an environment variable in the image. The variable is available to
later build instructions and to containers created from the image.

``` dockerfile
ENV APP_ENV=production
```

Read it in a shell command with:

``` bash
echo "$APP_ENV"
```

Do not put passwords, tokens, or other secrets in `ENV` in a Dockerfile.
Image configuration and build history can expose values.

### `ARG`

Defines a build-time variable.

``` dockerfile
ARG APP_VERSION=1.0
RUN echo "Building version $APP_VERSION"
```

Pass a value while building:

``` bash
docker build --build-arg APP_VERSION=2.0 -t my-app .
```

`ARG` is primarily for build-time configuration. It is not automatically
available in a running container in the same way as `ENV`.

Do not use `ARG` for secrets: build arguments can be exposed in build
metadata or history. Use BuildKit secret mounts for build-time secrets
when needed.

### `USER`

Sets the user that runs subsequent build instructions and the
container's main process.

``` dockerfile
USER 1001
```

Running an application as a non-root user is a useful security practice
when the application supports it.

------------------------------------------------------------------------

## 3. RUN vs CMD vs ENTRYPOINT

These instructions have different purposes.

  -----------------------------------------------------------------------
  Instruction             When does it work?      Main purpose
  ----------------------- ----------------------- -----------------------
  `RUN`                   During image build      Install packages or
                                                  execute build-time
                                                  commands

  `CMD`                   When container starts   Set the default command
                                                  or default arguments

  `ENTRYPOINT`            When container starts   Define the main
                                                  executable
  -----------------------------------------------------------------------

### Easy way to remember

-   `RUN` = build-time work.
-   `CMD` = default startup command/arguments.
-   `ENTRYPOINT` = main container executable.

Example:

``` dockerfile
FROM alpine
ENTRYPOINT ["echo", "Hello"]
CMD ["Anurag"]
```

``` bash
docker build -t hello-demo .
docker run --rm hello-demo
docker run --rm hello-demo Docker
```

Expected output:

``` text
Hello Anurag
Hello Docker
```

------------------------------------------------------------------------

## 4. COPY vs ADD

  Feature                                              `COPY`   `ADD`
  ---------------------------------------------------- -------- -------
  Copy local files                                     Yes      Yes
  Copy directories                                     Yes      Yes
  Automatically extract supported local tar archives   No       Yes
  Remote URL support                                   No       Yes
  Best default for ordinary copying                    Yes      No

Example:

``` dockerfile
COPY package.json /app/
```

Use `ADD` only when you need its additional behavior:

``` dockerfile
ADD files.tar.gz /app/
```

------------------------------------------------------------------------

## 5. Docker Image Layers and Build Cache

Docker builds an image by processing Dockerfile instructions.
Filesystem-changing instructions commonly create image layers. Metadata
instructions such as `CMD` configure image behavior but do not create a
filesystem layer.

### Why layers matter

-   Layers can be reused between images.
-   Docker can reuse cached build steps.
-   Reusing cache can make builds faster.
-   If a step's inputs change, Docker may need to rebuild that step and
    later dependent steps.

### Example: less efficient order

``` dockerfile
FROM node:24-alpine
WORKDIR /app
COPY . .
RUN npm install
```

If application source code changes, the `COPY . .` step changes and the
dependency-install step may need to run again.

### Better order

``` dockerfile
FROM node:24-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
```

Now dependency files are copied first. If only application source code
changes while the package files stay the same, Docker can often reuse
the dependency-install cache.

**Interview definition:**

> Docker layer caching allows Docker to reuse previously built layers
> when the relevant instruction and its inputs have not changed,
> reducing build time.

------------------------------------------------------------------------

## 6. `.dockerignore`

A `.dockerignore` file tells Docker which files and directories to leave
out of the build context.

Example for a Node.js application:

``` dockerignore
node_modules
dist
.git
*.log
.env
```

### Why use it?

-   Reduces the amount of data sent as the build context.
-   Avoids copying unnecessary local dependencies.
-   Can improve build speed.
-   Helps prevent accidental inclusion of local files.

Do not rely on `.dockerignore` as the only protection for secrets. Keep
secrets out of the build context and use appropriate secret-management
mechanisms.

------------------------------------------------------------------------

## 7. Multi-Stage Builds

A multi-stage Dockerfile uses more than one `FROM` instruction.

A common pattern is:

1.  **Builder stage:** contains tools needed to compile or build the
    application.
2.  **Final stage:** contains only the runtime and the built application
    artifacts needed to run it.

### Why use multi-stage builds?

-   Keeps build tools out of the final image.
-   Usually reduces final image size.
-   Reduces unnecessary packages in production.
-   Separates building the app from running it.

### Java example

``` dockerfile
# Stage 1: Build the Java application
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

# Stage 2: Run the application
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

`COPY --from=builder` copies the generated JAR from the builder stage
into the final stage.

**Interview definition:**

> A multi-stage build uses multiple build stages so that the final image
> can contain only the application artifacts and runtime dependencies,
> without unnecessary build tools.

------------------------------------------------------------------------

## 8. Dockerfile Best Practices

1.  **Choose an appropriate base image.** Prefer a suitable lightweight
    image, but check compatibility before choosing Alpine or another
    minimal image.
2.  **Pin versions where practical.** Avoid relying blindly on `latest`;
    controlled versions make builds more predictable.
3.  **Use `.dockerignore`.** Exclude files that are not needed in the
    build.
4.  **Set `WORKDIR`.** Use a clear application directory instead of
    relying on an unknown default directory.
5.  **Order instructions for caching.** Copy dependency manifests and
    install dependencies before copying frequently changing source
    files.
6.  **Combine related package-install and cleanup commands when
    appropriate.** This can avoid leaving package-manager cache files in
    image layers.
7.  **Use a non-root user.** Run the application with only the
    permissions it needs.
8.  **Prefer `COPY` over `ADD`.** Use `ADD` only when its extra behavior
    is required.
9.  **Do not hardcode secrets.** Avoid passwords and tokens in
    Dockerfiles, `ENV`, or `ARG`.
10. **Use multi-stage builds.** Keep compilers and build tools out of
    the production image when possible.
11. **Use exec form for startup commands.** For example,
    `CMD ["node", "server.js"]`.
12. **Keep the final image focused.** Include only what the application
    needs at runtime.

------------------------------------------------------------------------

## 9. Building and Running an Image

Assume the Dockerfile is in the current directory.

### Build

``` bash
docker build -t my-first-app:v1 .
```

Meaning:

-   `docker build` builds an image.
-   `-t` assigns a name and tag.
-   `my-first-app` is the image name.
-   `v1` is the tag.
-   `.` is the build context (the current directory).

### List images

``` bash
docker images
```

### Run a container

``` bash
docker run -d -p 8080:80 --name my-container my-first-app:v1
```

-   `-d` runs in detached mode.
-   `-p 8080:80` maps host port 8080 to container port 80.
-   `--name` gives the container a readable name.

### Check running containers

``` bash
docker ps
```

### View logs

``` bash
docker logs my-container
```

### Stop and remove

``` bash
docker stop my-container
docker rm my-container
```

------------------------------------------------------------------------

## 10. React + Node.js Production Dockerfile (Vite)

For a Vite React application, a common production approach is:

-   Use Node.js to install dependencies and build the React app.
-   The build output is placed in the `dist/` directory.
-   Use Nginx in the final stage to serve the static files.
-   Do not include Node.js build tools in the final image unless the
    application needs them at runtime.

### Example project structure

``` text
react-docker/
├── src/
├── public/
├── package.json
├── package-lock.json
├── index.html
├── vite.config.js
├── Dockerfile
└── .dockerignore
```

### Dockerfile

``` dockerfile
# STAGE 1: BUILD THE REACT APPLICATION
FROM node:24-alpine AS builder

# Set the working directory inside the builder image
WORKDIR /app

# Copy dependency manifests first for better cache reuse
COPY package*.json ./

# Install exact dependency versions from package-lock.json
RUN npm ci

# Copy the remaining application source code
COPY . .

# Build the production version of the React app
RUN npm run build


# STAGE 2: SERVE THE BUILD USING NGINX
FROM nginx:alpine

# Copy the Vite build output from the builder stage
COPY --from=builder /app/dist /usr/share/nginx/html

# Document the port used by Nginx
EXPOSE 80

# Keep Nginx running in the foreground
CMD ["nginx", "-g", "daemon off;"]
```

### `.dockerignore`

``` dockerignore
node_modules
dist
.git
*.log
.env
```

### Build the React image

``` bash
docker build -t react-frontend:v1 .
```

### Run the container

``` bash
docker run -d -p 8080:80 --name react-app react-frontend:v1
```

### Verify

``` bash
docker ps
docker logs react-app
curl http://localhost:8080
```

Then open port `8080` in the lab environment if it provides a
port-preview feature.

### Understand the Dockerfile step by step

  -----------------------------------------------------------------------
  Instruction                         Explanation
  ----------------------------------- -----------------------------------
  `FROM node:24-alpine AS builder`    Starts the Node.js build stage and
                                      names it `builder`.

  `WORKDIR /app`                      Sets `/app` as the working
                                      directory.

  `COPY package*.json ./`             Copies package manifest and lock
                                      files first.

  `RUN npm ci`                        Installs the locked dependencies.

  `COPY . .`                          Copies the application source into
                                      `/app`.

  `RUN npm run build`                 Creates the production build,
                                      normally in `dist/` for Vite.

  `FROM nginx:alpine`                 Starts a fresh final stage based on
                                      Nginx.

  `COPY --from=builder ...`           Copies only the built static files
                                      from the builder stage.

  `EXPOSE 80`                         Documents the Nginx container port.

  `CMD [...]`                         Starts Nginx in the foreground.
  -----------------------------------------------------------------------

**Interview explanation:**

> In this multi-stage Dockerfile, the first stage uses Node.js to
> install dependencies and build the React application. The second stage
> uses Nginx to serve the generated static files. This keeps Node.js
> build tools out of the final production image and helps keep it
> smaller.

**Note:** If the React app uses client-side routes, refreshing a nested
route may require an Nginx configuration that falls back to `index.html`
(for example, using `try_files`). The basic example above is sufficient
for a simple first deployment.

------------------------------------------------------------------------

## 11. Common Interview Questions and Answers

### Q1. What is a Dockerfile?

A Dockerfile is a text file containing instructions used to build a
Docker image.

### Q2. What is the difference between an image and a container?

An image is the packaged template. A container is a running or stopped
instance created from an image.

### Q3. What is the difference between `RUN` and `CMD`?

`RUN` executes commands while building the image. `CMD` defines the
default command or arguments when a container starts.

### Q4. What is the difference between `CMD` and `ENTRYPOINT`?

`CMD` provides a default command or default arguments that can be
replaced at runtime. `ENTRYPOINT` defines the main executable; runtime
arguments are generally passed to it.

### Q5. What is the difference between `COPY` and `ADD`?

Both copy files into an image. `ADD` also supports automatic extraction
of supported local tar archives and remote URLs. `COPY` is preferred for
normal copying.

### Q6. What is a Docker image layer?

A layer is a filesystem change or build result that contributes to an
image. Layers can be reused and cached between builds.

### Q7. What is Docker build cache?

Docker reuses the results of unchanged build steps when their
instructions and inputs match, helping speed up later builds.

### Q8. Why do we use `.dockerignore`?

It excludes unnecessary files from the build context, which can reduce
build time and avoid including unwanted local files.

### Q9. What is a multi-stage build?

It uses multiple `FROM` stages, commonly building in one stage and
copying only the required artifacts into a smaller runtime stage.

### Q10. Why use Nginx for a React production build?

A typical React production build consists of static HTML, CSS, and
JavaScript files. Nginx can serve those files efficiently without
needing the Node.js build environment in the final image.

### Q11. Does `EXPOSE` publish a port?

No. It documents the intended container port. Use
`docker run -p host_port:container_port` to publish a port.

### Q12. What is the difference between `ARG` and `ENV`?

`ARG` is intended for build-time variables. `ENV` sets environment
variables that are available in the image configuration and running
container. Neither should be used as a safe place for secrets.

------------------------------------------------------------------------

## 12. Quick Revision Cheat Sheet

  Instruction / concept   Remember
  ----------------------- -------------------------------------------------------
  `FROM`                  Choose the base image
  `WORKDIR`               Set working directory
  `COPY`                  Copy files into image
  `ADD`                   Copy plus extra features such as local tar extraction
  `RUN`                   Execute during build
  `CMD`                   Default startup command/arguments
  `ENTRYPOINT`            Main container executable
  `EXPOSE`                Document container port
  `ENV`                   Set environment variable
  `ARG`                   Build-time variable
  `USER`                  Set execution user
  `.dockerignore`         Exclude files from build context
  Image layers            Reusable filesystem changes/build results
  Build cache             Reuse unchanged build steps
  Multi-stage build       Build in one stage, run in a focused final stage

## 13. Practice Tasks

Try these tasks in your Docker lab:

1.  Create a Dockerfile for a simple Nginx HTML page.
2.  Build it with `docker build -t my-web:v1 .`.
3.  Run it with `docker run -d -p 8080:80 --name web my-web:v1`.
4.  Change the HTML file, rebuild, and observe how Docker uses or
    invalidates cache.
5.  Create a Dockerfile that uses both `ENTRYPOINT` and `CMD`.
6.  Build a multi-stage React application using Node.js and Nginx.
7.  Add a `.dockerignore` file and inspect which files are sent as build
    context.
8.  Explain `RUN`, `CMD`, and `ENTRYPOINT` aloud as interview answers.

------------------------------------------------------------------------

**Learning tip:** Understand what each instruction does, when it runs
(build time or container start time), and why it is used. Practice the
commands instead of memorizing only the definitions.
