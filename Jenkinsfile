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
                bat 'docker build -t devops-app:jenkins .'
            }
        }
    }
}