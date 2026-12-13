# Day 2 — AWS Spot Instance & Linux Fundamentals

| | |
|---|---|
| **Session** | Day 2 |
| **Where** | AWS Management Console → EC2 instance → SSH terminal |
| **Objective** | Launch an EC2 Spot Instance, connect to it using SSH, and practise the Linux commands used to work with files and directories. |
| **You will have** | A Spot Instance launched and verified, a successful SSH connection, and hands-on practice with basic Linux commands. |

---

## Before you start

| Requirement | Check |
|---|---|
| AWS account | You can sign in to the AWS Management Console. |
| SSH client | Git Bash or Windows PowerShell is available. |
| Key pair | You can download and safely store a `.pem` private key. |
| Basic preparation | Keep a note of the AWS Region and the public IPv4 address shown for your instance. |

> **A quick note:** EC2 is the AWS service used to create virtual servers in the cloud. We will use an Ubuntu machine so that we can practise Linux commands on a real remote server.

## Concepts — what are we creating?

| Term | Beginner-friendly meaning |
|---|---|
| **EC2 instance** | A virtual computer running on AWS infrastructure. |
| **AMI** | Amazon Machine Image — the template that provides the operating system for the instance. |
| **Instance type** | The compute capacity (such as CPU and memory) assigned to the instance. |
| **Key pair** | A pair of cryptographic keys used to authenticate an SSH connection. The `.pem` file is the private key kept on your computer. |
| **Security group** | A virtual firewall that controls which network traffic can reach the instance. |
| **Public IPv4 address** | The address used to reach the instance over the internet. |
| **Spot Instance** | EC2 capacity available at a discounted price, but AWS can interrupt it when it needs the capacity back. |

### Spot Instance vs On-Demand Instance

An **On-Demand Instance** is requested at the regular On-Demand price. A **Spot Instance** uses spare AWS capacity and can cost less, which makes it useful for flexible tasks, experiments and workloads that can tolerate interruption.

 Spot capacity is not guaranteed to remain available. Do not use a Spot Instance for important work that cannot be interrupted unless you have designed for interruption and saved your data safely.

---

##  Part A — Create a Spot Instance  

**A1.** Sign in to the AWS Management Console. Search for **EC2** in the search bar and open the EC2 service.

<img width="940" height="388" alt="image" src="https://github.com/user-attachments/assets/0322471a-c25b-460f-823e-b7483d0a10b6" />



**A2.** On the EC2 dashboard, select **Launch instance**.
<img width="940" height="388" alt="image" src="https://github.com/user-attachments/assets/dfca4222-18d3-4dbf-bb02-10db3e01a8ed" />




**A3. Name the instance.** Enter a name that helps you identify it. In this exercise, the name used is `Spot-Instance`.
<img width="940" height="269" alt="image" src="https://github.com/user-attachments/assets/882ad0d5-e105-48f8-b145-8a0448cf03e2" />


**A4. Choose an AMI.** Under **Application and OS Images (Amazon Machine Image)**, select **Ubuntu**. An AMI is the operating system image from which the virtual machine is created.
<img width="940" height="485" alt="image" src="https://github.com/user-attachments/assets/89b00c2f-dfba-42ae-a4de-f3d98ae5cbc2" />


**A5. Choose an instance type.** Select `t3.micro` for this exercise. The instance type determines the virtual CPU and memory available to the server. Check the current pricing and eligibility shown in your own AWS account before launching.
<img width="940" height="247" alt="image" src="https://github.com/user-attachments/assets/4abf2597-e4ca-4dc6-8ddb-38fb0247af66" />


**A6. Create a key pair.** Under **Key pair (login)**, select **Create new key pair**. Use the settings shown below:

1. Enter a key-pair name (the screenshot uses `ice-water`).
2. Select **RSA** as the key-pair type.
3. Select **`.pem`** as the private-key file format.
4. Click **Create key pair** and save the downloaded file in a safe location.
<img width="940" height="162" alt="image" src="https://github.com/user-attachments/assets/f39dee56-8e01-4bd6-af1a-56fd8d9a664c" />

