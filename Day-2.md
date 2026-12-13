# Day 2 — AWS Spot Instance & Linux Fundamentals

| | |
|---|---|
| 🕘 **Session** | Day 2 |
| 🌐☁️ **Where** | AWS Management Console → EC2 instance → SSH terminal |
| 🎯 **Objective** | Launch an EC2 Spot Instance, connect to it using SSH, and practise the Linux commands used to work with files and directories. |
| 🏁 **You will have** | A Spot Instance launched and verified, a successful SSH connection, and hands-on practice with basic Linux commands. |

---

## 📋 Before you start

| Requirement | Check |
|---|---|
| AWS account | You can sign in to the AWS Management Console. |
| SSH client | Git Bash or Windows PowerShell is available. |
| Key pair | You can download and safely store a `.pem` private key. |
| Basic preparation | Keep a note of the AWS Region and the public IPv4 address shown for your instance. |

> 💡 **A quick note:** EC2 is the AWS service used to create virtual servers in the cloud. We will use an Ubuntu machine so that we can practise Linux commands on a real remote server.

## 📚 Concepts — what are we creating?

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

⚠️ Spot capacity is not guaranteed to remain available. Do not use a Spot Instance for important work that cannot be interrupted unless you have designed for interruption and saved your data safely.

---

## 🛠️ Part A — Create a Spot Instance 🌐 AWS Console

**A1.** Sign in to the AWS Management Console. Search for **EC2** in the search bar and open the EC2 service.

![alt text](image.png)

*The screenshot shows the AWS service search. Select EC2 to open the EC2 dashboard, where instances can be launched and managed.*

**A2.** On the EC2 dashboard, select **Launch instance**.

![Launch instance button](images/image-02.png)

*This opens the instance configuration page. Here we choose the operating system, instance size, login key, network settings and storage.*

**A3. Name the instance.** Enter a name that helps you identify it. In this exercise, the name used is `Spot-Instance`.

![Instance name](images/image-03.png)

**A4. Choose an AMI.** Under **Application and OS Images (Amazon Machine Image)**, select **Ubuntu**. An AMI is the operating system image from which the virtual machine is created.

![Ubuntu AMI selection](images/image-04.png)

**A5. Choose an instance type.** Select `t3.micro` for this exercise. The instance type determines the virtual CPU and memory available to the server. Check the current pricing and eligibility shown in your own AWS account before launching.

![Instance type selection](images/image-05.png)

**A6. Create a key pair.** Under **Key pair (login)**, select **Create new key pair**. Use the settings shown below:

1. Enter a key-pair name (the screenshot uses `ice-water`).
2. Select **RSA** as the key-pair type.
3. Select **`.pem`** as the private-key file format.
4. Click **Create key pair** and save the downloaded file in a safe location.

![Create key pair](images/image-06.png)

![Key pair settings](images/image-07.png)

> 🔐 The `.pem` file is your private key. Keep it private, do not upload it to GitHub, and do not share it. AWS does not let you download the same private key again after creation.

**A7. Configure network settings.** Choose or create a security group and allow **SSH** traffic on port **22** so that you can connect to the Ubuntu machine.

![Network settings and SSH rule](images/image-08.png)

> 🛡️ The screenshot uses SSH access from **Anywhere** (`0.0.0.0/0`). This makes the SSH port reachable from any public IP, so it is less restrictive. For better security, allow only your current public IP address (or a trusted VPN range) whenever possible. Never open ports that are not required.

**A8. Configure storage.** The screenshot shows an 8 GiB root volume. Keep the required storage for your exercise and review the amount before launching. Storage is the disk space available to the instance.

![Storage configuration](images/image-09.png)

**A9. Select Spot Instances.** Expand **Advanced details** and find **Purchasing option**. Select **Spot instances**.

![Advanced details](images/image-10.png)

![Select Spot instances](images/image-11.png)

Choose the request options shown in the screenshots:

- **Maximum price:** No maximum price (AWS caps the Spot price at the On-Demand price).
- **Request type:** One-time.
- **Interruption behaviour:** Terminate.

