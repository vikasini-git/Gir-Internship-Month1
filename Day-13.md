# Day 13 – SonarQube Setup and Maven Code Quality Analysis

> **Internship:** DevSecOps Internship – GIR Technologies  
> **Day:** 13  
> **Focus Area:** Static Code Analysis and Code Quality Management  
> **Tools:** Docker | SonarQube | Apache Maven

---

## Contents

1. Overview
2. Learning Objectives
3. Tools and Environment
4. Introduction to SonarQube
5. Static Code Analysis & Pre-requisites
6. Practical Implementation
   - Step 1 – Check Running Docker Containers
   - Step 2 – Start the SonarQube Container
   - Step 3 – Verify the Container
   - Step 4 – Access the SonarQube Dashboard
   - Step 5 – Sign In and Update the Password
   - Step 6 – Generate a SonarQube Token
   - Step 7 – Configure Environment Variables
   - Step 8 – Run Maven Code Analysis
   - Step 9 – Verify the Analysis Results
7. Important Commands
8. Result


---

## 1. Overview

On Day 13, I worked with **SonarQube** to understand how static code analysis can be integrated into a Maven-based software project. Since Docker had already been covered in the previous practical sessions, I used the existing Docker environment to run SonarQube in a container.

I accessed the SonarQube web dashboard, completed the initial account configuration, generated an authentication token, and configured the SonarQube server details for Maven. Finally, I executed the Maven verification and analysis command to submit the project for code quality inspection.

This practical introduced the role of automated code analysis in identifying code quality issues and supporting secure software development.

## 2. Learning Objectives

By the end of this practical, I was able to:

- Check the status of Docker containers.
- Start a SonarQube server using a Docker container.
- Access the SonarQube web dashboard.
- Complete the initial administrator account configuration.
- Generate an authentication token for analysis.
- Configure the SonarQube host URL and token as environment variables.
- Execute Maven verification and SonarQube analysis.
- View the analysis results in the SonarQube dashboard.

## 3. Tools and Environment

| Component | Purpose |
|---|---|
| Docker | Runs SonarQube in a container |
| SonarQube | Performs static code analysis and reports code quality findings |
| Apache Maven | Builds, verifies and submits the Java project for analysis |
| Web browser | Provides access to the SonarQube dashboard |
| Ubuntu / Linux terminal | Used to execute Docker and Maven commands |

## 4. Introduction to SonarQube

**SonarQube** is a code quality and security analysis platform used to inspect source code and identify potential issues. It supports several programming languages and can be integrated with build tools such as Apache Maven.

SonarQube analyses source code and presents findings through a web-based dashboard. These findings can include:

- **Bugs:** Issues that may cause incorrect application behaviour.
- **Vulnerabilities:** Security weaknesses that may expose an application to risk.
- **Code smells:** Maintainability-related problems that may make code harder to understand or modify.
- **Security Hotspots:** Code sections that require manual review to determine whether they introduce a security risk.
- **Duplications:** Repeated blocks of code that may increase maintenance effort.

### 4.1 Role of SonarQube in DevSecOps

In a DevSecOps workflow, code quality and security checks can be included in the software development and delivery process. SonarQube helps teams identify potential problems earlier, rather than waiting until the application is deployed.

A typical analysis workflow is:

1. The developer updates the source code.
2. Maven prepares and verifies the project.
3. The SonarQube scanner analyses the source code.
4. The analysis report is submitted to the SonarQube server.
5. The dashboard displays the results for review.

## 5. Static Code Analysis

**Static Code Analysis** is the process of examining source code without executing the application. It helps identify coding issues, possible bugs, security-related weaknesses and maintainability concerns.

Unlike dynamic testing, which evaluates an application while it is running, static analysis inspects the code and its structure.

SonarQube provides a central dashboard where developers can review the issues detected during analysis and work towards improving the quality of the codebase.

## Pre-requisites
### Step 1: Connect to your EC2 instance
1. Open AWS Console → EC2 → Instances.
2. Select your newly launched instance.
3. Make sure its state is Running.
4. Copy its Public IPv4 address.
5. Open Git Bash on your Windows laptop.
Run this command:
```bash
ssh -i "ice-water.pem" ubuntu@<PUBLIC-IP>
```
Replace <PUBLIC-IP> with your new instance's public IPv4 address.

If your .pem file is in another folder, provide its complete path.
<img width="1412" height="582" alt="image" src="https://github.com/user-attachments/assets/a8ed4889-19ab-4f88-8bb7-87672c8e2d90" />

### Step 2: Update your Ubuntu instance
After connecting to your EC2 instance, run the following command:
```bash
sudo apt update
```
<img width="1545" height="421" alt="image" src="https://github.com/user-attachments/assets/f460c0d6-7ca2-49a4-b3b4-74ca19ef9e39" />


