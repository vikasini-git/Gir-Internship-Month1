# Day 12 — Docker Hub

------------------------------------------------------------------------

# 1. Introduction

On Day 11 we built a Docker image on the EC2 instance. That image exists only on that one machine. If the instance is deleted, or if a teammate wants to run the same application, the image is not available anywhere else.

**Docker Hub** solves this problem. It is a public online **registry**, a place where Docker images are stored and shared. We can **push** (upload) an image from the EC2 instance to Docker Hub, and later **pull** (download) the same image onto any machine that has Docker.

| Term | Meaning |
|---|---|
| Docker Hub | Online registry used to store and share Docker images |
| Repository | A collection of versions of one image on Docker Hub (for example `username/workshopappv2`) |
| Tag | The version label of an image (for example `latest` or `v1`) |
| Push | Upload an image from your machine to Docker Hub |
| Pull | Download an image from Docker Hub to your machine |
| Personal Access Token (PAT) | A secure replacement for your password when logging in from the command line |

> **Important:** All terminal commands in this report are executed **inside the Ubuntu EC2 instance**.


# 3. Prerequisites

| Requirement | Details |
|---|---|
| Ubuntu EC2 instance | Running, and you can connect to it with SSH |
| Docker installed | Completed on Day 10 |
| A local image | An image built on the instance, for example the one from Day 11 (`workshop-app:v1`) or `workshopappv2` |
| Docker Hub account | A free account created at <https://hub.docker.com> |
| Internet access | Needed to reach Docker Hub |

> **Security reminder:** Never type or show your Docker Hub **password or token** in screenshots, notes or GitHub files. Hide it before taking any screenshot.

# 4. Connecting to the EC2 Instance

Connect to the Ubuntu EC2 instance using SSH from your computer.


# 5. Identifying the Docker Hub Username

The Docker Hub **username** is part of every image name we push, so we need to know it exactly.

1.  Open <https://hub.docker.com> in your browser and sign in.
2.  Click your **profile picture (avatar)** in the top-right corner.
3.  Your username is shown in the dropdown menu. You can also see it in the page address of your profile, for example `hub.docker.com/u/<username>`.

> **Username, not email:** Use the username (for example `vikasini123`), not your email address, in the Docker commands.

In this report, `username` is used as a placeholder. Replace it with your real Docker Hub username in every command.

**Screenshot 2: Docker Hub dashboard showing the username**

![Screenshot 2: Docker Hub dashboard showing the username](images/day-12-screenshot-02.png)

<!-- Add screenshot here -->

# 6. Checking the Current Directory and Docker Resources

Back in the EC2 terminal, check where you are and which Docker resources already exist.

``` bash
ls
docker images
docker ps -a
```

| Command | What it does |
|---|---|
| `ls` | Lists the files and folders in the current directory |
| `docker images` | Lists the images stored on this instance |
| `docker ps -a` | Lists **all** containers, both running and stopped |

**Expected output** (yours will differ):

``` text
REPOSITORY     TAG      IMAGE ID       CREATED         SIZE
workshopappv2  latest   3b7c1e9a4d52   2 hours ago     520MB

CONTAINER ID   IMAGE           COMMAND                 CREATED       STATUS         PORTS                    NAMES
a3f9c2d17b8e   workshopappv2   "java -jar workshop…"   2 hours ago   Up 2 hours     0.0.0.0:8081->8081/tcp   happy_turing
```

Note the exact **image name and tag** that you want to upload. This is the image used in the next steps.

**Screenshot 3: Output of ls, docker images and docker ps -a**

![Screenshot 3: Output of ls, docker images and docker ps -a](images/day-12-screenshot-03.png)

<!-- Add screenshot here -->

# 7. Creating a Personal Access Token

When you log in from the terminal, Docker Hub lets you use a **Personal Access Token (PAT)** instead of your account password. A PAT is safer because:

-   Your real password is never typed on the server.
-   You can limit what the token is allowed to do.
-   You can delete a token at any time without changing your password.
-   It is required when two-factor authentication (2FA) is enabled on your account.

### How to create a PAT

