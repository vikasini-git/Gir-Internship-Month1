# Apache Maven – Build Lifecycle and Java Application Deployment on AWS EC2


## 1. Introduction to Apache Maven

Apache Maven is a build automation and project management tool widely used for Java projects. Instead of manually downloading library JAR files, compiling code, running tests, and packaging the application every time a change is made, Maven handles these steps through a standard structure and a single configuration file.

### Why Maven is used in Java projects
In a Java project, code usually depends on multiple external libraries (for example, Spring Boot starters, database drivers, or testing frameworks). Managing these libraries manually becomes messy very quickly. Maven keeps projects consistent by defining a standard folder layout (such as `src/main/java` for source code and `src/test/java` for tests) and automating the repetitive parts of building software.

### How Maven manages dependencies
Maven downloads required libraries from a central repository (Maven Central) and stores them in a local cache on the machine. If a library itself needs other libraries to work (known as *transitive dependencies*), Maven fetches those automatically as well. This ensures that anyone who clones the repository and runs Maven gets the exact same set of dependencies.

### What build automation means
Build automation is the process of scripting or automating the tasks required to turn source code into a runnable application. This includes compiling `.java` files into bytecode, running automated tests, checking configurations, and bundling everything into a deployable artifact like a `.jar` or `.war` file.

### The `pom.xml` file and its importance
Every Maven project has a `pom.xml` file at its root directory. **POM** stands for *Project Object Model*. It acts as the blueprint for the project and contains:
- Project metadata (`groupId`, `artifactId`, `version`).
- The list of **dependencies** the project needs.
- **Plugins** and build configurations (such as the Java version and the Spring Boot Maven plugin).

Without `pom.xml`, Maven does not know what the project is or how to build it.

### How Maven helps compile, test, and package Java applications
Once the `pom.xml` is configured, a single terminal command tells Maven to compile the source code, execute unit tests, and bundle the compiled code along with its dependencies into an executable JAR file—ready to run on a server like AWS EC2.

---

## 2. Apache Maven Build Lifecycle

Maven follows a well-defined **build lifecycle** made up of sequential phases. The key thing to understand is that the phases are connected: when you run a specific phase, Maven automatically executes **all the previous phases in order** before running the one you asked for.
<img width="501" height="501" alt="image" src="https://github.com/user-attachments/assets/b6b168f1-1b5e-448e-b3c1-722e1961f082" />


| Lifecycle Phase | Purpose | What happens during execution |
| :--- | :--- | :--- |
| **1. Validate** | Check project integrity | Verifies that the project structure is correct, `pom.xml` is valid, and all required information is present. |
| **2. Compile** | Translate source code | Compiles the Java source files (`src/main/java`) into bytecode inside the `target/classes` directory. |
| **3. Test** | Run unit tests | Executes automated unit tests located in `src/test/java` using the compiled code. The build stops if tests fail (unless skipped). |
| **4. Package** | Bundle the application | Takes the compiled code and packages it into a distributable format, such as a `.jar` or `.war` file, inside the `target/` folder. |
| **5. Verify** | Check quality criteria | Runs any integration tests or checks to verify that the packaged artifact meets quality standards. |
| **6. Install** | Share locally | Copies the packaged `.jar` file into the local Maven repository on the current machine (usually `~/.m2/repository`) so other local projects can use it as a dependency. |
| **7. Deploy** | Share remotely | Uploads the final artifact to a remote repository (such as Nexus, Artifactory, or Maven Central) so other developers and servers can access it. |

### `mvn clean package` vs. `mvn clean install`

Both commands start with `clean`, which deletes the previous `target/` directory so the build starts fresh without leftover files from earlier runs.

```bash
mvn clean package
```
- Deletes the old `target/` folder.
- Runs `validate` → `compile` → `test` → `package`.
- Generates the final `.jar` file inside the project's `target/` directory.
- This is typically all you need when deploying a standalone Spring Boot application to an EC2 server.

```bash
mvn clean install
```
- Does everything `mvn clean package` does, and also runs `verify` and `install`.
- Copies the generated `.jar` file into the local `.m2` repository on the machine.

**Difference between `package` and `install`:**  
`package` only creates the `.jar` file inside the project's `target/` folder. `install` goes a step further by placing a copy of that `.jar` into the machine's local Maven repository so other Maven projects on the same machine can reference it as a dependency.

### Role of the `target` directory and generated JAR file
- **`target/` directory:** This is Maven's output folder. Everything Maven generates during the build—compiled `.class` files, test reports, temporary build data, and the final package—lives here.
- **Generated JAR file:** For a Spring Boot application, Maven (with the Spring Boot plugin) packages the compiled code, resources, dependencies, and an embedded web server (like Tomcat) into a single executable `.jar` file (sometimes called a *fat JAR* or *uber JAR*). This lets you run the application using a simple `java -jar` command without installing a separate application server.

---
# Apache Maven Build Lifecycle

The Maven Build Lifecycle is a sequence of phases used to build and manage a Java application. Each phase performs a specific task, starting from checking the project configuration to packaging and installing the application.

Maven follows a predefined order. When a particular phase is executed, all the preceding phases in that lifecycle are executed automatically.

