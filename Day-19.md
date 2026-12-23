# Day 19 – Jenkins Installation and Configuration

## Contents

| S.No. | Topic |
|:---:|---|
| 1 | Environment and EC2 Instance Configuration |
| 2 | Update the System |
| 3 | Install Java |
| 4 | Add the Jenkins Repository |
| 5 | Install Jenkins |
| 6 | Manage the Jenkins Service |
| 7 | Access Jenkins from the Browser |
| 8 | Retrieve the Initial Administrator Password |
| 9 | Complete the Initial Jenkins Setup |
| 10 | Create and Run the First Pipeline |
| 11 | Install the Pipeline: Stage View Plugin |


# 1. Environment and EC2 Instance Configuration

For this practical, I used an **AWS EC2 Ubuntu instance** as the Jenkins Master server. The instance was configured with the required compute resources, storage and network access to install and run Jenkins.

## EC2 Instance Configuration

The following configurations are suitable for running a Jenkins server:

| Configuration | Details |
|---|---|
| Cloud Provider | Amazon Web Services (AWS) |
| Service | Amazon EC2 |
| Instance Name | JenkinsMaster |
| Operating System | Ubuntu Server |
| Instance Type | c7i-flex.large|
| Storage | 80 GB General Purpose SSD (gp3) |
| Architecture | 64-bit |
| Application | Jenkins |
| Default Jenkins Port | 8080 |


## Network and Security Configuration

I configured the EC2 Security Group to control incoming and outgoing traffic to the Jenkins server.

The following inbound rules are required:

| Type | Protocol | Port Range | Source | Purpose |
|---|---|---|---|---|
| SSH | TCP | 22 | My IP | Secure SSH access to the Ubuntu server |
| Custom TCP | TCP | 8080 | My IP | Accessing the Jenkins dashboard through a browser |

**Security considerations:**

- SSH access was restricted to my IP address instead of allowing access from all IP addresses.
- Port 8080 was allowed to access the Jenkins web interface.
- The Jenkins dashboard was accessed using the EC2 instance's public IPv4 address.
- The security group was used as a virtual firewall to control network traffic.
- Unnecessary inbound ports were kept closed.

<img width="1262" height="577" alt="image" src="https://github.com/user-attachments/assets/6c6880eb-7b97-4800-9d07-a689b603b141" />
<img width="1337" height="642" alt="image" src="https://github.com/user-attachments/assets/8485ec8f-e109-4620-a13f-a0d78720f0f9" />
<img width="1367" height="687" alt="image" src="https://github.com/user-attachments/assets/cbe56ac5-fd32-4bb3-b79c-1c1bc9e67955" />
<img width="1281" height="547" alt="image" src="https://github.com/user-attachments/assets/4272c020-a47d-4872-ade3-123ba6ae9ec8" />
<img width="616" height="662" alt="image" src="https://github.com/user-attachments/assets/a661638b-d0fd-4b02-af96-f2bd667a3d51" />
<img width="1912" height="882" alt="image" src="https://github.com/user-attachments/assets/b04d8b5b-c979-49c8-a773-94d8fabebab4" />


## Prerequisites

Before starting the installation, the following requirements were ensured:

- An active AWS account with permission to create and manage EC2 instances.
- An Ubuntu EC2 instance with administrative access.
- A compatible Java Development Kit (JDK).
- Internet connectivity for downloading Jenkins packages and dependencies.
- Appropriate security group rules for SSH and Jenkins web access.
- A valid SSH key pair for connecting to the EC2 instance.

  Connect to SSH-
  <img width="1235" height="702" alt="image" src="https://github.com/user-attachments/assets/51d84a89-168f-4a53-9cd1-5a45e249785c" />

  Check whether the Java is already installed

  <img width="1380" height="333" alt="image" src="https://github.com/user-attachments/assets/36f5463d-412c-4a64-b83e-048f2ea5baa9" />



# 2. Update the System

First, I updated the package lists and upgraded the available packages.

```bash
sudo apt update 
```
<img width="1537" height="465" alt="Screenshot 2026-12-23 202931" src="https://github.com/user-attachments/assets/8a67af74-9bcb-4e90-834d-66c4d59acfbb" />


# 3. Install Java

Jenkins requires a supported Java version. I installed OpenJDK 21.

```bash
sudo apt install openjdk-25-jdk -y
```
<img width="1521" height="536" alt="Screenshot 2026-12-23 203001" src="https://github.com/user-attachments/assets/8fbc9ed3-797e-40d9-ab39-862faffee1fe" />

To verify the Java installation:

```bash
java -version
```

# 4. Add the Jenkins Repository