<img width="934" height="848" alt="image" src="https://github.com/user-attachments/assets/f28d2cbc-fa6e-4e31-b865-4b1936cb868c" />


> 🔐 The `.pem` file is your private key. Keep it private, do not upload it to GitHub, and do not share it. AWS does not let you download the same private key again after creation.

**A7. Configure network settings.** Choose or create a security group and allow **SSH** traffic on port **22** so that you can connect to the Ubuntu machine.

<img width="940" height="563" alt="image" src="https://github.com/user-attachments/assets/55a3e607-3949-4d74-9610-3bbe4ca9a557" />



> 🛡️ The screenshot uses SSH access from **Anywhere** (`0.0.0.0/0`). This makes the SSH port reachable from any public IP, so it is less restrictive. For better security, allow only your current public IP address (or a trusted VPN range) whenever possible. Never open ports that are not required.

**A8. Configure storage.** The screenshot shows an 8 GiB root volume. Keep the required storage for your exercise and review the amount before launching. Storage is the disk space available to the instance.

<img width="940" height="284" alt="image" src="https://github.com/user-attachments/assets/c2a5a5b0-b237-4d63-a745-f05b41e5f260" />


**A9. Select Spot Instances.** Expand **Advanced details** and find **Purchasing option**. Select **Spot instances**.

<img width="894" height="123" alt="image" src="https://github.com/user-attachments/assets/bb181686-5a45-4364-9ec1-179dcf87998f" />


<img width="940" height="363" alt="image" src="https://github.com/user-attachments/assets/b7f675b1-4da5-48a0-9805-94f85ac99289" />


Choose the request options shown in the screenshots:

- **Maximum price:** No maximum price (AWS caps the Spot price at the On-Demand price).
- **Request type:** One-time.
- **Interruption behaviour:** Terminate.

A **one-time** request is fulfilled once; it is not automatically maintained as a persistent request if capacity is interrupted. With **Terminate**, AWS terminates the instance when the Spot capacity is interrupted.

<img width="940" height="426" alt="image" src="https://github.com/user-attachments/assets/423cce2e-517e-4118-8414-4255ad115bf7" />


<img width="940" height="339" alt="image" src="https://github.com/user-attachments/assets/cffd4fa3-1c9e-4056-b0f5-f236a17b7844" />


**A10. Review and launch.** Check the summary, confirm that Ubuntu, `t3.micro`, the security group and storage settings are correct, and click **Launch instance**.

<img width="746" height="800" alt="image" src="https://github.com/user-attachments/assets/4c3d8997-fbfb-4b4e-9a61-d1865fe49ffe" />


**A11. Verify the instance.** Open **Instances**. Wait until the instance state is **Running** and the status checks show **3/3 checks passed**. Refresh the page if the latest status is not visible yet.

<img width="940" height="449" alt="image" src="https://github.com/user-attachments/assets/10a8f292-3639-4062-ac93-39e3307659a8" />

**A12. Verify the Spot request.** Open **Spot Requests** from the EC2 navigation panel and confirm that the request has been fulfilled.

<img width="919" height="186" alt="image" src="https://github.com/user-attachments/assets/89c6d61a-4d26-4080-9998-9cf7578127b2" />


---

## Part B — Connect to Ubuntu using SSH

SSH (Secure Shell) lets you access and manage a remote computer through a secure terminal connection.

**B1. Copy the public IP address.** Select your running instance and copy its **Public IPv4 address** from the instance details.

<img width="940" height="244" alt="image" src="https://github.com/user-attachments/assets/4a02b4ca-d3fa-4362-8fb0-f3d0e120bc56" />


**B2. Open Git Bash or PowerShell** on your own computer. Move to the folder where the downloaded `.pem` file is stored. For example, if it is in your Internship folder:

```bash
cd ~/OneDrive/Internship
```

**B3. Connect using SSH.** Replace the key filename and IP address with your own values:

```bash
ssh -i "ice-water.pem" ubuntu@<PUBLIC_IP_ADDRESS>
```

