# DevOps Project 1: Node.js CI Pipeline

A simple Node.js app, containerized with Docker, built by GitHub Actions
and deployed to a local Kubernetes cluster (Minikube).

## Flow
Code → GitHub → GitHub Actions → Docker image (ghcr.io) → Minikube

## Tools
Node.js, Git, Docker, GitHub Actions, Kubernetes (Minikube)

## Run locally
```
docker build -t devops-app .
docker run -p 3000:3000 devops-app
```
Open http://localhost:3000

## Deploy to Minikube
```
minikube start --driver=docker
minikube kubectl -- create deployment devops-app --image=ghcr.io/ganesan-s-1512/devops-project1:latest
minikube kubectl -- expose deployment devops-app --type=NodePort --port=3000
minikube service devops-app
```