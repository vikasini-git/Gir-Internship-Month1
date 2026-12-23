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

<img width="1910" height="752" alt="image" src="https://github.com/user-attachments/assets/5af73fe7-e4db-4ebb-89df-97fe82c92063" />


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

<img width="1917" height="510" alt="image" src="https://github.com/user-attachments/assets/eaa7000e-268a-4c5e-acb2-988623f716b2" />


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

<img width="1912" height="752" alt="image" src="https://github.com/user-attachments/assets/1dda9825-f51d-43cc-9537-b4536f54d1fd" />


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

<img width="1170" height="416" alt="image" src="https://github.com/user-attachments/assets/3bb52ad5-e8d2-4456-8a5a-b42ce48ebd8c" />


# 9. Checking Available Images

``` bash
docker images
```

This lists the local images again, so that we can pick the exact name of the image to upload. Note the **REPOSITORY**, **TAG** and **IMAGE ID**.

<img width="1342" height="283" alt="image" src="https://github.com/user-attachments/assets/2a3a5ddf-d535-421c-ab0d-6bce4553544c" />


# 10. Tagging an Image for Docker Hub

Before an image can be pushed, it must be **tagged** with a name in the format Docker Hub expects.

``` bash
docker tag <image_name> <username>/<repository_name>:<tag>
```

<img width="1270" height="280" alt="image" src="https://github.com/user-attachments/assets/b9e6f1d1-3440-47fc-9f61-139b1ea053ac" />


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

<img width="1270" height="280" alt="image" src="https://github.com/user-attachments/assets/7864e5b2-5b7b-47e2-95da-073f7dcac4f2" />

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

<img width="1530" height="433" alt="image" src="https://github.com/user-attachments/assets/ef27eb7e-8b61-4724-932c-e759e7701d02" />


# 12. Verifying the Image on Docker Hub

To confirm that the image reached Docker Hub:

1.  Open <https://hub.docker.com> and sign in.
2.  Go to **Repositories**
3.  You should see the repository **`vikasini19/workshop-app:v1  `** in the list.
4.  Click it and open the **Tags** section.
5.  Check that the tag **`latest`** is listed, with a recent *pushed* time and the image size.

Now the image is stored online and can be downloaded from any machine with Docker.

<img width="1890" height="812" alt="image" src="https://github.com/user-attachments/assets/388bcfce-3923-4d40-80a2-99d011bbda9f" />

<img width="1897" height="862" alt="image" src="https://github.com/user-attachments/assets/2df95d66-c173-45d3-a09c-d5fb25b3cd1c" />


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

<img width="1161" height="61" alt="image" src="https://github.com/user-attachments/assets/4f7a7562-3b8f-40c1-96c6-36af207a6468" />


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


# 14. Checking Containers and Images

``` bash
docker images
docker ps -a
```

-   `docker images`: The removed image should **no longer be listed**.
-   `docker ps -a`: Shows any containers that still exist. Removing an image does not automatically delete containers.

<img width="1286" height="171" alt="image" src="https://github.com/user-attachments/assets/697739a1-3f42-4f83-8028-ac65311eb618" />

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

<img width="1092" height="155" alt="image" src="https://github.com/user-attachments/assets/a8f083ee-0c08-4463-b7a9-8dfe6b6b7edf" />

<img width="1308" height="255" alt="image" src="https://github.com/user-attachments/assets/e3df7155-223e-4034-9b40-8ef25bd625ca" />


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
