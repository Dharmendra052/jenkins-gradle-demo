pipeline {
    agent any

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
