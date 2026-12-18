# Day 11 — Dockerfile and Containerization

#  Introduction

On Day 10 we installed Docker, ran a container and learned the basic Docker commands. In this practical we go one step further and **containerize** the Java workshop application. Containerizing means packaging an application, along with everything it needs to run, into a Docker image so that it can run the same way on any machine that has Docker.

To create a Docker image, we write a text file called a **Dockerfile**. A Dockerfile is a set of instructions that tells Docker, step by step, how to build the image: which base image to start from, which files to copy, which commands to run and how to start the application.

# 1. Prerequisites

| Requirement | Details |
|---|---|
| Ubuntu EC2 instance | Running, and you can connect to it with SSH |
| Docker installed | Completed on Day 10 (`docker -v` works) |
| Docker permissions | `docker ps` works without `sudo` (Day 10, Section 7). If not, add `sudo` before `docker` commands |
| Project folder | A folder named `workshop-app` on the EC2 instance. It contains the Java source code, the `pom.xml` file and the existing `Dockerfile` |
| Security group rule | An inbound rule allowing **TCP port 8081**, so the application can be opened in a browser |
| Internet access | Needed to download the Maven base image and project dependencies |

# 2. Connecting to the EC2 Instance

All the commands in this practical run inside the Ubuntu EC2 instance. First, connect to it using SSH from your computer.

``` bash
ssh -i "<your-key-file>.pem" ubuntu@<EC2-Public-IP>
```

-   `ssh`: Opens a secure remote connection to another computer.
-   `-i "<your-key-file>.pem"`: The private key file that was downloaded when the instance was created.
-   `ubuntu`: The default username on an Ubuntu EC2 instance.
-   `<EC2-Public-IP>`: The public IP address of the instance, shown in the AWS EC2 console.

You can also connect using **EC2 Instance Connect** from the AWS console (select the instance and click **Connect**). Once connected, the terminal prompt looks like this:

<img width="823" height="267" alt="image" src="https://github.com/user-attachments/assets/2a343de5-a135-4975-9dad-ef99af915e62" />


# 5. Navigating to the Project Directory

Move into the project folder that contains the application.

``` bash
cd workshop_app
ls
```

-   `cd workshop-app`: **C**hanges the **d**irectory to `workshop-app`.
-   `ls`: **L**i**s**ts the files and folders in the current directory.

**Expected output**

<img width="1006" height="171" alt="image" src="https://github.com/user-attachments/assets/6ba32ec0-61c1-4636-af51-22b393921793" />


# 6. Renaming the Existing Dockerfile

Before writing a new Dockerfile, we keep the old one as a backup by renaming it.

``` bash
mv Dockerfile Dockerfile-org
ls
```

-   `mv`: **M**o**v**es or renames a file.
-   `Dockerfile`: The current file name (source).
-   `Dockerfile-org`: The new file name (`org` means original).
-   `ls`: Lists the files again to confirm the rename.

**Expected output:**

The file named `Dockerfile` is now gone, and `Dockerfile-org` holds the original content. Docker looks for a file named exactly `Dockerfile` by default, so we are free to create a new one.

<img width="910" height="151" alt="image" src="https://github.com/user-attachments/assets/c40126a8-0bc0-44f2-9e2b-b6ddc6d6362f" />


# 7. Creating a New Dockerfile

``` bash
nano Dockerfile
```

-   `nano`: A simple text editor that runs inside the terminal.
-   `Dockerfile`: The name of the file to create. Because it does not exist yet, nano opens an empty file.

Type (or paste) the following content into the editor:

``` dockerfile
FROM maven:3.9-eclipse-temurin-17
LABEL maintainer="Your Name"
WORKDIR /app
COPY . .
RUN mvn clean package
RUN cp target/workshop-app.jar /app
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "workshop-app.jar"]
```

Replace `Your Name` with your own name.

### Saving and exiting nano

| Keys | Action |
|---|---|
| `Ctrl + O` then `Enter` | **O**utput (save) the file, keeping the same file name |
| `Ctrl + X` | E**x**it nano and return to the terminal |

> **Notes before you save:**
>
> -   The file name must be exactly `Dockerfile` (capital **D**, no extension).
> -   Use straight double quotes (`"`) and not curly quotes.
> -   The Maven image must use the same Java version as your project. If your `pom.xml` uses Java 11 or 21, change `17` in the image tag accordingly.
> -   The jar file name (`workshop-app.jar`) must match the jar that Maven creates in the `target` folder. This is explained in Section 8.