### Step 3: Install Docker
Since we're running SonarQube using Docker, let's install Docker on your Ubuntu EC2 instance.

Run these commands one by one.
### 3.1 Install Docker
```bash
sudo apt install docker.io -y
```
<img width="1637" height="532" alt="image" src="https://github.com/user-attachments/assets/594654ea-34c7-4489-b76e-e61571f0e94f" />



### 3.2 Start Docker service
```bash
sudo systemctl start docker
```
### 3.3 Enable Docker at startup
```bash
sudo systemctl enable docker
```
This ensures Docker starts automatically whenever your EC2 instance restarts.
### 3.4 Check Docker status
```bash
sudo systemctl status docker
```

<img width="1867" height="690" alt="image" src="https://github.com/user-attachments/assets/979b04f9-6a40-4940-b60b-1c4ecc689374" />

## 6. Practical Implementation

### Step 1 – Check Running Docker Containers

Before starting SonarQube, I checked the status of the existing Docker containers.

```bash
docker ps
```
The `docker ps` command displays containers that are currently running. It helps verify whether a SonarQube container is already active.
<img width="1436" height="270" alt="image" src="https://github.com/user-attachments/assets/f9faa131-defa-4640-9131-eef7b2a2db37" />

If you are configuring for the first time then add the user group to the docker by following above commands.

---

### Step 2 – Start the SonarQube Container

I used Docker to start a SonarQube container and mapped port `9000` of the container to port `9000` on the host machine.

```bash
docker run -d --name sonarqube -p 9000:9000 sonarqube:community
```

**Explanation of the command:**

| Option / Command | Description |
|---|---|
| `docker run` | Creates and starts a new container |
| `-d` | Runs the container in detached mode |
| `--name sonarqube` | Assigns the name `sonarqube` to the container |
| `-p 9000:9000` | Maps host port 9000 to container port 9000 |
| `sonarqube:community` | Specifies the SonarQube image and tag |

The container runs in the background, allowing the terminal to be used for other commands.

<img width="1380" height="367" alt="image" src="https://github.com/user-attachments/assets/cb380797-f8aa-4e92-98e0-18031743c640" />

---

### Step 3 – Verify the Container

After starting the container, I checked whether it was running successfully.

```bash
docker ps
```
<img width="1905" height="173" alt="image" src="https://github.com/user-attachments/assets/5728367c-f320-4fb7-9610-ee868148ac33" />

The output displays the container ID, image, status, port mapping and container name. I verified that the SonarQube container was listed and that port `9000` was mapped.

> **Note:** SonarQube may take some time to initialise after the container starts. If the dashboard is not immediately available, check the container status and logs before proceeding.

To inspect the startup logs, the following command can be used:

```bash
docker logs sonarqube
```
<img width="1845" height="477" alt="image" src="https://github.com/user-attachments/assets/f6d2a6cb-e87d-4896-9c79-b42bb27f78ba" />
<img width="1896" height="257" alt="image" src="https://github.com/user-attachments/assets/3089ff11-e856-4960-b783-148b235b9614" />


### Step 4 – Access the SonarQube Dashboard

Once the container was running and the service had completed its startup, I opened a web browser and accessed SonarQube using the host machine's address and port `9000`.

```text
http://<EC2-PUBLIC-IP>:9000
```

<img width="1891" height="837" alt="image" src="https://github.com/user-attachments/assets/aa80ae98-74f7-4cf3-93e8-e6b87b8d819b" />


For an EC2 instance, the required inbound security group rule must allow TCP traffic on port `9000` from an appropriate trusted source.

---

### Step 5 – Sign In and Update the Password

I signed in to the SonarQube dashboard using the default initial administrator credentials:

| Field | Initial Value |
|---|---|
| Username | `admin` |
| Password | `admin` |

After the first login, SonarQube prompted me to update the default password. I entered a new password and completed the account setup.

> **Security Note:** The default credentials are intended only for initial access. They should be changed immediately. Do not include the updated password in screenshots or reports.
>
> <img width="907" height="581" alt="image" src="https://github.com/user-attachments/assets/b88cc2c3-293a-4e74-bd0d-15186df7333d" />
> <img width="1901" height="880" alt="image" src="https://github.com/user-attachments/assets/3c88f80f-4571-4396-8081-7ddb1555bf7c" />
---

### Step 6 – Generate a SonarQube Token

To allow Maven to communicate with the SonarQube server, I generated an authentication token from the SonarQube dashboard.

The general procedure is:

1. Sign in to the SonarQube dashboard.
2. Open the user account menu.
3. Navigate to **My Account**.
4. Open the **Security** section.<img width="852" height="571" alt="image" src="https://github.com/user-attachments/assets/559499a3-ff70-47af-835c-28f2eb4da78a" />