1.  Sign in to Docker Hub in your browser.
2.  Click your **avatar** in the top-right corner and select **Account settings**.
3.  Select **Personal access tokens**.
4.  Click **Generate new token**.
5.  Fill in the details:
    -   **Description:** a name that explains the purpose, for example `ec2-workshop`.
    -   **Expiration date:** choose a suitable date.
    -   **Access permissions:** choose **Read & Write** (or *Read, Write, Delete* if needed). Read and Write are enough for pushing and pulling.
6.  Click **Generate**.
7.  **Copy the token immediately** and store it safely. Docker Hub shows it **only once**. If you lose it, you must create a new one.

> **Warning:** Treat the token like a password. Do not paste it into screenshots, GitHub, chats or source code. If a token is exposed, delete it from the same Personal access tokens page and create a new one.
>
> The menu names can change slightly when Docker updates the website, but the path is always under **Account settings**.

**Screenshot 4: Personal access tokens page (do not show the token value)**

![Screenshot 4: Personal access tokens page](images/day-12-screenshot-04.png)

<!-- Add screenshot here. Capture the settings page only. Hide or crop the token value. -->

# 8. Logging in to Docker Hub from the Terminal

``` bash
docker login -u <username>
```

-   `docker login`: Logs in to a registry. Docker Hub is the default registry.
-   `-u <username>`: Your Docker Hub username (short form of `--username`).

Docker then asks for the password:

``` text
Password:
```

**Paste your Personal Access Token here** and press `Enter`.

> **Notes:**
>
> -   While you paste or type the password, nothing appears on the screen. This is normal. Linux hides it for security.
> -   Do not put the token directly in the command (for example with `-p`), because it would be saved in the shell history and visible on screen.

**Expected output:**

``` text
WARNING! Your credentials are stored unencrypted in '/home/ubuntu/.docker/config.json'.
Configure a credential helper to remove this warning. See
https://docs.docker.com/go/credential-store/

Login Succeeded
```

`Login Succeeded` confirms that the login worked. The warning only tells you that Docker saves the login in a file on this instance. For this reason, run `docker logout` when you finish working on a shared or temporary machine.

**Screenshot 5: Successful Docker Hub login (no token visible)**

![Screenshot 5: Successful Docker Hub login](images/day-12-screenshot-05.png)

<!-- Add screenshot here -->

# 9. Checking Available Images

``` bash
docker images
```

This lists the local images again, so that we can pick the exact name of the image to upload. Note the **REPOSITORY**, **TAG** and **IMAGE ID**.

**Screenshot 6: Local images before tagging**

![Screenshot 6: Local images before tagging](images/day-12-screenshot-06.png)

<!-- Add screenshot here -->

# 10. Tagging an Image for Docker Hub

Before an image can be pushed, it must be **tagged** with a name in the format Docker Hub expects.

``` bash
docker tag <image_name> <username>/<repository_name>:<tag>
```

The example used in this practical:

``` bash
docker tag workshopappv2 username/workshopappv2:latest
```

-   `docker tag`: Gives an existing image an additional name.
-   `workshopappv2`: The **source** image, the local image that already exists.
-   `username/workshopappv2:latest`: The **target** name: your Docker Hub username, the repository name and the tag.

> **Use your own names.** Replace `username` with your Docker Hub username. Replace `workshopappv2` with the image name shown in your `docker images` output. For example, if you are using the image from Day 11, the source is `workshop-app:v1`:
>
> `docker tag workshop-app:v1 username/workshopappv2:latest`
>
> Repository names must be in **lowercase**.

### Why does Docker Hub need the username/repository format?

Docker uses the image name to decide **where** an image is stored.

-   `username/workshopappv2` tells Docker that the image belongs to the **account** `username` on Docker Hub, in a repository called `workshopappv2`.
-   If you push an image with only a simple name such as `workshopappv2`, Docker assumes it belongs to Docker's official image area. You do not have permission to write there, so the push is rejected with `requested access to the resource is denied`.
-   The username is also what keeps your images separate from the images of millions of other users.

| Part | Example | Meaning |
|---|---|---|
| Username (namespace) | `username` | Your Docker Hub account |
| Repository | `workshopappv2` | The image name on Docker Hub |
| Tag | `latest` | The version label |

