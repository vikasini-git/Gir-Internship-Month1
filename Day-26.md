# Day 26 – Nexus Repository Manager Setup and Maven Artifact Deployment

> **Internship:** DevSecOps Internship – GIR Technologies  
> **Day:** 26  
> **Focus Area:** Artifact Repository Management and Application Deployment  
> **Platform:** AWS EC2 | Ubuntu | Sonatype Nexus Repository Manager | Apache Maven | Spring Boot

---

## 1. Overview

On Day 26, I worked with **Sonatype Nexus Repository Manager 3** to understand how application build artifacts can be stored and managed in a central repository.

I installed and configured Nexus on an AWS EC2 instance, set up the required Java runtimes, and connected a Spring Boot project to Nexus through Maven. I then used Maven to deploy the generated application artifact to a hosted repository and verified the upload through the Nexus web interface.

This exercise demonstrated the role of artifact repositories in maintaining and distributing build outputs as part of a software delivery workflow.

## 2. Environment and Requirements

The practical was performed using the following environment.

| Component | Configuration |
|---|---|
| Cloud platform | AWS |
| Compute service | Amazon EC2 |
| Instance type | `t3.medium` |
| Operating system | Ubuntu 22.04 LTS |
| Repository manager | Sonatype Nexus Repository Manager 3 |
| Java runtime for Nexus | OpenJDK 25 |
| Java runtime for Spring Boot | OpenJDK 25 |
| Build tool | Apache Maven |
| Application | Spring Boot |

The instance configuration used in the reference setup provides 2 vCPUs and 4 GB RAM.

## 3. Practical Implementation

### Step 1 – Prepare the EC2 Environment

I connected to the Ubuntu EC2 instance and updated the package index and installed packages. This ensured that the environment was ready for the required installations.
<img width="1405" height="981" alt="Screenshot 2026-12-27 202204" src="https://github.com/user-attachments/assets/83e02aa2-df19-4bac-8519-3f95d5cd0961" />

```bash
sudo apt update && sudo apt upgrade -y
```

<img width="1306" height="470" alt="image" src="https://github.com/user-attachments/assets/6c4c67ae-4f49-4b4d-acd7-0581758ad98a" />

---

### Step 2 – Install the Required Java Versions

Nexus and the Spring Boot application were configured to use separate Java runtimes.

First, I installed OpenJDK 25 for Nexus:

```bash
sudo apt install openjdk-25-jdk-headless -y
java -version
```

Next, I installed OpenJDK 25 for the Spring Boot application:

```bash
sudo apt install openjdk-21-jdk -y
/usr/lib/jvm/java-21-openjdk-amd64/bin/java -version
```
I have already installed the JDK after launching the instance. I am using the same instance as that I have used for Docker. So Currently, I couldn't paste the Scrrenshot of that.

---

### Step 3 – Download and Extract Nexus

I moved to the `/opt` directory, downloaded the Nexus Repository Manager archive, and extracted it.

```bash
cd /opt
```
<img width="1506" height="233" alt="image" src="https://github.com/user-attachments/assets/9dddf9e7-6f76-4e84-85cb-ed56662e1f1d" />

```bash
sudo wget https://download.sonatype.com/nexus/3/nexus-3.92.2-01-linux-x86_64.tar.gz
```
<img width="1857" height="289" alt="image" src="https://github.com/user-attachments/assets/e7eba321-af9f-4d9c-baa9-bac5c8a4ec3b" />

```bash
sudo tar -zxvf nexus-3.92.2-01-linux-x86_64.tar.gz
```
<img width="1011" height="848" alt="image" src="https://github.com/user-attachments/assets/6d54cbcb-0384-49c5-8a81-1282511d037d" />



I renamed the extracted directory to make the installation path easier to use:

<img width="970" height="62" alt="image" src="https://github.com/user-attachments/assets/5f604742-830c-4550-a672-79f13fe2eb81" />


```bash
sudo mv /opt/nexus-3.92.2-01 /opt/nexus
```

<img width="972" height="98" alt="image" src="https://github.com/user-attachments/assets/4f612ce2-f1b7-4e97-8fc8-dd8b9e6f52fe" />

---

### Step 4 – Create a Dedicated Nexus User

Instead of running Nexus with root privileges, I created a dedicated system user named `nexus`.

```bash
sudo useradd -r -d /opt/nexus -s /bin/false nexus
```
<img width="936" height="916" alt="image" src="https://github.com/user-attachments/assets/f79ea00e-4ac5-4856-b5f0-6df7076c6eef" />

I assigned ownership of the Nexus installation and work directories to this user:

```bash
sudo chown -R nexus:nexus /opt/nexus
sudo chown -R nexus:nexus /opt/sonatype-work
```
<img width="1001" height="60" alt="image" src="https://github.com/user-attachments/assets/23b80e74-4167-4030-84d7-51e8f565caca" />

I also configured Nexus to run under the dedicated account:

