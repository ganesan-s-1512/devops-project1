pipeline {
    agent any
    environment {
        DOCKER_DIR = 'C:\\Users\\ganes\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin'
        PATH = "${DOCKER_DIR};C:\\Program Files\\Kubernetes\\Minikube;${env.PATH}"
        KUBECONFIG = 'C:\\Users\\ganes\\.kube\\config'
        MINIKUBE_HOME = 'C:\\Users\\ganes'
    }
    stages {
        stage('Check code') {
            steps {
                bat '"C:\\Program Files\\nodejs\\node.exe" --check server.js'
            }
        }
        stage('Build image') {
            steps {
                bat 'docker build -t devops-app:%BUILD_NUMBER% .'
            }
        }
        stage('Deploy') {
            steps {
                bat 'docker save -o app.tar devops-app:%BUILD_NUMBER%'
                bat 'minikube image load app.tar --alsologtostderr'
                bat 'minikube image ls | findstr devops-app:%BUILD_NUMBER%'
                bat 'kubectl patch deployment devops-app --type=json -p="[{\\"op\\":\\"replace\\",\\"path\\":\\"/spec/template/spec/containers/0/imagePullPolicy\\",\\"value\\":\\"IfNotPresent\\"}]"'
                bat 'kubectl set image deployment/devops-app *=devops-app:%BUILD_NUMBER%'
                bat 'kubectl rollout status deployment/devops-app --timeout=120s'
            }
        }
    }
}