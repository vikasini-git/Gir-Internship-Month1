
# Day-08 - Spring Boot Application Deployment on EC2 

**Contents:** [Deployment overview](#1-deployment-overview) · [Prepare the EC2 instance](#2-prepare-the-ec2-instance) · [Clone and build with Maven](#3-clone-and-build-with-maven) · [Run and access the app](#4-run-and-access-the-application) 
Task.

---

## 1. Deployment Overview

On Day-08, I deployed a **Spring Boot** web application on an **Amazon EC2** virtual server. Instead of running the app only on my local computer, hosting it on EC2 makes it accessible over the internet using the instance's Public IP address.

### Workflow followed

1. Push/host the Spring Boot code in a **GitHub Repository**
2. **Clone** the project on the EC2 instance
3. Build the project using `mvn clean package`
4. Confirm the **JAR file** is generated inside the `target/` folder
5. Run the app using `java -jar application.jar`
6. **Access** the application in a browser through the **EC2 Public IP**

### Important terms used

| Term | Meaning |
|---|---|
| EC2 Instance | A virtual server running in AWS Cloud |
| Security Group | A virtual firewall controlling which ports (like `22` and `8080`) are open |
| GitHub Repository | Where the Spring Boot source code is stored |
| Maven (`mvn`) | Build tool used to download dependencies and package the app into a JAR |
| JAR file | A single executable archive (`.jar`) containing the compiled Spring Boot app |
| Public IPv4 Address | The public address used to open the app in a web browser |

---

## 2. Prepare the EC2 Instance

### Step 1 — Launch EC2 and open port 8080

1. Open the AWS Management Console and go to **EC2**.
2. Launch an Ubuntu instance 
3. In the **Security Group** inbound rules, make sure these ports are allowed:
   - **SSH (`22`)** — to connect to the server
   - **Custom TCP (`8081`)** — source `0.0.0.0/0` so the Spring Boot app can be accessed from a browser

<img width="1917" height="947" alt="image" src="https://github.com/user-attachments/assets/7586ec98-b70e-4e6d-8222-1e2ac1573a40" />


### Step 2 — Connect to EC2

1. Select the running instance and click **Connect**.
2. Connect using **EC2 Instance Connect** or SSH from the terminal.

<img width="1827" height="852" alt="image" src="https://github.com/user-attachments/assets/7dd31061-32fb-4a4b-b3b7-9934cc5a1834" />


### Step 3 — Install Java, Git, and Maven

After connecting, I updated the system packages and installed Java (JDK), Git, and Maven.

```

On **Ubuntu**:
```bash
sudo apt update -y
sudo apt install openjdk-17-jdk git maven -y
```

To verify everything installed properly:
```bash
java -version 
mvn -version
```

<img width="1581" height="790" alt="image" src="https://github.com/user-attachments/assets/651bd88f-9da9-4203-9e9c-d4ed4a4ddff5" />

<img width="1436" height="340" alt="image" src="https://github.com/user-attachments/assets/9a849127-0108-4338-af2a-9f368ce18ce3" />



---

## 3. Clone and Build with Maven

### Step 1 — GitHub Repository

I made sure the Spring Boot project was pushed to GitHub and copied the repository HTTPS URL.

<img width="1892" height="907" alt="image" src="https://github.com/user-attachments/assets/13d6bd13-6006-4a64-8456-ea0e60cdec72" />


### Step 2 — Clone the project on EC2

Using Git, I cloned the repository onto the EC2 instance and moved into the project folder:
I have already cloned So, that is why it is displaying the message that 'workshop_app' already exists 

```bash
git clone <your-github-repo-url>
cd <your-project-folder>
ls
```
<img width="1451" height="261" alt="image" src="https://github.com/user-attachments/assets/d3949be7-33f2-45a6-b387-3bd1ec9a9369" />


### Step 3 — Build with `mvn clean package`

Next, I ran Maven to clean old builds, download dependencies, and package the project into a JAR file:

```bash
mvn clean package
```
<img width="1917" height="838" alt="image" src="https://github.com/user-attachments/assets/c53081df-8120-4cbc-af76-25622359dc43" />

<img width="1917" height="572" alt="image" src="https://github.com/user-attachments/assets/04ba4c04-3210-49a2-826b-f4524d7f170a" />



### Step 4 — Verify the JAR file generated

Once the build finished with `BUILD SUCCESS`, I checked the `target/` folder to confirm the executable JAR file was created:

```bash
ls target/
```
<img width="1897" height="187" alt="image" src="https://github.com/user-attachments/assets/652aaa38-7d51-4508-8f01-c052ca744f2b" />


---

## 4. Run and Access the Application

### Step 1 — Run using `java -jar`

I started the Spring Boot application using the generated JAR file 

```bash
 java -jar target/workshop-app.jar
```

The terminal showed the Spring Boot banner and confirmed that Tomcat started on port `8081`.

<img width="1897" height="922" alt="image" src="https://github.com/user-attachments/assets/01604c49-4cc7-46c5-af20-a49d1e4d5a11" />


> **Note:** Running with `java -jar` keeps the app attached to the terminal session. If the terminal is closed, the app stops. To keep it running in the background, you can use:
> ```bash
> nohup java -jar target/application.jar > app.log 2>&1 &
> ```

### Step 2 — Access through EC2 Public IP

1. Go back to the **EC2 Console** and copy the instance's **Public IPv4 address**.
2. Open a web browser and visit:
   ```text
   http://<EC2-Public-IP>:8081
   ```
3. Confirm the Spring Boot application loads properly.
4. <img width="1607" height="662" alt="image" src="https://github.com/user-attachments/assets/5f2020cf-cb35-4bfb-a116-21e32d0f31ff" />
5. <img width="1907" height="981" alt="image" src="https://github.com/user-attachments/assets/8f388018-89a6-4164-8256-c56df57156c9" />


**Result:** The Spring Boot application was cloned from GitHub onto an EC2 instance, built into a JAR file using Maven (`mvn clean package`), started with `java -jar`, and successfully accessed in a browser using the EC2 Public IP address on port `8081`.

**Task:**
Accessed the existing Course Registration Portal project from GitHub.

Explored the project structure to identify the frontend HTML file.

Located the index.html file responsible for displaying the portal interface.

Modified the HTML code to add my name and Internship-ID below the main heading.

Preserved the existing course registration form and other application functionality.

Saved the updated HTML file.

Prepared the application for rebuilding using Maven.

1. Go to the identified frontend file
2. If your file is located elsewhere, use its actual project path.
<img width="1160" height="31" alt="image" src="https://github.com/user-attachments/assets/0ee14d61-d942-4ee2-8a32-097376195207" />
2.Edit or Add the details
Add below the Course Registration Portal heading:
<img width="1923" height="1025" alt="image" src="https://github.com/user-attachments/assets/81be03bf-8897-43d5-b31e-b5808949d784" />
3. Build using Maven
 <img width="1885" height="761" alt="image" src="https://github.com/user-attachments/assets/e549b661-877c-4742-a952-1d31f02797f8" />
 <img width="1406" height="222" alt="image" src="https://github.com/user-attachments/assets/3879e8c6-544c-40c8-9fd3-ffd8f5bf9532" />
4. Start the updated application
Find the generated JAR:
<img width="886" height="136" alt="image" src="https://github.com/user-attachments/assets/258e1eea-d381-4ac1-9292-0c0fdc698ae0" />
   <img width="1060" height="112" alt="image" src="https://github.com/user-attachments/assets/4e058782-7a36-423b-a398-49d492e63c0e" />
   5. Access the updated portal
       <img width="1917" height="971" alt="image" src="https://github.com/user-attachments/assets/736c9084-afe6-4a72-8948-d0532e1a1a49" />





---