```bash
echo 'run_as_user="nexus"' | sudo tee /opt/nexus/bin/nexus.rc
```
<img width="1415" height="81" alt="Screenshot 2026-12-27 203223" src="https://github.com/user-attachments/assets/6ab7dfda-d3d0-4fc9-8f8b-f7cb1c1968a7" />


---

### Step 5 – Configure Nexus JVM Settings

I opened the Nexus JVM options file:

```bash
sudo nano /opt/nexus/bin/nexus.vmoptions
```
<img width="902" height="48" alt="Screenshot 2026-12-27 203310" src="https://github.com/user-attachments/assets/f85e7b16-2f22-4255-8045-d7f94c6a79fe" />


I configured the memory allocation and the required JVM options for the instance. The memory settings used were:

```properties
-Xms1200m
-Xmx1200m
-XX:MaxDirectMemorySize=2g
```
<img width="952" height="520" alt="Screenshot 2026-12-27 203458" src="https://github.com/user-attachments/assets/11833b53-a840-4af5-9530-f6eaed888cba" />

The remaining options in the file were retained/configured as required by the Nexus setup. These settings define the JVM memory allocation and runtime behaviour for the Nexus process.

---

### Step 6 – Configure Nexus as a Systemd Service

To manage Nexus through Ubuntu's service manager, I created a systemd service file:

```bash
sudo nano /etc/systemd/system/nexus.service
```
<img width="902" height="48" alt="Screenshot 2026-12-27 203310" src="https://github.com/user-attachments/assets/f85e7b16-2f22-4255-8045-d7f94c6a79fe" />


I added the service configuration:

```ini
[Unit]
Description=Nexus Repository Manager
After=network.target

[Service]
Type=forking
LimitNOFILE=65536
User=nexus
Group=nexus
ExecStart=/opt/nexus/bin/nexus start
ExecStop=/opt/nexus/bin/nexus stop
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

This configuration specifies the service account, startup and shutdown commands, and restart behaviour.
<img width="952" height="520" alt="Screenshot 2026-12-27 203458" src="https://github.com/user-attachments/assets/11833b53-a840-4af5-9530-f6eaed888cba" />

NOTE: Change the server port number from 8081 to 8083 to be able to access both the application and the nexus server.
also add the security Inbound rule for 8083.
<img width="942" height="632" alt="image" src="https://github.com/user-attachments/assets/2df6fd45-1469-408c-b0af-7e1e3777fee4" />


### Step 7 – Enable and Start the Nexus Service

After creating the service file, I reloaded systemd so it could recognise the new service. I then enabled and started Nexus.

```bash
sudo systemctl daemon-reload
sudo systemctl enable nexus
sudo systemctl start nexus
sudo systemctl status nexus
```

The status command was used to check whether the service had started successfully.
<img width="932" height="111" alt="Screenshot 2026-12-27 204036" src="https://github.com/user-attachments/assets/fb664621-1644-4039-aaa5-4582532f2f9f" />
<img width="932" height="362" alt="Screenshot 2026-12-27 204045" src="https://github.com/user-attachments/assets/c1b374b2-2ba5-4e8f-9fee-c744347bae63" />


---


### Step 8 – Access the Nexus Web Interface

Once Nexus was running, I opened the following address in a browser:

```text
http://<EC2-Public-IP>:8081
```
<img width="1917" height="262" alt="Screenshot 2026-12-27 204325" src="https://github.com/user-attachments/assets/d4d3b15d-2506-4c91-831a-e9d68f9a5577" />


I used the EC2 instance's public IP address in place of the placeholder. The Nexus web interface was accessed through port `8081`.

<img width="1890" height="962" alt="Screenshot 2026-12-27 204348" src="https://github.com/user-attachments/assets/0e161027-e8bd-4a8f-be88-7beb2f99f613" />

---

### Step 11 – Retrieve the Initial Administrator Password

Nexus generated an initial administrator password during installation. I retrieved it from the server using:
<img width="1890" height="962" alt="image" src="https://github.com/user-attachments/assets/37310791-4b11-407c-b7c1-add6af604385" />


```bash
cat /opt/sonatype-work/nexus3/admin.password
```
<img width="1300" height="63" alt="Screenshot 2026-12-27 204441" src="https://github.com/user-attachments/assets/3dc7a6d0-4f05-47c4-a383-95b1503d8df2" />

I used the username `admin` and the generated password to sign in and complete the initial setup through the web interface.

<img width="701" height="755" alt="Screenshot 2026-12-27 204528" src="https://github.com/user-attachments/assets/0b4e9276-0d90-4cf2-943e-c9d192c12380" />

<img width="927" height="527" alt="Screenshot 2026-12-27 204629" src="https://github.com/user-attachments/assets/5a92c7cd-5899-4fe8-82e5-06a2c264ded9" />
<img width="942" height="532" alt="image" src="https://github.com/user-attachments/assets/23553ed6-0e2e-48f6-8c26-295288bc629d" />

---

### Step 12 – Create Maven Hosted Repositories

After signing in, I opened the repository configuration section in Nexus and created two Maven hosted repositories:

| Repository name | Purpose | Version policy |
|---|---|---|
| `maven-releases` | Stores release versions of application artifacts | Release |
| `maven-snapshots` | Stores development snapshot versions | Snapshot |

These repositories provide separate locations for release and snapshot builds.

**Screenshot – Maven hosted repository configuration**

<!-- Insert Screenshot 14: Creation/configuration of maven-releases -->

**Screenshot – Snapshot repository configuration**

<!-- Insert Screenshot 15: Creation/configuration of maven-snapshots -->

---

### Step 13 – Configure the Spring Boot Project

To connect the Spring Boot project to Nexus, I updated its `pom.xml` file by adding a `distributionManagement` section before the closing `</project>` tag.
<img width="1313" height="137" alt="Screenshot 2026-12-27 205126" src="https://github.com/user-attachments/assets/5bb3951e-17ba-4856-938a-5f1bbc249b1d" />

```xml
<distributionManagement>
    <repository>
        <id>nexus-releases</id>
        <name>Nexus Release Repository</name>
        <url>http://<EC2-Public-IP>:8081/repository/maven-releases/</url>
    </repository>

    <snapshotRepository>
        <id>nexus-snapshots</id>
        <name>Nexus Snapshot Repository</name>
        <url>http://<EC2-Public-IP>:8081/repository/maven-snapshots/</url>
    </snapshotRepository>
