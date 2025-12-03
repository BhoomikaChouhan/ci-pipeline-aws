# AWS Cloud-Native CI Pipeline for Java Application

![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen)
![AWS](https://img.shields.io/badge/Cloud-AWS-orange)
![CodeBuild](https://img.shields.io/badge/Service-CodeBuild-yellow)
![SonarCloud](https://img.shields.io/badge/Quality-SonarCloud-orange)
![Bitbucket](https://img.shields.io/badge/SCM-Bitbucket-blue)

## 📖 About the Project

This project demonstrates a fully automated **Continuous Integration (CI) pipeline** built entirely on **AWS Cloud Services**. 

Unlike traditional CI setups that require managing servers (like Jenkins Master/Slave, self-hosted Nexus, or SonarQube servers), this project leverages **Serverless and Managed Services** to reduce operational overhead. This ensures that developers focus on code rather than patching or maintaining build servers.

## 📖 Architecture Design

The pipeline moves away from manual server management to a fully managed flow:

<img width="1366" height="716" alt="ci" src="https://github.com/user-attachments/assets/ebd86271-f7d7-470a-89e1-a69bc83d204a" />



**Workflow Overview:**
1.  **Source:** Developers commit code to **Bitbucket**.
2.  **Orchestration:** **AWS CodePipeline** automatically triggers the workflow.
3.  **Dependency Management:** Maven downloads secure dependencies from **AWS CodeArtifact** (Private Maven Repo).
4.  **Code Analysis:** **AWS CodeBuild** runs a job to scan code using **SonarCloud**.
5.  **Build & Artifact:** If Quality Gates pass, a second CodeBuild job compiles the code and uploads the artifact to **AWS S3**.
6.  **Notification:** **AWS SNS** sends email notifications regarding build status.

## 🛠️ Tech Stack & AWS Services

| Service/Tool | Purpose |
| :--- | :--- |
| **Bitbucket** | Source Code Management (SCM) |
| **AWS CodePipeline** | CI/CD Orchestrator (Ties everything together) |
| **AWS CodeBuild** | Managed Build Service (Compiles Java code & runs tests) |
| **AWS CodeArtifact** | Managed Artifact Repository (Stores Maven Dependencies) |
| **SonarCloud** | Static Application Security Testing (SAST) & Quality Gates |
| **AWS S3** | Object Storage (Stores final Build Artifacts like .war/.jar) |
| **AWS Systems Manager** | Parameter Store (Securely stores SonarCloud credentials) |
| **AWS SNS** | Simple Notification Service (Email alerts) |
| **Java & Maven** | Application Runtime and Build Tool |

## ⚙️ Pipeline Stages & Logic

### Stage 1: Source
* The pipeline is triggered automatically via a webhook whenever a commit is pushed to the **Bitbucket** repository.

### Stage 2: Code Analysis (SonarCloud)
* **Service:** AWS CodeBuild.
* **Action:**
    * Fetches code and retrieves SonarCloud credentials from **AWS Parameter Store**.
    * Downloads Maven dependencies from **AWS CodeArtifact**.
    * Runs `mvn sonar:sonar` to analyze code for bugs, vulnerabilities, and code smells.
    * **Quality Gate:** If the SonarCloud Quality Gate fails (e.g., Code Coverage < 80%), the pipeline **fails immediately** and stops.

### Stage 3: Build & Package
* **Service:** AWS CodeBuild.
* **Action:**
    * Executes `mvn clean install`.
    * Generates the build artifact (JAR/WAR).
    * Uploads the final artifact to a specific bucket in **AWS S3** for versioning and storage.

### Stage 4: Notification
* **Service:** AWS SNS.
* **Action:** Sends an email notification to the development team regarding the success or failure of the pipeline.

## 🔧 Configuration Details

### `buildspec.yml`
This project uses multiple `buildspec` files for different phases:
* `buildspec-sonar.yml`: Defines commands for SonarCloud analysis.
* `buildspec-build.yml`: Defines commands for building and packaging the application.

### Maven `settings.xml`
Configured to point to **AWS CodeArtifact** instead of the public Maven Central, ensuring the project uses approved and secure dependencies.

## 📋 Prerequisites

To replicate this project, you need:
1.  **AWS Account** with permissions for CodePipeline, CodeBuild, S3, SNS, and IAM.
2.  **Bitbucket Account** with a repository setup.
3.  **SonarCloud Account** (connected to the repository).
4.  **AWS CLI** installed locally for initial configuration.

## 📝 Usage

1.  Clone the repository.
2.  Set up the **AWS CodeArtifact** domain and repository.
3.  Store SonarCloud tokens in **AWS Systems Manager Parameter Store**.
4.  Create the **AWS CodePipeline** via the AWS Console or Terraform.
5.  Push a change to Bitbucket to witness the automated flow.

# Versions
#
- JDK 18 or later
- Maven 3.9 or later
- MySQL 8 or later

# Multitier Java App Technologies 
- Spring MVC
- Spring Security
- Spring Data JPA
- Maven
- JSP
- MySQL


---
*Created by [Bhoomika Chouhan](https://github.com/BhoomikaChouhan)*