> **About `latest`:** `latest` is just a tag name. It is the default tag when you do not write one. It does not automatically mean "newest", so it is a good habit to use clear version tags such as `v1` and `v2` as well.

### Verify the tag

``` bash
docker images
```

**Expected output:**

``` text
REPOSITORY                TAG      IMAGE ID       CREATED       SIZE
workshopappv2             latest   3b7c1e9a4d52   2 hours ago   520MB
username/workshopappv2    latest   3b7c1e9a4d52   2 hours ago   520MB
```

Notice that both rows have the **same IMAGE ID**. Tagging does not make a copy of the image. It only adds a second name that points to the same image, so it uses no extra disk space.

**Screenshot 7: Tagging the image with docker tag**

![Screenshot 7: Tagging the image with docker tag](images/day-12-screenshot-07.png)

<!-- Add screenshot here -->

**Screenshot 8: docker images showing both names with the same IMAGE ID**

![Screenshot 8: docker images showing both names](images/day-12-screenshot-08.png)

<!-- Add screenshot here -->

# 11. Pushing the Image to Docker Hub

``` bash
docker push username/workshopappv2:latest
```

-   `docker push`: Uploads an image to a registry.
-   `username/workshopappv2:latest`: The image (name and tag) to upload. It must exactly match the tagged name from Section 10.

Docker uploads the image **layer by layer**. Layers that already exist on Docker Hub are skipped.

**Expected output** (shortened; the layer IDs will differ):

``` text
The push refers to repository [docker.io/username/workshopappv2]
5f70bf18a086: Pushed
a1b2c3d4e5f6: Pushed
...
latest: digest: sha256:9a0b1c2d3e4f... size: 1789
```

The last line, which shows the **digest**, confirms that the upload was completed.

> **If the repository does not exist yet:** Docker Hub creates it automatically on your first push. Check its visibility (public or private) on the website afterward. A public repository can be pulled by anyone.

**Screenshot 9: Pushing the image to Docker Hub**

![Screenshot 9: Pushing the image to Docker Hub](images/day-12-screenshot-09.png)

<!-- Add screenshot here -->

# 12. Verifying the Image on Docker Hub

To confirm that the image reached Docker Hub:

1.  Open <https://hub.docker.com> and sign in.
2.  Go to **Repositories** (or open `https://hub.docker.com/r/<username>/workshopappv2`).
3.  You should see the repository **`username/workshopappv2`** in the list.
4.  Click it and open the **Tags** section.
5.  Check that the tag **`latest`** is listed, with a recent *pushed* time and the image size.

Now the image is stored online and can be downloaded from any machine with Docker.

**Screenshot 10: Repository and tag visible on Docker Hub**

![Screenshot 10: Repository and tag visible on Docker Hub](images/day-12-screenshot-10.png)

<!-- Add screenshot here -->

# 13. Removing a Local Image

To prove that we can download the image again from Docker Hub, we first remove it from the EC2 instance.

``` bash
docker rmi <image_name>
```

-   `docker rmi`: **R**e**m**ove **i**mage. It deletes an image from the **local** machine.
-   `<image_name>`: The name (with tag) or ID of the image to remove.

Our image currently has **two names** (the original name and the Docker Hub name). To remove the image completely from the instance, remove both names:

``` bash
docker rmi username/workshopappv2:latest
docker rmi workshopappv2
```

**Expected output:**

``` text
Untagged: username/workshopappv2:latest
Untagged: username/workshopappv2@sha256:9a0b1c2d3e4f...
```

and for the last remaining name:

``` text
Untagged: workshopappv2:latest
Deleted: sha256:3b7c1e9a4d52...
```

-   **Untagged** means that one name was removed from the image.
-   **Deleted** means that the image itself was removed from the disk. This happens only after the **last** name is removed.

> **If you get a conflict error:** A message such as `conflict: unable to delete ... image is being used by running container` (or *stopped container*) means a container was created from this image, and Docker will not remove an image that a container still uses. First find the container with `docker ps -a`, then stop it with `docker stop <container_id>` and remove it with `docker rm <container_id>`. Then run `docker rmi` again. Remove only the containers you are sure you no longer need.