I added the official Jenkins package repository so that Jenkins could be installed using `apt`.

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
```
<img width="1264" height="332" alt="image" src="https://github.com/user-attachments/assets/9fd5c956-49ca-4a2e-86ee-c0a0c48260f3" />


```bash
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
```
<img width="1165" height="331" alt="image" src="https://github.com/user-attachments/assets/cfca322b-de3b-4673-83b6-22ca40c6e6e3" />

# 5. Install Jenkins

After adding the repository, I updated the package list and installed Jenkins.

```bash
sudo apt update
sudo apt install jenkins -y
```
<img width="1152" height="325" alt="image" src="https://github.com/user-attachments/assets/a732166d-5ab1-445b-b087-991f5f02e4f6" />

<img width="1502" height="882" alt="image" src="https://github.com/user-attachments/assets/9932e7b5-ec13-41b0-805f-9c64a347c0fd" />


# 6. Manage the Jenkins Service

I used `systemctl` to check and manage the Jenkins service.

```bash
sudo systemctl status jenkins
sudo systemctl start jenkins
sudo systemctl enable jenkins
```
<img width="1891" height="642" alt="image" src="https://github.com/user-attachments/assets/bc1a1442-3591-427e-bbe6-476380992425" />

Useful service commands:

| Command | Purpose |
| --- | --- |
| `sudo systemctl status jenkins` | Checks the current service status. |
| `sudo systemctl start jenkins` | Starts Jenkins. |
| `sudo systemctl stop jenkins` | Stops Jenkins. |
| `sudo systemctl restart jenkins` | Restarts Jenkins. |
| `sudo systemctl enable jenkins` | Configures Jenkins to start automatically at boot. |
| `sudo systemctl disable jenkins` | Disables automatic startup at boot. |


# 7. Access Jenkins from the Browser

Jenkins runs on port **8080** by default.

I opened Jenkins in my browser using:

```text
http://<EC2-Public-IP>:8080
```

Before accessing it, I made sure that inbound traffic on TCP port `8080` was allowed in the EC2 security group.
<img width="1592" height="482" alt="image" src="https://github.com/user-attachments/assets/3ad20133-4d9e-4bf4-8b86-aa9e9d757e68" />
<img width="1827" height="970" alt="image" src="https://github.com/user-attachments/assets/ad84fc94-035f-4e6c-b05b-cf70d736ed23" />


# 8. Retrieve the Initial Administrator Password

When Jenkins is opened for the first time, it asks for the initial administrator password.

The password is stored in:

```text
/var/lib/jenkins/secrets/initialAdminPassword
```
<img width="1827" height="966" alt="image" src="https://github.com/user-attachments/assets/09668660-f590-4731-bc80-307cc29cf4b2" />


Another way Of getting the password follow the commands:
<img width="1917" height="838" alt="image" src="https://github.com/user-attachments/assets/cf4b9400-8622-44e3-ab53-77f8088dcdbc" />
<img width="1793" height="519" alt="image" src="https://github.com/user-attachments/assets/917fd2be-170b-472d-9004-4a0b7bead0df" />

I navigated through the Linux directories to locate the Jenkins data directory:

```bash
cd /
cd var
cd lib
cd jenkins
```

The Jenkins directory contains configuration files, jobs, plugins, users and other Jenkins data. The `secrets` directory is protected, so a normal user may not have permission to enter it.

To display the initial administrator password, I used:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

The same protected directory can be inspected with administrative privileges when required. Avoid changing or sharing the secret files.

**Screenshot:**  
<!-- Add screenshot of the terminal showing the password retrieval. Do not expose the password in a public repository. -->

# 9. Complete the Initial Jenkins Setup

After retrieving the password, I entered it on the Jenkins unlock page.

I then:

1. Unlocked Jenkins using the initial administrator password.  <img width="1320" height="846" alt="image" src="https://github.com/user-attachments/assets/213a2b05-43da-4a2a-ac9b-ae63fb0d8c7c" />


2. Completed the initial setup wizard. 
3. Installed the suggested plugins.
4. Created my own Jenkins user.<img width="1276" height="866" alt="image" src="https://github.com/user-attachments/assets/5480bc88-1ebe-4b8a-bb3d-7357a2acb88a" />
<img width="1005" height="627" alt="Screenshot 2026-12-23 204759" src="https://github.com/user-attachments/assets/2d85a5c8-8372-4b6f-8268-a8b343722ef2" />

5. Completed the setup and opened the Jenkins dashboard.<img width="1311" height="871" alt="Screenshot 2026-12-23 204642" src="https://github.com/user-attachments/assets/8ceac55b-5e5a-4d6e-a4e6-c6c44ff486b0" />
![Uploading Screenshot 2026-12-23 204759.png…]()

<img width="1907" height="751" alt="Screenshot 2026-12-23 204833" src="https://github.com/user-attachments/assets/3b7b592c-79da-4cb3-9536-7a7629d6c38c" />


# 10. Create and Run the First Pipeline

After reaching the Jenkins dashboard, I created my first pipeline.

Steps followed:

1. Selected **New Item** from the Jenkins dashboard.<img width="1907" height="751" alt="image" src="https://github.com/user-attachments/assets/b667132e-04b9-4e62-8b77-2c98e1699ab9" />

2. Entered a name for the pipeline.
3. Selected **Pipeline** as the item type.
4. Clicked **OK**.<img width="1571" height="892" alt="image" src="https://github.com/user-attachments/assets/11ed0b67-9183-4e62-ba99-489acd1e9674" />
  *Pipeline Sample Script:

   <img width="1008" height="927" alt="image" src="https://github.com/user-attachments/assets/96395cc2-2145-4411-9f93-85267d1661b7" />

6. Added the pipeline definition in the Pipeline script section.<img width="1342" height="597" alt="image" src="https://github.com/user-attachments/assets/17f56f74-6bf0-4df6-945b-41368c966708" />

7. Saved the configuration.
8. Selected **Build Now** to execute it.<img width="918" height="500" alt="image" src="https://github.com/user-attachments/assets/413b60f2-7e19-446a-9be2-8c8a7a4c5505" />

9. Opened the build details and checked the console output.

The pipeline executed successfully.


# 11. Install the Pipeline: Stage View Plugin

I installed the **Pipeline: Stage View** plugin to view pipeline execution in a stage-based format.

Steps followed:

1. Opened **Manage Jenkins**.
2. Navigated to **Plugins**.
3. Searched for **Pipeline: Stage View**.
4. Installed the plugin.
5. Returned to the pipeline page and checked the Stage View.

The plugin displays the pipeline stages and their execution status, making it easier to understand the progress of a pipeline.

<img width="1906" height="820" alt="image" src="https://github.com/user-attachments/assets/0c7b325c-ad9f-403c-a486-bd0c1e63bdc4" />