## 1. Validate

```bash
mvn validate
```
<img width="1887" height="469" alt="image" src="https://github.com/user-attachments/assets/fb73cc12-33ee-4fb1-8e9e-81c867f1d009" />

Checks whether the project is correctly structured and whether the required information in the `pom.xml` file is available.

**Purpose:** To verify that the project is ready for the build process.

## 2. Compile

```bash
mvn compile
```
<img width="1796" height="697" alt="image" src="https://github.com/user-attachments/assets/e3642082-2cf3-4f6e-b7c4-b0b3b082419c" />

Compiles the Java source code present in the `src/main/java` directory into `.class` files.

**Purpose:** To convert Java source files into executable bytecode.

## 3. Test

```bash
mvn test
```
<img width="1702" height="570" alt="image" src="https://github.com/user-attachments/assets/fcbdf921-7a75-4be6-b7a2-4b0b1db52dc4" />

Runs the unit tests available in the project using the configured testing framework.

**Purpose:** To check whether the application components are working as expected.

## 4. Package

```bash
mvn package
```
<img width="1497" height="320" alt="image" src="https://github.com/user-attachments/assets/33f9bbef-df7f-4969-a4da-d94b1d2f932d" />

Packages the compiled code and resources into a distributable format, such as a JAR or WAR file.

The generated file is usually stored inside the `target` directory.

**Purpose:** To create a packaged application that can be executed or deployed.

## 5. Verify

```bash
mvn verify
```
<img width="1637" height="305" alt="image" src="https://github.com/user-attachments/assets/898aaf00-ec61-4924-b73d-894a60da9901" />

Performs additional checks to ensure that the packaged application meets the required quality and verification criteria.

**Purpose:** To verify the quality and correctness of the application package.

## 6. Install

```bash
mvn install
```
<img width="1450" height="367" alt="image" src="https://github.com/user-attachments/assets/53152397-6945-466f-bcc1-0d6698e8eb45" />

Installs the generated package into the local Maven repository, usually located at:

```text
~/.m2/repository
```

This allows other Maven projects on the same system to use the generated artifact as a dependency.

**Purpose:** To make the packaged application available for other local projects.

## 7. Deploy

```bash
mvn deploy
```

Copies the final packaged artifact to a remote Maven repository configured in the project.

**Purpose:** To make the application artifact available to other developers or projects through a shared repository.

---


## 3. Practical Implementation – Connecting to AWS EC2

For this exercise, I deployed a Java Spring Boot application directly on an Ubuntu AWS EC2 instance using Apache Maven, without using Docker.

### Step 1: Connect to the EC2 instance

To access the remote Ubuntu server from my local terminal, I used SSH (Secure Shell):

```bash
ssh -i "ice-water.pem" ubuntu@YOUR_EC2_PUBLIC_IP
```

- **`-i "ice-water.pem"`:** Specifies the private key file used to authenticate with the EC2 instance. AWS requires this key pair instead of a standard password for SSH access.
- **`ubuntu`:** The default username for Ubuntu AMIs on AWS EC2.
- **`YOUR_EC2_PUBLIC_IP`:** The public IPv4 address assigned to the EC2 instance so the terminal knows which server to connect to over the internet.

<img width="1827" height="852" alt="Screenshot 2026-12-23 173945" src="https://github.com/user-attachments/assets/17c1c543-3d4a-4834-a310-095483d4d3c2" />


### Step 2: Navigate to the project directory

After logging into the EC2 instance, I moved into the cloned GitHub project folder:

```bash
cd workshop_app
```
<img width="1447" height="261" alt="Screenshot 2026-12-23 174630" src="https://github.com/user-attachments/assets/6661c11b-26bc-4014-a1e6-1a6a5ab46a80" />


This changes the current working directory into the application repository so that subsequent commands run inside the project root.

### Step 3: Check the project files

To confirm I was in the right directory and verify the project layout, I listed the files:

```bash
ls
```
<img width="1260" height="132" alt="image" src="https://github.com/user-attachments/assets/0f483dca-d0e0-40f3-b4ce-959e289fc3b0" />


Seeing `pom.xml` alongside folders like `src/` confirms that this is the root directory of the Maven project. Maven must be run from this directory so it can read `pom.xml`.

### Step 4: Build the application using Maven

Next, I built and packaged the Spring Boot application using Maven:

```bash
mvn clean package
```

During execution, Maven removes any previous `target/` folder, downloads required dependencies if they are not already cached, compiles the Java source code, runs the tests, and packages everything into an executable JAR file.

<img width="1137" height="402" alt="image" src="https://github.com/user-attachments/assets/f503c9e1-cf64-41fc-b6fb-76963f5c8561" />

<img width="1342" height="312" alt="image" src="https://github.com/user-attachments/assets/f3dc37f3-2459-4a41-9423-91507aec196f" />

### Step 5: Check the generated JAR file

Once the build finished, I checked the contents of the `target/` directory to confirm the JAR file was created and to note its exact filename:

```bash
ls target/
```