5. Enter a suitable token name, such as `sonarqube-day`.
6. Select the required token type and expiration period, if prompted.
7. Click **Generate**.<img width="1483" height="505" alt="image" src="https://github.com/user-attachments/assets/f5b12d2b-6798-4c8b-8a0a-f2a6260b2ce7" />

8. Copy and securely store the generated token.

The token is used to authenticate the Maven analysis request with the SonarQube server.

> **Important:** The generated token is a secret credential. It may be displayed only once. Do not publish it in GitHub, Markdown reports, terminal screenshots or shared messages. If a token is exposed, revoke it and generate a replacement.

---

### Step 7 – Configure Environment Variables

I configured the SonarQube server URL and authentication token as environment variables in the terminal.

```bash
export SONAR_HOST_URL="http://<EC2-PUBLIC-IP>:9000"
export SONAR_TOKEN="<YOUR_SONAR_TOKEN>"
```
<img width="1282" height="175" alt="image" src="https://github.com/user-attachments/assets/27c02117-c71b-4e7a-bf08-67708cef7f36" />

**Explanation:**

| Variable | Purpose |
|---|---|
| `SONAR_HOST_URL` | Stores the URL of the SonarQube server |
| `SONAR_TOKEN` | Stores the authentication token used by Maven |

These variables can be referenced by the Maven analysis command. The token value should remain private.

---

### Step 8 – Run Maven Code Analysis

After configuring the environment variables, I moved to the Maven project directory and executed the Maven command to verify the project and submit it for SonarQube analysis.

```bash
mvn clean verify sonar:sonar\
  -Dsonar.projectKey=<PROJECT_KEY> \
  -Dsonar.projectName="<PROJECT_NAME>" \
  -Dsonar.host.url="$SONAR_HOST_URL" \
  -Dsonar.token="$SONAR_TOKEN"
```
<img width="1888" height="676" alt="image" src="https://github.com/user-attachments/assets/efce013b-9c24-4cd5-a545-7a2433aaa70a" />
<img width="1346" height="382" alt="image" src="https://github.com/user-attachments/assets/d84ca949-ea3d-4fff-b26a-17f0c36e877e" />


**Explanation of the command:**

| Command / Property | Description |
|---|---|
| `mvn` | Runs Apache Maven |
| `clean` | Removes previously generated build files |
| `verify` | Executes the build lifecycle through the verification phase |
| `sonar:sonar` | Invokes the SonarQube Maven scanner goal |
| `-Dsonar.projectKey` | Specifies the unique project key in SonarQube |
| `-Dsonar.projectName` | Specifies the project name displayed in SonarQube |
| `-Dsonar.host.url` | Specifies the SonarQube server URL |
| `-Dsonar.token` | Supplies the authentication token |

The project key should match the project identifier configured or created in SonarQube. The project name is the display name shown on the dashboard.

The command performs the Maven build and verification steps, then runs the SonarQube analysis and submits the results to the configured server.
---

### Step 9 – Verify the Analysis Results

After Maven completed the analysis, I opened the SonarQube dashboard and checked the project entry to verify that the analysis report had been submitted.

The dashboard provides information such as:

- Reliability and detected bugs.
- Security and detected vulnerabilities.
- Maintainability and code smells.
- Security hotspots requiring review.
- Code coverage, when test coverage data is configured.
- Duplicated code and other project metrics.

The analysis results can be used to identify areas of the project that require correction or improvement.

**Screenshot 9: SonarQube project analysis dashboard**

<img width="1880" height="820" alt="image" src="https://github.com/user-attachments/assets/f89bdabf-3332-4fc8-bcda-cc7d2a992570" />

---

## 7. Important Commands

| Command | Purpose |
|---|---|
| `docker ps` | Lists running Docker containers |
| `docker ps -a` | Lists all containers, including stopped containers |
| `docker run -d --name sonarqube -p 9000:9000 sonarqube:lts-community` | Starts SonarQube in a detached container |
| `docker logs sonarqube` | Displays SonarQube container logs |
| `export SONAR_HOST_URL="..."` | Sets the SonarQube server URL |
| `export SONAR_TOKEN="..."` | Sets the SonarQube authentication token |
| `mvn clean verify` | Cleans, builds and verifies the Maven project |
| `mvn clean verify sonar:sonar ...` | Runs Maven verification and submits SonarQube analysis |

## 8. Result

SonarQube was started successfully using Docker and accessed through its web dashboard. I completed the initial administrator password update, generated an authentication token, and configured the SonarQube server URL and token in the terminal.

I then executed the Maven verification and SonarQube analysis command. The build completed successfully, and the project analysis results were made available in the SonarQube dashboard.

