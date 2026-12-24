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
                bat '"C:\\Users\\ganes\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t devops-app:jenkins .'
            }
        }
    }
}