| Part | Meaning |
|---|---|
| `ssh` | Starts the SSH client. |
| `-i` | Specifies the identity (private-key) file. It is a lowercase `i`. |
| `ice-water.pem` | The private key downloaded when creating the key pair. |
| `ubuntu` | Default username for the Ubuntu AMI used in this exercise. |
| `<PUBLIC_IP_ADDRESS>` | The public IPv4 address copied from the EC2 instance. |

> 💡 In the original terminal screenshot the command uses `-I` (capital i). The correct SSH option is lowercase **`-i`**.

**B4. Confirm the first connection.** The first time you connect, SSH may ask whether you trust the host key. Type `yes` and press Enter if the IP address is the instance you intended to access.

<img width="940" height="208" alt="image" src="https://github.com/user-attachments/assets/2b80be21-d58a-44fa-ac50-1f343b0f4dc5" />


**B5. Check that you are connected.** Run:

```bash
whoami
```

The expected output is:

```text
ubuntu
```

The prompt will look similar to `ubuntu@ip-172-31-xx-xx:~$`. This indicates that commands are now running on the remote Ubuntu server, not on your Windows computer.

<img width="610" height="90" alt="image" src="https://github.com/user-attachments/assets/7344eed0-94c1-4be4-be0e-665df37a02c8" />


To leave the remote server and return to your local terminal, run:

```bash
exit
```

<img width="814" height="184" alt="image" src="https://github.com/user-attachments/assets/d45935f4-8cea-48ae-a69e-77f55e270d0d" />


---

## Part C — Terminate the Spot Instance

After completing the exercise, return to **EC2 → Instances**, select the Spot Instance, choose **Instance state → Terminate instance**, review the confirmation and confirm termination.

<img width="940" height="235" alt="image" src="https://github.com/user-attachments/assets/1fe96a03-28a4-4d67-b21b-44b78f708c3d" />


<img width="940" height="478" alt="image" src="https://github.com/user-attachments/assets/e8eedef6-c3e5-43a3-a46a-6b6406e67cd0" />


The instance state should change to **Terminated**.



> **Billing reminder:** Terminating the instance stops compute charges for that instance, but check for any other billable resources you created (for example, unattached EBS volumes or snapshots). Spot pricing and eligibility can vary by Region, instance type and time.

---

##  Part D — Linux Fundamentals

Now that we have connected to an Ubuntu server, let's understand how to work with files and directories. Linux is commonly used for servers, cloud infrastructure and DevOps work, so knowing these commands is an important starting point.

### D1. Understand the Linux prompt and directories

When you connect, you may see a prompt similar to:

```text
ubuntu@ip-172-31-xx-xx:~$
```

- `ubuntu` — the logged-in user.
- `ip-172-31-xx-xx` — the server hostname.
- `~` — the current user's home directory (for Ubuntu, usually `/home/ubuntu`).
- `$` — a normal-user prompt. A `#` prompt generally indicates a root shell.

A few directory terms:

| Term | Meaning |
|---|---|
| `/` | The root directory — the starting point of the Linux filesystem. |
| `/home/ubuntu` | The home directory for the `ubuntu` user. |
| `~` | Shortcut for the current user's home directory. |
| `/root` | The home directory of the root (superuser) account. |
| `.` | The current directory. |
| `..` | The parent directory (one level up). |

> The **root directory** `/` and the **root user** are different things. The root directory is the top of the filesystem; root is the administrator account with elevated privileges.

### D2. Navigation commands

Start by checking where you are and what is inside the current directory.

| Command | What it does | Example |
|---|---|---|
| `pwd` | Prints the present working directory. | `pwd` |
| `ls` | Lists files and directories. | `ls` |
| `ls -l` | Shows a detailed listing (permissions, owner, size and date). | `ls -l` |
| `ls -a` | Includes hidden files (names beginning with `.`). | `ls -a` |
| `cd` | Changes the current directory. | `cd /home/ubuntu` |
| `cd ..` | Moves one directory level up. | `cd ..` |
| `cd ~` | Returns to your home directory. | `cd ~` |

**Try it:**