<img width="1917" height="445" alt="image" src="https://github.com/user-attachments/assets/b0f12cc4-fa1c-41e1-8c4e-1d0b26169861" />


# 8. Understanding the Dockerfile Instructions

Each line in a Dockerfile starts with an **instruction** (written in capital letters) followed by its arguments. Here is what every instruction in our Dockerfile does.

## 8.1 FROM — The base image

```dockerfile
FROM maven:3.9-eclipse-temurin-25
```

`FROM` tells Docker which image to **start from**. Every Dockerfile must begin with a `FROM` instruction.

Before selecting the Maven image, check the Java version installed on your EC2 instance using:

```bash
java -version
```

In our case, the installed version is **OpenJDK 25**. Therefore, we choose a Maven image that includes Java 25.

We use the official **Maven** image from Docker Hub: https://hub.docker.com/_/maven

The image name has two parts: the name `maven` and the **tag** `3.9-eclipse-temurin-25`.

| Part of the tag | Meaning |
|---|---|
| `maven` | Image name: contains Apache Maven, the tool used to build Java projects |
| `3.9` | Maven version 3.9 |
| `eclipse-temurin` | The Java distribution (JDK) included in the image |
| `25` | Java version 25 |

This image already contains both **Maven** (to build the project) and **Java 25** (to run it). Therefore, we do not need to install them separately inside the Docker image.

You can browse other tags on the Maven page on Docker Hub and select one that matches your project's Java version.

## 8.2 LABEL — Adding metadata

``` dockerfile
LABEL maintainer="Your Name"
```

`LABEL` adds **metadata** (extra information) to the image in the form of key-value pairs. Here, `maintainer` tells people who created and maintains the image. A label does not change how the application runs.

## 8.3 WORKDIR — The working directory

``` dockerfile
WORKDIR /app
```

`WORKDIR` sets the **working directory** inside the image. All the instructions that come after it (`COPY`, `RUN`, `ENTRYPOINT`) run from `/app`. If the folder does not exist, Docker creates it. When you later open a shell inside the container, you will start in `/app`.

## 8.4 COPY — Copying files into the image

``` dockerfile
COPY <source> <destination>
```

`COPY` copies files from your computer into the image.

-   **Source:** The file or folder on the EC2 instance. It is always relative to the **build context**, which is the folder you give to `docker build` (the `.` at the end of the build command).
-   **Destination:** The location **inside the image**. If it is a relative path, it is relative to `WORKDIR`.

Examples:

``` dockerfile
COPY pom.xml /app/      # copies only pom.xml to the /app folder in the image
COPY src ./src          # copies the src folder to /app/src (because WORKDIR is /app)
```

## 8.5 COPY . . — Copying everything

``` dockerfile
COPY . .
```

This is the form we use in our Dockerfile. It has two dots:

-   The **first** `.` (source) means "everything in the current directory of the build context", that is the `workshop-app` folder on the EC2 instance.
-   The **second** `.` (destination) means "the current directory inside the image", that is `/app` because of `WORKDIR /app`.

So the entire project (the `pom.xml` file, the `src` folder and the other files) is copied into `/app` in the image.

## 8.6 RUN mvn clean package — Building the project

``` dockerfile
RUN mvn clean package
```

`RUN` executes a command **while the image is being built**. The result of the command becomes part of the image.

-   `mvn`: The Maven command.
-   `clean`: Deletes the old `target` folder so that the build starts fresh.
-   `package`: Compiles the code, runs tests and packages the application into a `.jar` file inside the `target` folder.

This step downloads the project dependencies, so it takes the longest time during the build.

## 8.7 RUN cp target/workshop-app.jar /app — Copying the jar file

``` dockerfile
RUN cp target/workshop-app.jar /app
```

This is another `RUN` instruction. It uses the Linux `cp` (copy) command to copy the built jar file from the `target` folder into `/app`, so that it is easy to find and start.

-   Source: `target/workshop-app.jar` (created by Maven in the previous step).
-   Destination: `/app`.

> **Important:** The jar name must match the file that Maven really created. It depends on your `pom.xml` (the `finalName`, or the `artifactId` and `version`). If your build produces a name such as `workshop-app-0.0.1-SNAPSHOT.jar`, use that same name here **and** in the `ENTRYPOINT` line. If the names do not match, the build fails with `cp: cannot stat 'target/workshop-app.jar'`.

