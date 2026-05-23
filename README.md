# Docker: Zero to Hero

> A comprehensive guide to learning Docker with practical examples. Contributions are welcome!

---

## Table of Contents

- [What is a Container?](#what-is-a-container)
- [Containers vs Virtual Machines](#containers-vs-virtual-machines)
- [Why Are Containers Lightweight?](#why-are-containers-lightweight)
- [Docker Overview](#docker-overview)
  - [What is Docker?](#what-is-docker)
  - [Docker Architecture](#docker-architecture)
  - [Docker Lifecycle](#docker-lifecycle)
  - [Key Terminology](#key-terminology)
- [Install Docker](#install-docker)
- [Getting Started](#getting-started)
  - [Build Your First Image](#build-your-first-docker-image)
  - [Run Your First Container](#run-your-first-docker-container)
  - [Push to DockerHub](#push-the-image-to-dockerhub)

---

## What is a Container?

A container is a standard unit of software that packages up code and all its dependencies so the application runs quickly and reliably across computing environments. A Docker container image is a lightweight, standalone, executable package that includes everything needed to run an application: code, runtime, system tools, libraries, and settings.

**In simple terms:** a container is a bundle of your application, its required libraries, and the minimum system dependencies needed to run it.

---

## Containers vs Virtual Machines

Containers and virtual machines both isolate applications and their dependencies, but they differ in important ways:

| Feature | Containers | Virtual Machines |
|---|---|---|
| **Resource Usage** | Lightweight — share the host OS kernel | Heavy — include a full OS and hypervisor |
| **Portability** | Highly portable across compatible hosts | Less portable; requires a matching hypervisor |
| **Security** | Process-level isolation | Stronger isolation via separate OS per VM |
| **Startup Time** | Seconds | Minutes |
| **Management** | Simpler and faster to manage | More complex |

---

## Why Are Containers Lightweight?

Containers use **containerization** to share the host OS kernel and libraries while still providing application isolation. They don't bundle a full operating system — only what's needed to run the specific application.

**Example:** The official Ubuntu base image used in containers is around **~22 MB**, while a full Ubuntu VM image is around **~2.3 GB** — roughly 100× larger.

### Files and Folders in Container Base Images

```
/bin    — Binary executables (ls, cp, ps)
/sbin   — System binaries (init, shutdown)
/etc    — Configuration files for system services
/lib    — Libraries used by binary executables
/usr    — User applications, libraries, and documentation
/var    — Variable data: logs, spools, temp files
/root   — Home directory of the root user
```

### What Containers Borrow from the Host OS

```
Host file system   — Accessible via bind mounts (read/write)
Networking stack   — Provides container network connectivity
System calls       — Kernel handles calls for CPU, memory, I/O
Namespaces         — Isolates file system, PID, and network per container
cgroups            — Limits and controls resource usage (CPU, memory, I/O)
```

> **Note:** Containers are isolated from the host and from each other — changes inside a container don't affect the host or sibling containers.

---

## Docker Overview

### What is Docker?

Docker is a containerization platform that makes it easy to:

- **Build** container images from a `Dockerfile`
- **Run** containers from those images
- **Push** images to registries like Docker Hub or Quay.io

> Containerization is the **concept**; Docker is the **implementation**.

---

### Docker Architecture

Docker uses a client–server architecture:

- **Docker Daemon (`dockerd`)** — The brain of Docker. It listens for API requests and manages images, containers, networks, and volumes. If the daemon goes down, Docker stops functioning.
- **Docker Client (`docker`)** — The CLI tool users interact with. Sends commands to the daemon via the Docker API.
- **Docker Desktop** — A GUI application for Mac, Windows, and Linux that bundles the daemon, client, Compose, Kubernetes, and more.
- **Docker Registries** — Storage for Docker images. Docker Hub is the default public registry.

---

### Docker Lifecycle

```
docker build   →   Creates a Docker image from a Dockerfile
docker run     →   Runs a container from an image
docker push    →   Pushes an image to a registry
```

---

### Key Terminology

| Term | Description |
|---|---|
| **Dockerfile** | A text file with step-by-step instructions to build a Docker image |
| **Image** | A read-only, layered template used to create containers |
| **Container** | A running instance of an image |
| **Registry** | A storage and distribution system for Docker images (e.g., Docker Hub) |
| **Docker Daemon** | Background service managing Docker objects |
| **Docker Client** | CLI used to interact with the daemon |

---

## Install Docker

Full installation instructions for all platforms:
👉 [https://docs.docker.com/get-docker/](https://docs.docker.com/get-docker/)

### Quick Install on Ubuntu (EC2 or local)

```bash
sudo apt update
sudo apt install docker.io -y
```

### Start Docker and Grant Access

**Verify the daemon is running:**

```bash
sudo systemctl status docker
```

**Start the daemon if it's not running:**

```bash
sudo systemctl start docker
```

**Add your user to the Docker group** (replace `ubuntu` with your username):

```bash
sudo usermod -aG docker ubuntu
```

> **Note:** Log out and back in for the group change to take effect.

---

### Verify the Installation

```bash
docker run hello-world
```

Expected output (abbreviated):

```
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

**If you see a permission error:**

```
docker: Got permission denied while trying to connect to the Docker daemon socket...
```

This means either the daemon isn't running or your user isn't in the `docker` group. Follow the steps above.

---

## Getting Started

### Clone This Repository

```bash
git clone https://github.com/your-org/docker-zero-to-hero
cd docker-zero-to-hero/examples
```

### Log In to Docker Hub

[Create a free account](https://hub.docker.com/) if you don't have one.

```bash
docker login
```

---

### Build Your First Docker Image

```bash
docker build -t <your-dockerhub-username>/my-first-docker-image:latest .
```

**Example output:**

```
Sending build context to Docker daemon  992.8kB
Step 1/6 : FROM ubuntu:latest
...
Successfully built 960d37536dcd
Successfully tagged my-first-docker-image:latest
```

**Verify the image was created:**

```bash
docker images
```

```
REPOSITORY                  TAG       IMAGE ID       CREATED          SIZE
my-first-docker-image       latest    960d37536dcd   26 seconds ago   467MB
ubuntu                      latest    58db3edaf2be   13 days ago      77.8MB
hello-world                 latest    feb5d9fea6a5   16 months ago    13.3kB
```

---

### Run Your First Docker Container

```bash
docker run -it my-first-docker-image
```

**Output:**

```
Hello World
```

---

### Push the Image to DockerHub

```bash
docker push <your-dockerhub-username>/my-first-docker-image
```

**Output:**

```
Using default tag: latest
The push refers to repository [docker.io/your-username/my-first-docker-image]
896818320e80: Pushed
b8088c305a52: Pushed
69dd4ccec1a0: Pushed
latest: digest: sha256:6e49841ad9e720a... size: 1157
```

---

## Next Steps

Head into the [`examples/`](./examples) folder to write your first `Dockerfile` and work through progressively more advanced use cases.

Happy containerizing! 🐳