This `.jar` file is what actually runs the Spring Boot application. Without packaging the project into this JAR, the embedded server and compiled code would not be bundled for execution.
<img width="1616" height="196" alt="image" src="https://github.com/user-attachments/assets/056f4137-3a30-4272-b3c6-0dcc08b144dd" />


### Step 6: Run the Java application

To start the application and verify it works on the EC2 instance, I executed the generated JAR file:

```bash
java -jar target/workshop-app.jar

```

This launches the JVM, starts the embedded Tomcat web server, and binds the Spring Boot application to its configured port (commonly `8080`). Startup success can be confirmed by watching the terminal logs for the Spring Boot banner and a message indicating that the application has started on the configured port.

<img width="1897" height="917" alt="image" src="https://github.com/user-attachments/assets/9827cfda-e27e-4397-82d6-e89b21560752" />

---

## 4. Running the Application in the Background

Running `java -jar ...` directly in the terminal ties the application process to the current SSH session. If I close the terminal, lose internet connectivity, or disconnect from SSH, the server sends a hangup signal (`SIGHUP`) and stops the application.

To keep the application running even after disconnecting, I used the `nohup` command:

```bash
nohup java -jar target/YOUR-APPLICATION.jar > app.log 2>&1 &
```

Here is what each part of the command does:
- **`nohup`:** Stands for *no hangup*. It tells Linux to ignore the hangup signal so the process keeps running after the terminal session closes.
- **`java -jar`:** Executes the packaged Spring Boot JAR file.
- **`> app.log`:** Redirects standard output (`stdout`, such as startup logs) into a file named `app.log` instead of printing it to the terminal.
- **`2>&1`:** Redirects standard error (`stderr`, file descriptor `2`) to the same place as standard output (`stdout`, file descriptor `1`). This ensures both normal logs and error messages end up in `app.log`.
- **`&`:** Runs the entire command in the background, giving me control of the terminal prompt immediately.

With this command, I can safely close my SSH session while the Spring Boot application stays up and running on the EC2 instance.

<img width="1347" height="68" alt="image" src="https://github.com/user-attachments/assets/90c027df-d469-4789-8dc6-6247ec6bad4b" />



---

## 5. Managing and Monitoring Running Processes

Once the application is running in the background, Linux provides simple commands to check its status and stop it when needed.

### Background jobs

```bash
jobs
```

The `jobs` command displays background jobs that were started within the **current shell session**. It is useful right after launching a background command, though if you log out and log back in via a new SSH session, `jobs` will not list processes started in the previous session.
<img width="1241" height="145" alt="image" src="https://github.com/user-attachments/assets/4599bc54-c3d2-42e9-81f6-2cc14d3e52c7" />


### Process identification

To view currently running processes across the entire system, I used:

```bash
ps aux
```
<img width="1218" height="380" alt="image" src="https://github.com/user-attachments/assets/7097735b-caca-4ee4-9195-4a38d3e9c1e3" />

Because `ps aux` lists every process on the server, the output is long. To filter specifically for the Java application, I piped the output into `grep`:

```bash
ps aux | grep java
```

This shows the running Java process along with details such as the user running it, CPU/memory usage, the **Process ID (PID)**, and the full command used to start it.

<img width="1330" height="117" alt="image" src="https://github.com/user-attachments/assets/99294119-5b76-407b-b1ba-a1188e5893d0" />

### Stopping the application

To stop the background Spring Boot application:
1. Run `ps aux | grep java` and note the **PID** (the number in the second column) for the running `YOUR-APPLICATION.jar` process.
2. Run the `kill` command with that actual PID:

```bash
kill PID
```

*(Replace `PID` with the actual process ID number shown in `ps aux | grep java`.)*

To verify that the application has stopped, run `ps aux | grep java` again. The `java -jar` process should no longer appear in the list (only the `grep java` command itself may show up).

<img width="1422" height="320" alt="image" src="https://github.com/user-attachments/assets/c7ea7034-b54c-495f-9108-ab78c4d738ff" />


---

## 6. Application Access and Verification

Once the Spring Boot application is running on the EC2 instance, it can be accessed through a web browser using:

```text
http://YOUR_EC2_PUBLIC_IP:8081
```
<img width="1917" height="881" alt="image" src="https://github.com/user-attachments/assets/3b205c7f-9138-440a-acac-bf31feb78fec" />

For the browser to reach the application, three things must be in place:
1. **The application must be running** on the EC2 instance.
2. **The EC2 Security Group must allow inbound traffic** on port `8081` (Custom TCP rule for port `8080`).
3. **The application must be listening on the proper network interface** (by default, Spring Boot's embedded Tomcat listens on all interfaces, `0.0.0.0:8081`).

### Verification
- **Browser access:** Open `http://YOUR_EC2_PUBLIC_IP:8080` in a browser and confirm the expected page or API response loads.
- **Terminal logs:** Since output was redirected to `app.log`, I can inspect startup logs or errors on the server (for example, by viewing `app.log` with `cat app.log` or `tail -f app.log`).
<img width="1887" height="487" alt="image" src="https://github.com/user-attachments/assets/bcbc2086-6ee4-4628-8e7e-4b7fb78c520b" />

---

