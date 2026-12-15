
# Day 10 — Docker Fundamentals & Docker Run

**Contents:** [Overview](#1-practical-overview) · [Objectives](#2-learning-objectives) · [What is Docker?](#3-introduction-to-docker) · [Why Docker?](#4-why-do-we-use-docker) · [Architecture](#5-docker-architecture) · [Prerequisites](#6-prerequisites) · [Install](#7-installing-docker-on-ubuntu) · [Verify](#8-verifying-the-installation) · [Hello World](#9-running-the-first-docker-container) · [Permissions](#10-configuring-docker-user-permissions) · [Images](#11-working-with-docker-images) · [Build](#12-building-a-docker-image) · [Run](#13-running-a-docker-container) · [Manage](#14-managing-docker-containers) ·  · [Commands](#16-additional-useful-docker-commands) 

---

# Day 10 — Docker Fundamentals

## 1. Practical overview

| Item | Details |
|---|---|
| Day | 10 |
| Topic | Introduction to Docker and basic Docker commands |
| Environment | Ubuntu EC2 instance on AWS |
| Tool | Docker (`docker.io` package) |
| Skill level | Beginner |
| Application used | Java workshop application (`workshop-app`) |
| Objective | Install Docker, build an image, run a container with port mapping and manage it |
| Expected outcome | A working Docker installation, an image named `workshop-app:v1` and a running container reachable on port `8081` |

## 2. Learning objectives

After completing this practical, you will be able to:

- Explain what Docker, images, containers and Dockerfiles are.
- Describe Docker's client–server architecture.
- Install Docker on Ubuntu and verify the installation.
- Run a container using `docker run`.
- Allow a normal user to run Docker commands without `sudo`.
- List images using `docker images`.
- Build an image using `docker build`.
- Run a container in the foreground and in detached mode with port mapping.
- View and manage containers using `docker ps`, `docker stop`, `docker start`, `docker logs` and related commands.
- Open a shell inside a running container using `docker exec`.

---

## 3. Introduction to Docker

**Docker** is an open-source platform used to develop, package and run applications inside containers.

A **container** is a lightweight, isolated environment that holds an application together with the libraries, dependencies and configuration it needs to run. Docker helps an application run the same way in development, testing and production.

> **Example:** A Java application can be packaged into a Docker image and run inside a container on an Ubuntu EC2 instance. It will behave the same on any other machine that runs Docker.

### Important Docker terminology

| Term | Description |
|---|---|
| Docker | Platform used to build and run containers |
| Docker Image | Read-only template containing an application and its dependencies |
| Docker Container | A running instance of a Docker image |
| Dockerfile | Text file containing the instructions to build a Docker image |
| Docker Engine | Software responsible for building and running containers |
| Docker Hub | Public registry used to store and share Docker images |
| Docker Registry | System used to store and distribute Docker images |

> **Image vs container:** An image is like a recipe or a blueprint. A container is the dish made from that recipe. You can create many containers from one image.

---

## 4. Why do we use Docker?

| Benefit | Explanation |
|---|---|
| **Portability** | Applications can run across different environments |
| **Isolation** | Each container runs in its own isolated environment |
| **Lightweight** | Containers share the host operating system kernel, so they generally need fewer resources than virtual machines |
| **Consistency** | Applications behave the same in development, testing and production |
| **Scalability** | Multiple containers can be created to run several instances of an application |

### Containers vs virtual machines

| Feature | Virtual machine | Docker container |
|---|---|---|
| Operating system | Has its own full guest OS | Shares the host OS kernel |
| Size | Large (often gigabytes) | Small (often megabytes) |
| Start-up time | Minutes | Seconds |
| Resource usage | Higher | Lower |

---

## 5. Docker architecture

Docker follows a **client–server architecture**.

| Component | Role |
|---|---|
| **Docker Client** | Lets users interact with Docker by typing commands |
| **Docker Daemon** | Runs in the background and manages images, containers, networks and volumes |
| **Docker Images** | Templates used to create containers |
| **Docker Containers** | Isolated environments in which applications run |
| **Docker Registry** | Stores and distributes Docker images (for example, Docker Hub) |

### Basic workflow

```text
 Docker Client  ------>  Docker Daemon  ------>  Docker Image  ------>  Docker Container
 (you type a             (does the work          (template)             (running
  docker command)         in the background)                             application)
                               |
                               | pulls images if not found locally
                               v
                        Docker Registry (Docker Hub)
```

> **In simple words:** You type a command in the Docker client. The client sends it to the Docker daemon. The daemon uses an image to create and run a container. If the image is not on your machine, the daemon downloads it from the registry.

---

## 6. Prerequisites

Before starting, make sure you have the following.

| Requirement | Details |
|---|---|
| Ubuntu EC2 instance | A running Ubuntu instance on AWS |
| SSH access | You are connected to the instance through a terminal |
| Internet access | Needed to download packages and images |
| Application files | A folder containing the Java workshop application and its `Dockerfile` (needed from Section 12) |
| Security group rule | Inbound rule allowing TCP port `8081` (needed to open the application in a browser in Section 13) |

> **Note:** Commands in this guide are run on the **Ubuntu EC2 instance**, not on your Windows laptop.

---

## 7. Installing Docker on Ubuntu

### Step 7.1 — Update the package list

**Aim:** Refresh the list of available packages from the Ubuntu repositories.

```bash
sudo apt update
```

| Part | Meaning |
|---|---|
| `sudo` | Runs the command with administrator privileges |
| `apt` | Ubuntu's package management tool |
| `update` | Refreshes the list of available packages |

**Expected behavior:** Ubuntu contacts its repositories and lists the package sources. The last lines usually say that packages can be upgraded. No errors should appear.

### Step 7.2 — Install Docker

**Aim:** Install Docker from the Ubuntu repositories.

```bash
sudo apt install docker.io -y
```

| Part | Meaning |
|---|---|
| `sudo` | Runs the command as administrator |
| `apt install` | Installs the named package |
| `docker.io` | The Docker package available in the Ubuntu repositories |
| `-y` | Automatically answers "yes" to the confirmation prompt |

**Expected behavior:** Ubuntu downloads and installs Docker and its dependencies. This may take a minute or two. The command finishes without errors.

### Step 7.3 — List files and directories

**Aim:** Check the contents of the current working directory.

```bash
ls
```

| Part | Meaning |
|---|---|
| `ls` | **L**i**s**ts the files and folders in the current directory |

**Expected behavior:** The files and folders in your current directory are shown. This is a quick check that you are in the correct location before continuing.

<img width="525" height="132" alt="image" src="https://github.com/user-attachments/assets/86b11e21-9504-45a4-a4d0-91bc8f035c4c" />

**Result:** Docker is installed on the Ubuntu instance.

---

## 8. Verifying the installation

### Step 8.1 — Check the Docker version

**Aim:** Confirm that the Docker command-line tool is available.

```bash
docker -v
```

| Part | Meaning |
|---|---|
| `docker` | The Docker command-line tool |
| `-v` | Prints the installed version |

**Expected output**
<img width="743" height="182" alt="image" src="https://github.com/user-attachments/assets/e025bdd8-fda1-4267-970d-2b17a12290b9" />
---

## 9. Running the first Docker container

### Step 9.1 — Run the Hello World image

**Aim:** Verify that Docker is installed and working correctly by running a small test container.

```bash
sudo docker run hello-world
```

| Part | Meaning |
|---|---|
| `sudo` | Runs the command as administrator (needed until Section 10 is completed) |
| `docker run` | Creates and starts a container from an image |
| `hello-world` | The name of the image to run |

**What happens behind the scenes:**

1. The Docker client contacts the Docker daemon.
2. The daemon looks for the `hello-world` image locally.
3. If the image is not found, the daemon **pulls** (downloads) it from Docker Hub.
4. The daemon creates a container from the image and runs it.
5. The container prints a message and exits.

**Expected output** (shortened):

<img width="1270" height="842" alt="image" src="https://github.com/user-attachments/assets/21e153d0-590d-46d5-8735-ccb12283a84e" />


**Result:** Docker can pull an image and run a container.

---

## 10. Configuring Docker user permissions

Docker commands may need `sudo` at first. This is because your user does not yet have permission to access the Docker daemon. If you run `docker ps` now, you will probably see a message like:

```text
permission denied while trying to connect to the Docker daemon socket
```

The following steps let the `ubuntu` user run Docker commands **without** `sudo`.

### Step 10.1 — Add the user to the `docker` group

**Aim:** Give the `ubuntu` user access to the Docker daemon.

```bash
sudo usermod -aG docker ubuntu
```

| Part | Meaning |
|---|---|
| `usermod` | Modifies an existing user account |
| `-a` | **A**ppends the user to a group without removing existing groups |
| `-G` | Specifies the supplementary **G**roup |
| `docker` | The group that can access the Docker socket |
| `ubuntu` | The username of the EC2 instance |

> **Important:** Always use `-a` together with `-G`. Without `-a`, the user is removed from all other groups.

**Expected behavior:** The command prints nothing when it succeeds.

### Step 10.2 — Activate the new group membership

**Aim:** Make the new group membership active without logging out.

```bash
newgrp docker
```

| Part | Meaning |
|---|---|
| `newgrp docker` | Starts a new shell that uses the `docker` group |

> **Note:** This only affects the current terminal. In a new session you may need to log out and log in again for the change to apply everywhere.

### Step 10.3 — Verify Docker access

**Aim:** Check that Docker commands now work without `sudo`.

```bash
docker ps
```

| Part | Meaning |
|---|---|
| `docker ps` | Lists the containers that are currently running |

**Expected output** (no containers are running yet, so only the header appears):

If this works without `sudo` and without a permission error, the configuration is correct.

> **Security warning:** Membership in the `docker` group gives highly privileged access to the host system. Only trusted users should be added to it.

<img width="1122" height="222" alt="image" src="https://github.com/user-attachments/assets/3a129f37-ce19-489a-9280-5b705b97d497" />


**Result:** Docker commands can now be run without `sudo`.

---

## 11. Working with Docker images

A **Docker image** is a read-only template used to create containers. It contains the application code, runtime, libraries and dependencies required to run an application.

### Step 11.1 — List Docker images

**Aim:** See which images are stored on this machine.

```bash
docker images
```

Alternatively:

```bash
docker image ls
```

| Part | Meaning |
|---|---|
| `docker images` | Lists the images available locally |
| `docker image ls` | The newer form of the same command; gives the same result |

**Expected output** (after running Hello World):

```text
REPOSITORY    TAG       IMAGE ID       CREATED        SIZE
hello-world   latest    d2c94e258dcb   18 months ago  13.3kB
```

### Understanding the output columns

| Field | Description |
|---|---|
| `REPOSITORY` | Name of the image |
| `TAG` | Version or label of the image (for example `latest` or `v1`) |
| `IMAGE ID` | Unique identifier of the image |
| `CREATED` | Time when the image was created |
| `SIZE` | Storage size of the image |

<img width="1095" height="251" alt="image" src="https://github.com/user-attachments/assets/7d84f336-34e8-439c-aa56-eb12c3ec12c4" />
---

## 12. Building a Docker image

A Docker image was created for the Java workshop application. The `docker build` command builds an image using the instructions written in a **Dockerfile**.

> **Before you start:** Go to the folder that contains your `Dockerfile` and the application files. You can check with `ls`; the `Dockerfile` must be listed.

### Step 12.1 — Build the image

**Aim:** Create an image named `workshop-app` with the tag `v1`.

```bash
docker build -t workshop-app:v1 .
```

| Part | Meaning |
|---|---|
| `docker build` | Builds a Docker image |
| `-t` | **T**ags the image: gives it a name and a version |
| `workshop-app` | Name of the image |
| `v1` | Version tag of the image |
| `.` | The **build context**: the current directory, which holds the `Dockerfile` and the files needed for the build |

> **Do not forget the dot (`.`) at the end.** Without it, Docker reports an error because it does not know where the build context is.

**Expected behavior:** Docker runs each instruction of the Dockerfile in order. The output varies with the Docker version, but the build finishes with a message similar to one of these:

<img width="1361" height="556" alt="image" src="https://github.com/user-attachments/assets/b63d960d-c939-457c-82ab-b1224637e929" />

<img width="1426" height="740" alt="image" src="https://github.com/user-attachments/assets/bf0313b0-a98c-45af-8c15-cacddebf637b" />

### Step 12.2 — Verify the created image

**Aim:** Confirm the new image exists.

```bash
docker images
```

**Expected output** (IDs and sizes will differ):


<img width="1531" height="410" alt="image" src="https://github.com/user-attachments/assets/f372ad61-9a04-489c-9dac-daf632b8f122" />


**Result:** The image `workshop-app:v1` was built.

---

## 13. Running a Docker container

After the image is created, a container is started from it using `docker run`.

### Step 13.1 — Run the image in the foreground

**Aim:** Start a container and watch its output directly.

```bash
docker run workshop-app:v1
```

| Part | Meaning |
|---|---|
| `docker run` | Creates and starts a container |
| `workshop-app:v1` | The image (name and tag) used to create the container |

By default, the container runs in the **foreground**. The terminal shows the container's output and stays occupied until the container stops.

> **To stop a foreground container:** Press **Ctrl + C** in that terminal. If it does not stop, open a second terminal and use `docker ps` and `docker stop <container_id>` (see Section 14).

### Step 13.2 — Run in detached mode with port mapping

**Aim:** Run the container in the background and make the application reachable from outside.

```bash
docker run -d -p 8081:8081 workshop-app:v1
```

| Part | Meaning |
|---|---|
| `docker run` | Creates and starts a container |
| `-d` | **D**etached mode: the container runs in the background and the terminal is free |
| `-p` | **P**ublishes a port: maps a host port to a container port |
| `8081:8081` | Format is `host_port:container_port`. Host port 8081 is mapped to container port 8081 |
| `workshop-app:v1` | The image used to create the container |

<img width="1417" height="108" alt="image" src="https://github.com/user-attachments/assets/41deca7b-e049-4162-94f8-3a2384348cf9" />


### Understanding port mapping

A container has its own private network. Port mapping connects a port on the host (the EC2 instance) to a port inside the container.

```text
 Browser  --->  EC2 Public IP : 8081  --->  Container : 8081  --->  Java application
                 (host port)               (container port)
```

You can then open the application in a browser:

```text
http://<EC2-Public-IP>:8081
```

This works only if:

- The application inside the container listens on port `8081`.
- The EC2 **security group** has an inbound rule that allows TCP port `8081`.

> **Tip:** The host port and container port do not have to be the same. For example, `-p 9090:8081` would make the application available on host port `9090`.

<img width="1887" height="985" alt="image" src="https://github.com/user-attachments/assets/98afd77d-5c66-416e-a26f-30b405642d33" />

**Result:** The workshop application runs in a container and is published on port `8081`.

---

## 14. Managing Docker containers

### Step 14.1 — View running containers

**Aim:** List the containers that are currently running.

```bash
docker ps
```

### Step 14.2 — View all containers

**Aim:** List every container, including stopped and exited ones.

```bash
docker ps -a
```

| Command | Meaning |
|---|---|
| `docker ps` | Shows only **running** containers |
| `docker ps -a` | Shows **all** containers (`-a` means all), including those that have exited |

**Expected output of `docker ps`** (IDs and names will differ):

<img width="1917" height="555" alt="image" src="https://github.com/user-attachments/assets/a2f1a6f5-3239-4a67-a138-b9fc44b18737" />


> **Container names:** If you do not choose a name, Docker gives the container a random name such as `happy_turing`. You can use either the name or the container ID in commands.

### Understanding the output columns

| Field | Description |
|---|---|
| `CONTAINER ID` | Unique identifier of the container |
| `IMAGE` | Image used to create the container |
| `COMMAND` | Command executed when the container starts |
| `CREATED` | Time when the container was created |
| `STATUS` | Current state of the container (for example `Up 19 seconds` or `Exited (0)`) |
| `PORTS` | Configured port mappings |
| `NAMES` | Name assigned to the container |

---

---


### View container logs

```bash
docker logs <container_id>
```
<img width="1581" height="592" alt="image" src="https://github.com/user-attachments/assets/8ad011a3-b52b-462e-9bc5-15f9fbede776" />

Displays the output produced by the container. This is very useful when troubleshooting application problems.

### Stop a container

```bash
docker stop <container_id>
```

Gracefully stops a running container.

### Start a stopped container

```bash
docker start <container_id>
```

Starts an existing container that was stopped.

### Remove a container and an image (cleanup)

```bash
docker rm <container_id>
docker rmi <image_id>
```

> **Warning:** A container must be **stopped** before `docker rm` can remove it, and an image can be removed with `docker rmi` only when no container is using it. Removal cannot be undone.

---

## 17. Important concepts to remember

| Concept | Key point |
|---|---|
| Docker | Platform to build, ship and run applications in containers |
| Image | Read-only template used to create containers |
| Container | Running instance of an image |
| Dockerfile | Text file with instructions to build an image |
| Docker Hub | Public registry where images are stored |
| Docker daemon | Background service that manages images and containers |
| `docker run` | Creates **and** starts a container |
| `-d` | Run in the background (detached) |
| `-p host:container` | Map a host port to a container port |
| `-t name:tag` | Name and version an image during `docker build` |
| `docker ps` / `docker ps -a` | Running containers / all containers |



## 18. Result

Docker was installed and configured on the Ubuntu EC2 instance, and the Hello World container was executed to verify the installation. A Docker image for the workshop application was built, and a container was created and run using port mapping. Basic Docker commands were practised to inspect images, monitor containers and access a running container.

---
