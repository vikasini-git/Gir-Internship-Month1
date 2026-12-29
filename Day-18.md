# Day 18 – Jenkins and CI/CD Automation

## 1. Introduction to Automation in Software Development

Software development involves several repeated activities, such as collecting source code, compiling it, running tests, packaging the application and deploying it to an environment. When these activities are performed manually for every code change, the process can become slow and inconsistent.

**Automation** means using tools and predefined instructions to perform these repeated tasks with minimal manual effort. In software delivery, automation helps teams complete routine tasks in a consistent manner and identify problems earlier.

### Why Do We Need Automation?

Consider a project in which developers frequently update the source code. Without automation, someone may need to manually:

1. Download or pull the latest source code.
2. Build the application.
3. Run the test cases.
4. Package the application.
5. Copy the package to the required server.
6. Deploy and verify the application.

Repeating these steps after every change takes time and can lead to human errors.

Automation is useful because it:

- **Saves time:** Repeated tasks can run automatically.
- **Reduces human error:** The same defined steps are followed for each build.
- **Provides early feedback:** Build and test failures can be identified soon after a code change.
- **Improves consistency:** Applications are built and packaged using a repeatable process.
- **Supports faster releases:** Teams can deliver tested changes more efficiently.
- **Improves collaboration:** Developers and operations teams can work with a shared delivery process.

---

## 2. What is CI/CD?

**CI/CD** represents a set of software development practices used to automate the process of integrating, preparing and releasing application changes.

The two main ideas are:

- **CI – Continuous Integration**
- **CD – Continuous Delivery or Continuous Deployment**

Together, these practices help move code changes from a source repository towards a usable application.

### 2.1 Continuous Integration (CI)

Continuous Integration is a practice in which developers frequently merge their code changes into a shared version-control repository.

Whenever new code is integrated, an automated process can retrieve the latest source code, build the application and run tests. This helps detect issues before they become difficult to resolve.

**Typical CI activities:**

1. A developer makes changes to the source code.
2. The changes are committed and pushed to GitHub.
3. The CI system detects the update and retrieves the code.
4. The application is compiled or built.
5. Automated tests are executed.
6. The build result is reported to the team.

**Example:** If a developer changes a method in a Java application and accidentally introduces a compilation error, the CI process can identify the issue during the build. The team receives feedback before the change progresses further.

### 2.2 Continuous Delivery

Continuous Delivery extends the CI process. After the application has successfully passed the build and test stages, it is packaged and prepared for release. It may also be deployed to a staging or testing environment.

The application remains in a deployable state, but the final production release generally requires an approval or a manual decision.

**Key idea:** The software is always prepared for release, while the production deployment can still be controlled by a person.

### 2.3 Continuous Deployment

Continuous Deployment takes automation one step further. Every change that successfully passes the required pipeline stages is automatically deployed to the production environment.

Unlike Continuous Delivery, it does not wait for a separate manual approval before production deployment.

### Continuous Delivery vs Continuous Deployment

| Aspect | Continuous Delivery | Continuous Deployment |
|---|---|---|
| Build and testing | Automated | Automated |
| Release preparation | Automated | Automated |
| Production deployment | Usually requires approval | Automatically performed |
| Human involvement | May be needed before production | Not normally needed for each successful release |
| Main objective | Keep software ready to release | Automatically release every change that passes the pipeline |

---

## 3. What is Jenkins?

**Jenkins is an open-source automation server used to automate tasks involved in software development and delivery.** It is widely used to implement CI/CD pipelines.

Jenkins can connect with tools such as Git, GitHub, Maven, Docker and testing tools. By using these integrations, Jenkins can coordinate multiple stages of a software delivery process.

For example, Jenkins can be configured to:

- Retrieve source code from a GitHub repository.
- Build a Java application using Maven.
- Execute automated tests.
- Create a deployable package.
- Build a Docker image.
- Push an image to a container registry.
- Deploy an application to a server.

Jenkins does not replace these tools. Instead, it coordinates them by executing the commands and tasks defined in a job or pipeline.

### Why Do We Use Jenkins?

Without a CI/CD automation server, developers or administrators may need to execute build, test and deployment commands manually whenever code changes.

Jenkins provides a central place to define, execute and monitor these activities. It also offers plugins that allow it to integrate with different development and infrastructure tools.

---

## 4. How Jenkins Fits into a CI/CD Pipeline

A Jenkins pipeline represents the sequence of activities that code goes through from the source repository to deployment.

A common workflow is:

```text
Developer
    |
    | Pushes code
    v
GitHub Repository
    |
    | Change notification / SCM check
    v
Jenkins
    |
    v
Source Code Checkout
    |
    v
Build
    |
    v
Test
    |
    v
Package
    |
    v
Release / Deploy
    |
    v
Application Environment
```