### Local removal vs deleting from Docker Hub

| | `docker rmi` (local removal) | Deleting from Docker Hub |
|---|---|---|
| Where it acts | Only on the **EC2 instance** (your machine) | On the **Docker Hub website** |
| Effect on Docker Hub | **None**. The uploaded copy stays safe | The image or repository is removed from Docker Hub |
| How it is done | `docker rmi <image>` in the terminal | In the browser: open the repository, then delete the tag or the repository (under **Settings**) |
| Can be recovered? | Yes, by pulling from Docker Hub again | No, unless you still have a local copy to push again |

Removing an image from the EC2 instance does **not** remove it from Docker Hub.

**Screenshot 11: Removing the local image with docker rmi**

![Screenshot 11: Removing the local image with docker rmi](images/day-12-screenshot-11.png)

<!-- Add screenshot here -->

# 14. Checking Containers and Images

``` bash
docker images
docker ps -a
```

-   `docker images`: The removed image should **no longer be listed**.
-   `docker ps -a`: Shows any containers that still exist. Removing an image does not automatically delete containers.

**Expected output** (if no other images exist):

``` text
REPOSITORY   TAG   IMAGE ID   CREATED   SIZE
```

Only the header line appears, which means that there are no local images left.

**Screenshot 12: Images and containers after the removal**

![Screenshot 12: Images and containers after the removal](images/day-12-screenshot-12.png)

<!-- Add screenshot here -->

# 15. Pulling an Image from Docker Hub

Now we download the image again from Docker Hub.

``` bash
docker pull username/workshopappv2:latest
docker images
```

-   `docker pull`: Downloads an image from a registry to the local machine.
-   `username/workshopappv2:latest`: The Docker Hub repository and tag to download.
-   `docker images`: Confirms that the image is now on the instance.

**Expected output** (shortened):

``` text
latest: Pulling from username/workshopappv2
5f70bf18a086: Pull complete
a1b2c3d4e5f6: Pull complete
...
Digest: sha256:9a0b1c2d3e4f...
Status: Downloaded newer image for username/workshopappv2:latest
docker.io/username/workshopappv2:latest

REPOSITORY               TAG      IMAGE ID       CREATED       SIZE
username/workshopappv2   latest   3b7c1e9a4d52   2 hours ago   520MB
```

### What happens when you pull?

1.  The Docker client asks the Docker daemon on the EC2 instance to pull the image.
2.  The daemon contacts Docker Hub and asks for the image `username/workshopappv2:latest`.
3.  Docker Hub sends the image **layer by layer** over the internet. Each `Pull complete` line is one downloaded layer.
4.  The layers are stored on the EC2 instance's disk, and the image appears in `docker images`.

The image is now **downloaded to the local EC2 instance** and ready to run. Notice that the IMAGE ID is the same as before the removal, because it is the same image.

> **Good to know:**
>
> -   Pulling a **public** repository does not require a login. A **private** repository requires `docker login` first.
> -   If you pull while the image is still on the instance, Docker shows `Image is up to date` and downloads nothing. This is why we removed both local names in Section 13.
> -   To test the pulled image, you can run it with: `docker run -d -p 8081:8081 username/workshopappv2:latest`.

**Screenshot 13: Pulling the image from Docker Hub**

![Screenshot 13: Pulling the image from Docker Hub](images/day-12-screenshot-13.png)

<!-- Add screenshot here -->

**Screenshot 14: Local images after the pull**

![Screenshot 14: Local images after the pull](images/day-12-screenshot-14.png)

<!-- Add screenshot here -->

### Logging out when finished

When you finish working, you can remove the saved login from the instance:

``` bash
docker logout
```

This is a good security habit, especially on shared machines.

# 16. Cleaning Up All Local Images

The following command is used to clean up **all** local images at once.

``` bash
docker rmi $(docker images -q)
```

> **Warning — Read before using:** This is a **destructive** command. Do not run it unless you are sure you want to remove local images. It is explained here for understanding. It is **not** required to complete this practical, and it should never be run automatically or copied blindly.