A **one-time** request is fulfilled once; it is not automatically maintained as a persistent request if capacity is interrupted. With **Terminate**, AWS terminates the instance when the Spot capacity is interrupted.

![Spot request type and maximum price](images/image-12.png)

![Interruption behaviour](images/image-13.png)

**A10. Review and launch.** Check the summary, confirm that Ubuntu, `t3.micro`, the security group and storage settings are correct, and click **Launch instance**.

![Launch instance summary](images/image-14.png)

**A11. Verify the instance.** Open **Instances**. Wait until the instance state is **Running** and the status checks show **3/3 checks passed**. Refresh the page if the latest status is not visible yet.

![Running instance and status checks](images/image-15.png)

**A12. Verify the Spot request.** Open **Spot Requests** from the EC2 navigation panel and confirm that the request has been fulfilled.

![Spot request status](images/image-16.png)

---

## 💻 Part B — Connect to Ubuntu using SSH

SSH (Secure Shell) lets you access and manage a remote computer through a secure terminal connection.

**B1. Copy the public IP address.** Select your running instance and copy its **Public IPv4 address** from the instance details.

![Copy public IPv4 address](images/image-17.png)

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

![SSH command and first-time confirmation](images/image-18.png)

**B5. Check that you are connected.** Run:

```bash
whoami
```

The expected output is:

```text
ubuntu
```

The prompt will look similar to `ubuntu@ip-172-31-xx-xx:~$`. This indicates that commands are now running on the remote Ubuntu server, not on your Windows computer.

![Successful SSH terminal](images/image-19.png)

To leave the remote server and return to your local terminal, run:

```bash
exit
```

![SSH exit](images/image-20.png)

---

## 🧹 Part C — Terminate the Spot Instance

After completing the exercise, return to **EC2 → Instances**, select the Spot Instance, choose **Instance state → Terminate instance**, review the confirmation and confirm termination.

![Terminate instance option](images/image-21.png)

![Confirm termination](images/image-22.png)

The instance state should change to **Terminated**.

![Terminated instance](images/image-23.png)

> 💰 **Billing reminder:** Terminating the instance stops compute charges for that instance, but check for any other billable resources you created (for example, unattached EBS volumes or snapshots). Spot pricing and eligibility can vary by Region, instance type and time.

---

## 🐧 Part D — Linux Fundamentals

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

> ⚠️ The **root directory** `/` and the **root user** are different things. The root directory is the top of the filesystem; root is the administrator account with elevated privileges.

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

> ⚠️ Linux terminal deletion normally does not move files to a Recycle Bin. Check the filename and path before using `rm`. Avoid running destructive commands with `sudo` unless you understand exactly what they will affect.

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

## 🏁 Result

A Spot Instance was launched, its running status and Spot request were checked, and an SSH connection to the Ubuntu server was established successfully. The instance was then terminated after the exercise. We also covered the basic Linux commands used to navigate directories, create and manage files, and perform simple administrative tasks.

## 🏋️ Practice tasks

1. Run `pwd` and identify your current directory.
2. Create a directory named `day2-practice` inside your home directory.
3. Inside it, create a file named `about.txt` using `touch`.
4. Add a line of text using `echo`, then display it using `cat`.
5. Copy the file, rename the copy, and remove the renamed file.
6. Run `whoami` and check which user is logged in.

## 🎤 Beginner check

- **What is an EC2 instance?** A virtual server running on AWS.
- **What is a Spot Instance?** An instance that uses spare AWS capacity at a potentially lower price, but can be interrupted.
- **Why do we use a key pair?** To authenticate securely when connecting to the instance.
- **What does SSH do?** It provides a secure remote terminal connection.
- **What is the difference between `/` and `~`?** `/` is the top of the filesystem; `~` is the current user's home directory.
- **What is the difference between `>` and `>>`?** `>` overwrites or creates a file; `>>` appends to it.
- **What does `sudo` do?** It runs a command with elevated privileges.

---

*End of Day 2 report.*
