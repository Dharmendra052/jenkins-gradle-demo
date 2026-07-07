pipeline {
    agent any

    tools {
        gradle 'Gradle88888888'   // Use the exact name configured in Jenkins
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-ssh',
                    url: 'git@github.com:Dharmendra052/jenkins-gradle-demo.git'
            }
        }

        stage('Gradle Build') {
            steps {
                sh 'gradle clean build'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t gradle-demo:v1 .'
            }
        }

        stage('List Images') {
            steps {
                sh 'docker images'
            }
        }
    }
}
