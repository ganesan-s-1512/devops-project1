pipeline {
    agent any
    stages {
        stage('Check code') {
            steps {
                bat '"C:\\Program Files\\nodejs\\node.exe" --check server.js'
            }
        }
        stage('Build image') {
            steps {
                bat '"C:\\Program Files\\Docker\\Docker\\resources\\bin\\docker.exe" build -t devops-app:jenkins .'
            }
        }
    }
}