</distributionManagement>
```
<img width="1006" height="282" alt="image" src="https://github.com/user-attachments/assets/1dda1665-a342-4750-b74b-fca69ba57dbf" />


I replaced `<EC2-Public-IP>` with the public IP address of the EC2 instance. The repository IDs were used to match the project configuration with the corresponding Maven server credentials.

---

### Step 14 – Configure Maven Authentication

I opened Maven's user-level settings file:

```bash
nano ~/.m2/settings.xml
```

I added server entries for the two repository IDs:

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 https://maven.apache.org/xsd/settings-1.0.0.xsd">

    <servers>
        <server>
            <id>nexus-releases</id>
            <username>admin</username>
            <password>your_nexus_password</password>
        </server>

        <server>
            <id>nexus-snapshots</id>
            <username>admin</username>
            <password>your_nexus_password</password>
        </server>
    </servers>
</settings>
```

The `<id>` values in `settings.xml` match the repository IDs defined in `pom.xml`. Maven uses these matching entries when authenticating with Nexus.

> **Security note:** The password shown above is a placeholder. Credentials should not be committed to source control or exposed in screenshots. For a shared or production environment, use a suitably restricted Nexus account and secure credential management.

<img width="1310" height="580" alt="image" src="https://github.com/user-attachments/assets/2a0ff42f-55de-4337-a101-f758a117ec9c" />

---

### Step 15 – Deploy the Spring Boot Artifact

I moved to the Spring Boot project directory:

I then executed the Maven deployment command:

```bash
mvn clean deploy -DskipTests
```

The command cleaned the previous build output, built the project, skipped test execution, and deployed the generated artifact to the repository configured in `pom.xml`.

<img width="1272" height="826" alt="Screenshot 2026-12-27 210232" src="https://github.com/user-attachments/assets/932bd7f0-fca4-4f5a-8d3e-cfdd6dbfc7e6" />
<img width="1577" height="450" alt="image" src="https://github.com/user-attachments/assets/71554e9b-82a8-4eba-8ab2-8a3bcb033468" />


### Step 16 – Verify the Uploaded Artifact in Nexus

Finally, I returned to the Nexus web interface and opened the **Browse** section. I checked the relevant hosted repository:

- `maven-releases` for release versions.
- `maven-snapshots` for snapshot versions.

I verified that the Spring Boot artifact was listed in the repository after the Maven deployment completed.

<img width="1917" height="753" alt="Screenshot 2026-12-27 210702" src="https://github.com/user-attachments/assets/aa4096b1-e182-4509-9bb3-24789c46066b" />

---

## 4. Useful Nexus Operations

The following commands can be used to manage the Nexus service and inspect its runtime.

| Operation | Command |
|---|---|
| Start Nexus | `sudo systemctl start nexus` |
| Stop Nexus | `sudo systemctl stop nexus` |
| Restart Nexus | `sudo systemctl restart nexus` |
| Check service status | `sudo systemctl status nexus` |
| View Nexus logs | `tail -f /opt/sonatype-work/nexus3/log/nexus.log` |
| Check Java processes | `ps -ef \| grep java` |


## 5. Key Takeaways

- A repository manager provides a central location to store and retrieve build artifacts.
- Nexus can be managed as a Linux system service using `systemctl`.
- Separate Java runtime paths can be configured for applications that require different Java versions.
- Maven's `distributionManagement` section identifies the destination repository for deployment.
- Maven's `settings.xml` stores server authentication details that correspond to repository IDs in the project configuration.
- Release and snapshot artifacts can be maintained in separate hosted repositories.