```bash
pwd
ls
ls -l
cd /tmp
pwd
cd ~
pwd
```

A path beginning with `/` is an **absolute path**. A path that starts from your current location is a **relative path**.

### D3. Create directories

Use `mkdir` (make directory) to create a folder.

```bash
mkdir practice
```

This creates a directory named `practice` in the current location. To create nested directories in one command, use `-p`:

```bash
mkdir -p ~/linux-practice/files
```

Move into the directory and list its contents:

```bash
cd ~/linux-practice/files
pwd
ls
```

To remove an empty directory, use:

```bash
rmdir practice
```

`rmdir` works only when the directory is empty. Be careful with `rm -r`, which can delete a directory and its contents.

### D4. Create and read files

Use `touch` to create an empty file:

```bash
touch notes.txt
```

Use `echo` to write text into a file. A single `>` creates or overwrites the file:

```bash
echo "Hello Linux" > notes.txt
```

Use `>>` to append text without replacing the existing content:

```bash
echo "This is my second line" >> notes.txt
```

Use `cat` to display the file contents:

```bash
cat notes.txt
```

Expected output:

```text
Hello Linux
This is my second line
```

### D5. Copy, rename and delete files

| Command | Purpose | Example |
|---|---|---|
| `cp` | Copies a file. | `cp notes.txt notes-copy.txt` |
| `mv` | Moves or renames a file. | `mv notes-copy.txt backup.txt` |
| `rm` | Deletes a file. | `rm backup.txt` |

Try the commands one by one:

```bash
cp notes.txt notes-copy.txt
ls
mv notes-copy.txt backup.txt
ls
rm backup.txt
ls
```

>  Linux terminal deletion normally does not move files to a Recycle Bin. Check the filename and path before using `rm`. Avoid running destructive commands with `sudo` unless you understand exactly what they will affect.

### D6. Check the current user and use sudo

```bash
whoami
```

`whoami` prints the username of the account currently logged in. On this Ubuntu EC2 instance, it should print `ubuntu`.

Some administrative operations require elevated privileges. Use `sudo` before the command when necessary:

```bash
sudo apt update
```

`sudo` means “superuser do”. It runs the specified command with administrator privileges, if your account is allowed to do so. Prefer using `sudo` for the individual command instead of staying logged in as the root user.

### D7. Other useful commands

| Command | Purpose | Example |
|---|---|---|
| `clear` | Clears the visible terminal screen. | `clear` |
| `head` | Displays the first lines of a file. | `head notes.txt` |
| `tail` | Displays the last lines of a file. | `tail notes.txt` |
| `grep` | Searches for matching text. | `grep "Linux" notes.txt` |
| `chmod` | Changes file permissions. | `chmod 755 script.sh` |
| `man` | Opens the manual for a command. | `man ls` |
| `su` | Switches to another user when permitted. | `su -` |

Press `q` to exit a manual page opened with `man`.

### D8. Quick command reference

| Command | Meaning |
|---|---|
| `pwd` | Show current location. |
| `ls`, `ls -l`, `ls -a` | List directory contents. |
| `cd <path>` | Move to another directory. |
| `mkdir <name>` | Create a directory. |
| `rmdir <name>` | Remove an empty directory. |
| `touch <file>` | Create an empty file. |
| `cat <file>` | Display file contents. |
| `echo "text" > <file>` | Write or overwrite file contents. |
| `echo "text" >> <file>` | Append text to a file. |
| `cp <source> <destination>` | Copy a file. |
| `mv <source> <destination>` | Move or rename a file. |
| `rm <file>` | Delete a file. |
| `whoami` | Show the current username. |
| `sudo <command>` | Run a command with elevated privileges. |
| `clear` | Clear the terminal display. |
| `grep "text" <file>` | Search for text in a file. |

---

## Result

A Spot Instance was launched, its running status and Spot request were checked, and an SSH connection to the Ubuntu server was established successfully. The instance was then terminated after the exercise. We also covered the basic Linux commands used to navigate directories, create and manage files, and perform simple administrative tasks.


---

*End of Day 2 report.*
