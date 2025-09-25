# JENKINS-CI-CD-SCRIPTED-PIPELINE-PROJECT
# Jenkins CI/CD Scripted Pipeline with Tomcat on AWS EC2

##  PROJECT DESCRIPTION
This project sets up a **Jenkins scripted pipeline** to automate the build and deployment of a Java web application.  
The pipeline pulls code from **GitHub**, builds it using **Maven**, and deploys the `.war` artifact into **Apache Tomcat** running on an **AWS EC2 instance**.  

---
<img width="1919" height="1033" alt="Screenshot 2025-09-24 181733" src="https://github.com/user-attachments/assets/ce4fd9eb-cd1c-45c7-a35a-71d1235b4714" />


##  Architecture
- **Source Code** → GitHub repository (Maven project with `pom.xml`)
- **Jenkins (EC2)** → Automates CI/CD pipeline
- **Maven** → Compiles & packages `.war` file
- **Tomcat (EC2)** → Hosts the deployed application
- **AWS EC2** → Cloud infrastructure for Jenkins + Tomcat

---

##  Pipeline Stages
1. **Checkout** – Clone source code from GitHub  
2. **Build** – Run `mvn clean package`  
3. **Deploy** – Copy `.war` to Tomcat server and restart service  

---<img width="1919" height="1033" alt="Screenshot 2025-09-24 181708" src="https://github.com/user-attachments/assets/c19fd136-b780-4917-83f7-f7d714f02204" />


##  Jenkinsfile (Scripted Pipeline)

```groovy
pipeline {
    agent any

    stages {
        stage('Code Download') {
            steps {
                // Correct way to clone repo
                git branch: 'master', url: 'https://github.com/vishnuu4/javeedshoppingproject.git'
            }
        }

        stage('Build Project') {
            steps {
                // Add mvn prefix to run Maven command
                sh 'mvn clean package'
            }
        }

        stage('Deployment') {
            steps {
                deploy adapters: [tomcat9(
                    credentialsId: '200a5498-c3e8-441d-9857-5039b2c99e1e',
                    path: '',
                    url: 'http://52.90.232.54:8080/'
                )], contextPath: 'webapp', war: '**/*.war'
            }
        }
    }
}
