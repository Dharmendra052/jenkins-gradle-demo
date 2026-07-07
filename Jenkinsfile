pipeline {
    agent any

    tools {
        gradle 'Gradle8'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Gradle Build') {
            steps {
                sh 'gradle clean build'
            }
        }

        stage('List Artifacts') {
            steps {
                sh 'ls -l build/libs'
            }
        }
    }

    post {
        success {
            echo 'Gradle Build Successful!'
        }
    }
}
