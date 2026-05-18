# Spring PetClinic – CI/CD Pipeline with Jenkins, SonarQube, Nexus & Tomcat

A complete DevOps pipeline for the [Spring PetClinic](https://github.com/sangeethaSam17/spring-framework-petclinic) application, automating build, code quality analysis, artifact management, and deployment to Apache Tomcat on AWS EC2.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Infrastructure Setup (AWS EC2)](#infrastructure-setup-aws-ec2)
- [Prerequisites](#prerequisites)
- [Tool Configuration](#tool-configuration)
  - [Jenkins Setup](#jenkins-setup)
  - [SonarQube Setup](#sonarqube-setup)
  - [Nexus Repository Setup](#nexus-repository-setup)
  - [Tomcat Setup](#tomcat-setup)
- [Jenkins Pipeline](#jenkins-pipeline)
  - [Pipeline Stages](#pipeline-stages)
  - [Full Jenkinsfile](#full-jenkinsfile)
- [Running the Pipeline](#running-the-pipeline)
- [Accessing the Application](#accessing-the-application)
- [Screenshots](#screenshots)

---

## Project Overview

This project demonstrates a full CI/CD pipeline for the **Spring PetClinic** application — a sample Spring Boot web application for managing a pet clinic. The pipeline automates:

1. Source code checkout from GitHub
2. Maven build and packaging
3. Static code analysis via SonarQube
4. Artifact upload to Nexus Repository
5. Deployment to Apache Tomcat via SSH

---

## Architecture

```
GitHub Repository
       │
       ▼
  Jenkins (CI/CD)
       │
       ├──► SonarQube   (Code Quality Scan)
       │
       ├──► Nexus       (Artifact Storage)
       │
       └──► Tomcat      (Deployment Server)
```

All components are hosted on separate **AWS EC2 instances** in the `ap-south-1` (Mumbai) region.

---

## Infrastructure Setup (AWS EC2)

Four EC2 instances are used, all of type **c7i.flex.large** running in `ap-south-1b`:

| Instance Name | Purpose                     | Instance Type   |
|---------------|-----------------------------|-----------------|
| JENKINS       | CI/CD Orchestration         | c7i.flex.large  |
| SONARQUBE     | Static Code Analysis        | c7i.flex.large  |
| NEXUS         | Artifact Repository Manager | c7i.flex.large  |
| tomcat        | Application Deployment      | c7i.flex.large  |
<img width="3839" height="2022" alt="Screenshot 2026-05-18 223016" src="https://github.com/user-attachments/assets/302a936e-3798-4ce7-867a-daaeb7f6e0d4" />

### Launching EC2 Instances

1. Log in to the **AWS Management Console** → navigate to **EC2 → Instances**.
2. Click **Launch instances**.
3. Choose **Ubuntu Server 22.04 LTS** as the AMI.
4. Select instance type `c7i.flex.large`.
5. Configure Security Groups to open the required ports:

| Instance   | Port(s) to Open          |
|------------|--------------------------|
| Jenkins    | 22, 8080                 |
| SonarQube  | 22, 9000                 |
| Nexus      | 22, 8081                 |
| Tomcat     | 22, 8080                 |

6. Create or select an existing **Key Pair** (.pem) for SSH access.
7. Launch all four instances.

---

## Prerequisites

Install the following on the **Jenkins EC2 instance**:

```bash
# Update packages
sudo apt update && sudo apt upgrade -y

# Install Java (JDK 17)
sudo apt install openjdk-17-jdk -y
java -version

# Install Maven
sudo apt install maven -y
mvn -version

# Install Git
sudo apt install git -y
git --version
```

---

## Tool Configuration

### Jenkins Setup

```bash
# Add Jenkins repository and install
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install jenkins -y
sudo systemctl start jenkins
sudo systemctl enable jenkins
```

Access Jenkins at: `http://<JENKINS_PUBLIC_IP>:8080`

**Jenkins Plugins to Install** (Manage Jenkins → Plugins):
- Git Plugin
- Maven Integration Plugin
- SonarQube Scanner Plugin
- Nexus Artifact Uploader Plugin
- SSH Agent Plugin
- Pipeline Plugin

**Jenkins Credentials to Configure** (Manage Jenkins → Credentials):

| ID        | Type                     | Description                     |
|-----------|--------------------------|---------------------------------|
| `sonarkey`| Secret Text              | SonarQube authentication token  |
| `nexus`   | Username with password   | Nexus Repository credentials    |
| `tomcat`  | SSH Username with key    | SSH private key for Tomcat EC2  |

---

### SonarQube Setup

```bash
# On the SonarQube EC2 instance
sudo apt update
sudo apt install openjdk-17-jdk -y

# Download and extract SonarQube
wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-10.4.1.88267.zip
sudo apt install unzip -y
unzip sonarqube-10.4.1.88267.zip
sudo mv sonarqube-10.4.1.88267 /opt/sonarqube

# Create a dedicated user
sudo adduser --system --no-create-home --group --disabled-login sonarqube
sudo chown -R sonarqube:sonarqube /opt/sonarqube

# Start SonarQube
sudo -u sonarqube /opt/sonarqube/bin/linux-x86-64/sonar.sh start
```

Access SonarQube at: `http://<SONARQUBE_PUBLIC_IP>:9000`

**Generate a token** in SonarQube:
1. Log in → My Account → Security → Generate Token.
2. Copy the token and add it to Jenkins credentials with ID `sonarkey`.

**Configure SonarQube in Jenkins**:
- Manage Jenkins → Configure System → SonarQube servers
- Name: `sonarkey`
- Server URL: `http://<SONARQUBE_PUBLIC_IP>:9000`
- Token: Select the `sonarkey` credential

---

### Nexus Repository Setup

```bash
# On the Nexus EC2 instance
sudo apt update
sudo apt install openjdk-17-jdk -y

# Download Nexus
wget https://download.sonatype.com/nexus/3/nexus-3.68.0-04-unix.tar.gz
tar -xvzf nexus-3.68.0-04-unix.tar.gz
sudo mv nexus-3.68.0-04 /opt/nexus
sudo mv sonatype-work /opt/sonatype-work

# Create a dedicated user
sudo adduser --system --no-create-home --group --disabled-login nexus
sudo chown -R nexus:nexus /opt/nexus /opt/sonatype-work

# Start Nexus
sudo -u nexus /opt/nexus/bin/nexus start
```

Access Nexus at: `http://<NEXUS_PUBLIC_IP>:8081`

**Create a Maven Repository** in Nexus:
1. Log in → Settings → Repositories → Create repository
2. Select `maven2 (hosted)`
3. Name: `maven`
4. Version policy: `Snapshot`
5. Save

---

### Tomcat Setup

```bash
# On the Tomcat EC2 instance
sudo apt update
sudo apt install openjdk-17-jdk -y

# Download Apache Tomcat 11
wget https://downloads.apache.org/tomcat/tomcat-11/v11.0.0/bin/apache-tomcat-11.0.0.tar.gz
tar -xvzf apache-tomcat-11.0.0.tar.gz
mv apache-tomcat-11.0.0 /home/ubuntu/apache-tomcat-11

# Make scripts executable
chmod +x /home/ubuntu/apache-tomcat-11/bin/*.sh

# Start Tomcat
/home/ubuntu/apache-tomcat-11/bin/startup.sh
```

Access Tomcat at: `http://<TOMCAT_PUBLIC_IP>:8080`

**SSH Access from Jenkins to Tomcat**:

On the Jenkins server, generate an SSH key pair and copy the public key to the Tomcat EC2 instance:

```bash
ssh-keygen -t rsa -b 4096
ssh-copy-id ubuntu@<TOMCAT_PUBLIC_IP>
```

Add the private key to Jenkins credentials (ID: `tomcat`) as **SSH Username with private key**.

---

## Jenkins Pipeline

### Pipeline Stages

The pipeline consists of the following stages:

```
Start → git clone → build → scan sc → nexus-update → tomcat → End
```

| Stage          | Description                                                         |
|----------------|---------------------------------------------------------------------|
| `git clone`    | Clones the `main` branch from the GitHub repository                 |
| `build`        | Runs `mvn package` to compile and package the application           |
| `scan sc`      | Runs SonarQube static code analysis using `mvn sonar:sonar`         |
| `nexus-update` | Uploads the built `.jar` artifact to Nexus Repository               |
| `tomcat`       | Copies the `.war` file to Tomcat via SCP and restarts the server    |

<img width="3839" height="2027" alt="Screenshot 2026-05-18 223001" src="https://github.com/user-attachments/assets/5e09a8cd-fc68-4866-8703-6577baa18052" />

### Full Jenkinsfile

```groovy
pipeline {
    agent any
    stages {
        stage('git clone') {
            steps {
                git branch: 'main', url: 'https://github.com/sangeethaSam17/spring-framework-petclinic.git'
            }
        }

        stage('build') {
            steps {
                sh 'mvn package'
            }
        }

        stage('scan sc') {
            steps {
                withSonarQubeEnv(installationName: 'sonarkey', credentialsId: 'sonarkey') {
                    sh 'mvn sonar:sonar'
                }
            }
        }

        stage('nexus-update') {
            steps {
                nexusArtifactUploader artifacts: [[
                    artifactId: 'spring-petclinic',
                    classifier: '',
                    file: 'target/spring-petclinic-4.0.0-SNAPSHOT.jar',
                    type: 'jar'
                ]],
                credentialsId: 'nexus',
                groupId: 'org.springframework.samples',
                nexusUrl: '<NEXUS_PUBLIC_IP>:8081',
                nexusVersion: 'nexus3',
                protocol: 'http',
                repository: 'maven',
                version: 'SNAPSHOT-1.0'
            }
        }

        stage('tomcat') {
            steps {
                sshagent(['tomcat']) {
                    sh '''
                        scp -o StrictHostKeyChecking=no ./target/petclinic.war ubuntu@<TOMCAT_PUBLIC_IP>:/home/ubuntu/apache-tomcat-11/webapps
                        ssh -o StrictHostKeyChecking=no ubuntu@<TOMCAT_PUBLIC_IP> /home/ubuntu/apache-tomcat-11/bin/shutdown.sh
                        ssh -o StrictHostKeyChecking=no ubuntu@<TOMCAT_PUBLIC_IP> /home/ubuntu/apache-tomcat-11/bin/startup.sh
                    '''
                }
            }
        }
    }
}
```

> **Note:** Replace `<NEXUS_PUBLIC_IP>` and `<TOMCAT_PUBLIC_IP>` with your actual EC2 instance public IP addresses.

---
<img width="3839" height="2016" alt="Screenshot 2026-05-18 223043" src="https://github.com/user-attachments/assets/e9b1c961-7e98-4dfb-b79a-7663dbf4e437" />
## Running the Pipeline

1. Open Jenkins at `http://<JENKINS_PUBLIC_IP>:8080`.
2. Create a new **Pipeline** job named `demo`.
3. In the job configuration, under **Pipeline**, select **Pipeline script** and paste the Jenkinsfile above.
4. Click **Save**, then **Build Now**.
5. Monitor the pipeline progress in **Stages** view — all stages should show green checkmarks on success.

A successful build (e.g., Build #14) completes in approximately **39 seconds** and passes through all stages:

```
✅ git clone → ✅ build → ✅ scan sc → ✅ nexus-update → ✅ tomcat
```

---

## Accessing the Application

Once the pipeline completes successfully, the Spring PetClinic application is available at:

```
http://<TOMCAT_PUBLIC_IP>:8080/petclinic/
```

The application provides the following navigation options:
- **Home** – Welcome page with the PetClinic landing screen
- **Find Owners** – Search and manage pet owners
- **Veterinarians** – View the list of veterinarians
- **Error** – Error page (for testing)

---

## Screenshots

| Description | Screenshot |
|---|---|
| Spring PetClinic running on Tomcat | Application accessible at `http://<TOMCAT_IP>:8080/petclinic/` |
| Jenkins Pipeline – Build #14 (all stages passed) | All 5 stages green: git clone, build, scan sc, nexus-update, tomcat |
| AWS EC2 Instances | 4 running instances: JENKINS, SONARQUBE, NEXUS, tomcat |
| Jenkins Workspace | Project files cloned: src, target, pom.xml, mvnw, etc. |

---

## Repository

- **Source Code:** [spring-framework-petclinic](https://github.com/sangeethaSam17/spring-framework-petclinic)
- **Branch:** `main`

---

## Tech Stack

| Tool        | Version / Type       | Purpose                    |
|-------------|----------------------|----------------------------|
| Spring Boot | 4.0.0-SNAPSHOT       | Application Framework      |
| Maven       | 3.x                  | Build Tool                 |
| Jenkins     | Latest LTS           | CI/CD Orchestration        |
| SonarQube   | 10.x                 | Code Quality Analysis      |
| Nexus       | 3.x                  | Artifact Repository        |
| Tomcat      | 11.x                 | Application Server         |
| AWS EC2     | c7i.flex.large       | Cloud Infrastructure       |
| Ubuntu      | 22.04 LTS            | Operating System           |


Author

KISHORE HC
AWS DEVOPS