## 8.8 EXPOSE 8081 — Documenting the port

``` dockerfile
EXPOSE 8081
```

`EXPOSE` documents that the application inside the container listens on **port 8081**. It is like a note for people (and tools) reading the Dockerfile.

> **Note:** `EXPOSE` does **not** make the port reachable from outside. To do that, you must publish the port with `-p` when running the container (see Section 12).

## 8.9 ENTRYPOINT — Starting the application

``` dockerfile
ENTRYPOINT ["java", "-jar", "workshop-app.jar"]
```

`ENTRYPOINT` defines the command that runs **when the container starts**. It is written as a list in square brackets with double quotes:

| Item | Meaning |
|---|---|
| `"java"` | Runs the Java program |
| `"-jar"` | Tells Java to run a jar file |
| `"workshop-app.jar"` | The jar file to run. It is found in `/app` because of `WORKDIR` |

So when the container starts, it executes `java -jar workshop-app.jar`, which starts the application.

### Summary of the Dockerfile

| Instruction | Runs when | Purpose |
|---|---|---|
| `FROM` | Build | Choose the base image (Maven + Java 17) |
| `LABEL` | Build | Add maintainer information |
| `WORKDIR` | Build | Set `/app` as the working directory |
| `COPY . .` | Build | Copy the project files into `/app` |
| `RUN mvn clean package` | Build | Compile and package the project into a jar |
| `RUN cp ...` | Build | Place the jar in `/app` |
| `EXPOSE` | Build | Document port 8081 |
| `ENTRYPOINT` | Container start | Run `java -jar workshop-app.jar` |

# 9. How Docker Builds an Image from a Dockerfile

When you run `docker build`, Docker does the following:

1.  **Sends the build context.** Docker takes the files in the folder you specified (the `.`) and sends them to the Docker daemon.
2.  **Reads the Dockerfile from top to bottom.** It executes the instructions one by one.
3.  **Creates a layer for each step.** Each instruction produces a layer. The layers are stacked on top of each other to form the image. Docker can reuse unchanged layers (this is called caching), which makes later builds faster.
4.  **Tags the final image.** The finished image gets the name and tag you provide with `-t`.

``` text
 Dockerfile  --->  docker build  --->  Docker Image  --->  docker run  --->  Container
 (instructions)    (builds layers)     (workshop-app:v1)   (starts it)       (running app)
```

# 10. Verifying the Dockerfile

Before building, check that the file was saved correctly.

``` bash
cat Dockerfile
```

-   `cat`: Displays the contents of a file in the terminal.

**Expected output:**

<img width="942" height="320" alt="image" src="https://github.com/user-attachments/assets/dc2365b7-9c5a-4285-ae73-a1f8b8ce632e" />


# 11. Building the Docker Image

### Step 1 — Check existing images

``` bash
docker images
```
<img width="1416" height="292" alt="image" src="https://github.com/user-attachments/assets/fa89aa57-966b-4068-b396-7186344c32e9" />


### Step 2 — Build the image

``` bash
docker build -t workshop-app:v1 .
```

-   `docker build`: Builds an image from a Dockerfile.
-   `-t workshop-app:v1`: **T**ags the image with the name `workshop-app` and the version `v1`.
-   `.`: The build context, meaning the current directory, which contains the `Dockerfile` and the project files.

> **Do not forget the dot (`.`) at the end.** Without it, Docker shows an error because it does not know where the build context is. Run this command from inside the `workshop-app` folder.

The first build can take a few minutes because Docker downloads the Maven image and Maven downloads the project dependencies.

**Expected output** (shortened; the exact look depends on your Docker version):

``` text
Sending build context to Docker daemon  ...
Step 1/8 : FROM maven:3.9-eclipse-temurin-17
 ...
Step 5/8 : RUN mvn clean package
 ...
[INFO] BUILD SUCCESS
 ...
Step 8/8 : ENTRYPOINT ["java", "-jar", "workshop-app.jar"]
Successfully built 3b7c1e9a4d52
Successfully tagged workshop-app:v1
```

> If you see a message saying that the *legacy builder is deprecated*, it is only a warning. The build still works. A successful build ends with `BUILD SUCCESS` from Maven, followed by a message that the image was tagged.

