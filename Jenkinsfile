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