### Explanation of the Pipeline Stages

| Stage | What happens? | Example tool or activity |
|---|---|---|
| Source / Checkout | Jenkins retrieves the latest project code. | Git, GitHub |
| Build | Source code is compiled and the application is built. | Maven |
| Test | Automated tests are executed to check application behaviour. | Maven test, JUnit |
| Package | A deployable application artifact is generated. | JAR or WAR |
| Release | The artifact is made available for release or stored in a repository. | Nexus Repository |
| Deploy | The application is delivered to the target environment. | EC2, Docker |

The exact stages depend on the project. A simple pipeline may contain only checkout, build and test stages, while a larger pipeline may include security scans, image creation and deployment.

---

## 5. How Does Jenkins Know That Code Has Changed in GitHub?

Jenkins does not automatically know about every GitHub change unless a mechanism is configured to inform it or check for updates.

There are two commonly used approaches.

### 5.1 Webhooks

A **webhook** is a notification sent by GitHub to Jenkins when a specified event occurs.

For example:

1. A developer modifies the application code.
2. The developer commits and pushes the changes to GitHub.
3. GitHub detects the push event.
4. GitHub sends an HTTP request to the configured Jenkins webhook URL.
5. Jenkins receives the notification and triggers the relevant job or pipeline.
6. Jenkins checks out the updated source code and starts the configured stages.

This approach allows Jenkins to be notified shortly after a push event.

**Important:** A webhook requires the GitHub repository to be configured with the appropriate Jenkins endpoint, and Jenkins must be reachable by GitHub. The required Jenkins integration and job trigger settings must also be configured.

### 5.2 Polling the Source Code Repository

In polling, Jenkins checks the GitHub repository at configured time intervals to find out whether new commits are available.

For example, Jenkins may check the repository every five minutes. If it detects a new change, it can trigger the pipeline.

### Webhook vs Polling

| Aspect | Webhook | Polling |
|---|---|---|
| How it works | GitHub sends a notification to Jenkins. | Jenkins periodically checks GitHub. |
| Trigger | An event such as a push | A scheduled repository check |
| Response | Usually starts soon after notification | Depends on the polling interval |
| Network requirement | GitHub must be able to reach the webhook endpoint | Jenkins must be able to access the repository |
| Efficiency | Avoids repeated checks when no changes occur | May perform checks even when there are no changes |

**In short:** A webhook is like receiving a message that says, “There is a new update.” Polling is like repeatedly checking the repository to see whether an update has arrived.

---

## 6. What is a Jenkinsfile?

A **Jenkinsfile** is a text file that contains the definition of a Jenkins Pipeline. It is usually stored in the root directory of the application's source-code repository.

Instead of configuring every pipeline stage manually through the Jenkins web interface, developers can define the workflow as code in a Jenkinsfile.

This approach is known as **Pipeline as Code**.

### Why Do We Use a Jenkinsfile?

- The pipeline definition can be maintained along with the application source code.
- Changes to the pipeline can be tracked through Git.
- The same pipeline definition can be reused by the team.
- It is easier to review and maintain pipeline changes.
- The workflow can be recreated from the repository.

### Basic Jenkinsfile Structure

The following is a simplified Declarative Pipeline example:

```groovy
pipeline {
    agent any

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/username/project.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
    }
}
```

### Understanding the Main Keywords

| Keyword | Meaning |
|---|---|
| `pipeline` | Defines the complete pipeline. |
| `agent` | Specifies where the pipeline or its stages should run. |
| `stages` | Contains the sequence of pipeline stages. |
| `stage` | Represents one logical phase of the workflow. |
| `steps` | Contains the commands or actions performed in a stage. |
| `sh` | Executes a shell command on a Unix/Linux agent. |

A Jenkinsfile can contain additional sections such as `environment`, `tools`, `parameters`, `post` and `options`, depending on the pipeline requirements.

---

## 7. Jenkins Controller-Agent Architecture

Jenkins can distribute work across multiple machines using a controller-agent architecture.

In older Jenkins terminology, the controller was commonly called the **master**, and the worker machines were called **slaves**. The preferred current terms are **controller** and **agent**.

### 7.1 Jenkins Controller

The controller is the central Jenkins server. It is responsible for managing Jenkins and coordinating pipeline execution.

Its responsibilities include:

- Providing the Jenkins web interface.
- Managing jobs and pipeline configurations.
- Scheduling builds.
- Managing agents and assigning work.
- Storing build information and results.
- Coordinating pipeline execution.

The controller can execute builds itself, but for larger workloads it is generally useful to delegate build execution to agents.

### 7.2 Jenkins Agent

An agent is a machine connected to the Jenkins controller that executes assigned build tasks.

An agent can be a separate virtual machine, physical machine or another supported execution environment.

Its responsibilities include:

- Receiving assigned tasks from the controller.
- Checking out source code when instructed.
- Running build and test commands.
- Executing tools such as Maven, Java and Docker, when configured.
- Sending execution results and status information back to the controller.

### 7.3 Why Do We Need Agents?

Suppose several developers trigger pipelines at the same time. If all tasks run on one machine, that machine may become overloaded.

Agents allow Jenkins to distribute workloads across multiple machines. Different agents can also be configured with different operating systems, tools or environments.

For example:

| Machine | Possible responsibility |
|---|---|
| Jenkins Controller | Manage jobs and schedule pipeline execution |
| Agent 1 | Build Java applications using Maven |
| Agent 2 | Build and test applications using Docker |
| Agent 3 | Execute tests in a different environment |

The controller coordinates the work, while the agents perform the assigned tasks.

---

## 8. Understanding Jenkins Architecture Through a Train Analogy

A train is made up of an engine and several compartments. Each compartment has a specific purpose, and the compartments are connected to form one complete train.

A Jenkins CI/CD pipeline can be understood in a similar way.

### 8.1 Train Components and Their Jenkins Equivalents

| Train component | Jenkins equivalent | Explanation |
|---|---|---|
| Engine | Jenkins Controller | Coordinates the train and controls its movement, just as the controller manages and schedules pipeline work. |
| Compartments | Pipeline stages | Each compartment represents a stage such as checkout, build, test or deployment. |
| Passengers or luggage | Source code and build artifacts | These are the items that move through the delivery process. |
| Railway track | Pipeline workflow | Defines the route and order in which the stages are executed. |
| Different trains or attached coaches | Jenkins Agents | Separate worker machines can perform assigned tasks. |
| Ticket or travel instruction | Jenkinsfile | Defines the journey's stages and instructions. |
| Station signal | Build or test result | Determines whether the workflow can proceed or needs attention. |
| Final destination | Deployment environment | The application reaches the environment where it is intended to run. |

### 8.2 How the Analogy Works

Imagine that we have to prepare a train for a journey. We need to attach the required compartments in the correct order. Each compartment has a purpose, and the train cannot complete its planned journey if an important part of the process fails.

Similarly, in Jenkins, we define the stages required for an application.


<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/dcef34eb-86e7-429c-bcd1-e019a4b7e60d" />

**The important point is that the stages must be defined and connected in the correct order.** The Jenkinsfile acts as the journey plan, while the controller coordinates execution.

If the build compartment fails, the pipeline may stop before reaching the testing or deployment stages. This is similar to a train being stopped when an issue is detected before it can continue safely.

### 8.3 How Do We Add Compartments in Jenkins?

In a Jenkinsfile, each compartment is represented by a `stage`.

For example:

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Retrieving source code'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing the application'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the application'
            }
        }
    }
}
```

Here:

- `Checkout` is the first compartment.
- `Build` is the second compartment.
- `Test` is the third compartment.
- `Deploy` is the final compartment.
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/4159b940-8ce8-4a1e-a953-7309045c3a3c" />

Jenkins executes these stages in the order defined in the pipeline. In a real project, the `echo` statements would be replaced with actual commands such as Git checkout, Maven build, automated tests and deployment commands.

**Note:** A pipeline stage and a Jenkins agent are not the same thing. A stage is a logical part of the workflow, whereas an agent is the machine or execution environment where the work runs.

---

## 9. End-to-End Working of Jenkins

The following sequence summarises how Jenkins can automate a typical application delivery process:

1. A developer writes or modifies application code.
2. The developer commits and pushes the changes to GitHub.
3. A webhook notifies Jenkins, or Jenkins detects the update through polling.
4. The Jenkins controller identifies the pipeline that needs to run.
5. The controller schedules the work on an available agent.
6. The agent checks out the source code from GitHub.
7. The pipeline executes the build and testing stages.
8. If the required stages succeed, the application is packaged.
9. The pipeline proceeds with release or deployment activities, according to its configuration.
10. Jenkins records the result and displays the pipeline status.

---

## 10. Key Jenkins Terminology

| Term | Description |
|---|---|
| Job | A task or project configured in Jenkins. |
| Pipeline | An automated sequence of stages used to build, test and deliver an application. |
| Jenkinsfile | A file containing the pipeline definition as code. |
| Controller | The central Jenkins server that manages and schedules work. |
| Agent | A machine or execution environment that performs assigned pipeline tasks. |
| Node | A machine or execution environment that participates in Jenkins execution. |
| Executor | A slot that allows a node to run a build or task. |
| Workspace | The directory where Jenkins checks out code and executes a job. |
| Plugin | An extension that adds features or integrations to Jenkins. |
| Build | One execution of a job or pipeline. |
| Trigger | An event or condition that starts a job or pipeline. |

---