<img width="1211" height="602" alt="image" src="https://github.com/user-attachments/assets/0ddbc68c-b039-4d9e-95d8-738d20a5ef1d" />
<img width="926" height="366" alt="image" src="https://github.com/user-attachments/assets/21fa45c6-91f0-47f3-908a-3c3407ad7ece" />
<img width="1225" height="580" alt="image" src="https://github.com/user-attachments/assets/1236a950-b6c9-46bf-be1d-acdcfc601a36" />




### Step 3 — Verify the new image

``` bash
docker images
```

**Expected output**

The new `workshop-app` image with the tag `v1` is listed. The `maven` base image is also listed because Docker had to download it for the `FROM` instruction.
<img width="1466" height="226" alt="image" src="https://github.com/user-attachments/assets/cb3019da-b63a-4761-a225-8779ee6a43b6" />


# 12. Running the Docker Container

### Step 1 — Run the container

``` bash
docker run -d -p 8081:8081 workshop-app:v1
```

-   `docker run`: Creates and starts a container from an image.
-   `-d`: **D**etached mode. The container runs in the background and the terminal is free to use.
-   `-p 8081:8081`: **P**ublishes (maps) a port. See the explanation below.
-   `workshop-app:v1`: The image (name and tag) used to create the container.

**Expected output:** Docker prints the long container ID and returns to the prompt:

<img width="1207" height="87" alt="image" src="https://github.com/user-attachments/assets/88160839-6d7a-422b-9e6d-d6325188f04d" />


### Step 2 — Understanding port mapping (8081:8081)

A container runs in its own private network. By default, nothing outside the container can reach the application inside it. **Port mapping** connects a port on the host (the EC2 instance) to a port inside the container.

The format is:

``` text
-p <host_port>:<container_port>
```

In `-p 8081:8081`:

-   The **left** `8081` is the port on the **EC2 instance** (host).
-   The **right** `8081` is the port inside the **container**, where the application listens (the same port we wrote in `EXPOSE 8081`).

``` text
 Browser  --->  EC2 Public IP : 8081  --->  Container : 8081  --->  Java application
                 (host port)               (container port)
```

So when someone opens `http://<EC2-Public-IP>:8081`, the request reaches the EC2 instance on port 8081, and Docker forwards it to port 8081 inside the container.

> The two numbers do not have to be the same. For example, `-p 9090:8081` would make the same application available on port `9090` of the EC2 instance.

# 13. Verifying the Running Container

### Step 1 — Check the running container

``` bash
docker ps
```

-   `docker ps`: Lists the containers that are currently **running**.

**Expected output** (IDs and names will differ):

<img width="1912" height="238" alt="image" src="https://github.com/user-attachments/assets/69dad6ce-1aa6-4f7d-9dcf-8d07a1f723e2" />


### Step 2 — Check the container logs

``` bash
docker logs <container_id>
```

-   `docker logs`: Shows the output that the application printed.
-   `<container_id>`: Replace this with the real container ID from `docker ps` (for example `a3f9c2d17b8e`).

For a Spring Boot style application, the log usually ends with a line saying that the application has started on port 8081. This confirms that the application started successfully inside the container.
<img width="1882" height="925" alt="image" src="https://github.com/user-attachments/assets/03f156b6-edff-42bc-9415-92f8897b7af0" />


### Step 3 — Test the application

From your browser:

``` text
http://<EC2-Public-IP>:8081
```

<img width="1906" height="1020" alt="image" src="https://github.com/user-attachments/assets/1ad560f4-0477-4e16-b9c9-4fd5c08d564b" />


# 14. Accessing the Container Using docker exec

### 14.1 What is docker exec?

`docker exec` **executes a command inside a container that is already running**. It is most commonly used to open a shell inside the container so that you can look at files, check the environment or troubleshoot problems, without stopping the container.

> **docker run vs docker exec:** `docker run` creates a **new** container from an image. `docker exec` works with a container that **already exists and is running**.

### 14.2 The incomplete command

The practical command was written as:

``` bash
docker exec -it <container_id>
```

This command is **incomplete**. Docker does not know *what to run* inside the container, so it shows an error like this:

The usage line shows the required format: `docker exec [OPTIONS] CONTAINER COMMAND`. We gave the `CONTAINER`, but the `COMMAND` is missing.

<img width="1100" height="226" alt="image" src="https://github.com/user-attachments/assets/2192d7c9-b785-4e5e-a507-762ebdc6ca7f" />


### 14.3 The corrected command