### How the command works

| Part | Meaning |
|---|---|
| `docker images -q` | Lists only the image **IDs** (`-q` means *quiet*), one per line, without the table headings |
| `$( ... )` | **Command substitution**: Linux runs the command inside the brackets first and places its output into the outer command |
| `docker rmi <list of IDs>` | Tries to remove every image whose ID was in that list |

So the command means: *"Get the IDs of all local images and try to remove each one."*

### What to expect

-   It **attempts** to remove all local images. It does not guarantee that all are removed.
-   It **fails for images that are being used by existing containers** (running or stopped). Docker prints an error such as `conflict: unable to delete <id> (cannot be forced) - image is being used by running container`.
-   It can also fail for an image that has **more than one name** (tag), with an error such as `image is referenced in multiple repositories`. In that case, remove the images by name, as in Section 13.
-   If the list of IDs is empty (no images), `docker rmi` shows an error because it received no arguments.

### Risks

-   **Permanent local loss:** If an image was never pushed to Docker Hub, it is gone for good. You would have to rebuild it from the Dockerfile.
-   **Re-downloading:** Base images such as `maven` have to be downloaded again, which costs time and internet bandwidth.
-   **Surprise removals:** The command does not ask for confirmation, so you may delete images you still need.
-   **Containers keep depending on images:** Trying to remove images in use leads to errors that can be confusing.

### A safer cleanup approach

1.  **Look first.** See what exists:

    ``` bash
    docker ps -a
    docker images
    ```

2.  **Decide what you no longer need.** Make sure that anything important has been pushed to Docker Hub.

3.  **Stop and remove only specific containers that you do not need:**

    ``` bash
    docker stop <container_id>
    docker rm <container_id>
    ```

4.  **Remove only specific images by name and tag:**

    ``` bash
    docker rmi <image_name>:<tag>
    ```

5.  **Optionally remove unused "dangling" images** (untagged leftovers from builds). Docker shows what it will do and asks for confirmation before deleting:

    ``` bash
    docker image prune
    ```

    Answer `y` only after reading the prompt.

> **Never add `-f` (force) automatically.** Forcing removal can delete images that other containers still need.

**Screenshot 15 (optional): Reviewing containers and images before any cleanup**

![Screenshot 15: Reviewing containers and images before cleanup](images/day-12-screenshot-15.png)

<!-- Add screenshot here (optional) -->

# 17. Command Summary

| Command | Purpose |
|---|---|
| `ls` | Lists files in the current directory |
| `docker images` | Lists local images |
| `docker ps -a` | Lists all containers |
| `docker login -u <username>` | Logs in to Docker Hub (use a PAT as the password) |
| `docker tag <image_name> <username>/<repository_name>:<tag>` | Gives an image a Docker Hub name |
| `docker push <username>/<repository_name>:<tag>` | Uploads an image to Docker Hub |
| `docker rmi <image_name>` | Removes an image from the local machine |
| `docker pull <username>/<repository_name>:<tag>` | Downloads an image from Docker Hub |
| `docker rmi $(docker images -q)` | Attempts to remove **all** local images (use with great care) |
| `docker image prune` | Removes unused dangling images (asks for confirmation) |
| `docker logout` | Removes the saved Docker Hub login from the instance |

### Image workflow

``` text
 Build/Tag on EC2  --->  docker push  --->  Docker Hub  --->  docker pull  --->  Any machine with Docker
 (workshopappv2)         (upload)           (registry)        (download)         (EC2, laptop, server)
```


# 19. Result

Docker Hub was used to store and share a Docker image. The Docker Hub username was identified, a Personal Access Token was created, and the EC2 instance was logged in to Docker Hub with `docker login`. The local image was tagged in the `username/repository:tag` format using `docker tag`, pushed with `docker push`, and verified in the Docker Hub repository. The local image was then removed with `docker rmi` and downloaded again with `docker pull`, which confirmed that the image can be restored from Docker Hub at any time. The cleanup command `docker rmi $(docker images -q)` was studied together with its risks, and a safer cleanup approach was described.