``` bash
docker exec -it <container_id> /bin/bash
```

-   `docker exec`: Runs a command in a running container.
-   `-i`: Keeps standard **i**nput open so that you can type commands.
-   `-t`: Allocates a **t**erminal (a text console).
-   `<container_id>`: The ID (or name) of the running container from `docker ps`. Do not type the angle brackets. Example: `docker exec -it a3f9c2d17b8e /bin/bash`.
-   `/bin/bash`: The command to run inside the container: the Bash shell.

**Expected behavior:** The prompt changes to show that you are now *inside* the container:

<img width="1170" height="164" alt="image" src="https://github.com/user-attachments/assets/40212b2b-87a6-4fb9-bcbd-b02fcb95623f" />

Now try a few commands inside the container:

``` bash
pwd
ls
whoami
```

-   `pwd`: Shows the current directory. It is `/app`, because of `WORKDIR /app`.
-   `ls`: Lists the files in `/app`. You should see the project files and `workshop-app.jar`.
-   `whoami`: Shows the user inside the container (normally `root`).

**Expected output:**

<img width="1256" height="235" alt="image" src="https://github.com/user-attachments/assets/16dbf2ff-ac6d-4016-a927-45fc4c0dcadd" />


(`Dockerfile-org` appears because `COPY . .` copied every file from the project folder into the image.)

To leave the container shell:

``` bash
exit
```
`exit` closes only your shell. The **container keeps running**. You can confirm this with `docker ps`.


### 14.4 Difference between the two commands

| | `docker exec -it <container_id>` | `docker exec -it <container_id> /bin/bash` |
|---|---|---|
| Command to run | **None given** | `/bin/bash` (a Bash shell) |
| Result | Error: requires at least 2 arguments | Opens an interactive shell inside the container |
| Usable? | No, it is incomplete | Yes, this is the correct form |
| Why | Docker has nothing to execute | Docker starts Bash, and `-it` lets you type into it |

In short, `-it` only sets *how* to run (interactive with a terminal). Docker still needs to be told *what* to run, and `/bin/bash` provides that.


# 15. Command Corrections Summary

| Original command | Problem | Corrected command |
|---|---|---|
| `docker run -d -p 8081:8081 workshop-app:v2` | The image was built as `v1`, so a `v2` image does not exist | `docker run -d -p 8081:8081 workshop-app:v1` |
| `docker exec -it <container_id>` | No command is given for Docker to run in the container | `docker exec -it <container_id> /bin/bash` |
| `<container_id>` | It is a placeholder and must be replaced with the real ID from `docker ps` | For example `a3f9c2d17b8e` |
| `LABEL maintainer="name"` | `name` is a placeholder | `LABEL maintainer="Your Name"` with your real name |

The intended practical was not changed. These are only corrections of the tag and syntax so that the commands work.

# 16. Troubleshooting

| Problem | Likely cause | Solution |
|---|---|---|
| `permission denied ... docker.sock` | The user is not in the `docker` group | Add `sudo` before the command, or complete Day 10 Section 7 |
| `cp: cannot stat 'target/workshop-app.jar'` during build | The jar built by Maven has a different name | Run `ls target` to see the jar name, then use it in `RUN cp` and in `ENTRYPOINT` |
| Maven or compiler error about Java version | The Java version in the image tag does not match `pom.xml` | Change `17` in the `FROM` tag to the correct version |
| `Unable to find image 'workshop-app:v2'` | Wrong tag used in `docker run` | Use the tag shown by `docker images` (`v1`) |
| `port is already allocated` | Another container already uses host port 8081 | Run `docker ps`, then `docker stop <container_id>` for the old container |
| Container is not in `docker ps` | The application crashed on start | Run `docker ps -a`, then `docker logs <container_id>` to read the error |
| Browser cannot open `http://<EC2-Public-IP>:8081` | Security group does not allow port 8081 | Add an inbound rule for TCP port 8081 in the EC2 security group |

# 17. Result

The existing Dockerfile of the Java workshop application was renamed to `Dockerfile-org`, and a new Dockerfile was created using the official Maven base image. The image `workshop-app:v1` was built with `docker build`, and a container was started from it in detached mode with the port mapping `8081:8081`. The running container was verified using `docker ps`, `docker logs` and a request to port 8081. Finally, `docker exec -it <container_id> /bin/bash` was used to open a shell inside the running container.



------------------------------------------------------------------------

