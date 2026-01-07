# End-to-End CI/CD Pipeline on AWS & Kubernetes

## Overview
This repository demonstrates a complete DevOps CI/CD workflow using GitHub Actions, Docker, AWS ECR, EC2, and Kubernetes.

## Tools & Technologies
- Git & GitHub
- GitHub Actions
- Docker
- AWS (EC2, ECR)
- Kubernetes

## CI/CD Flow
1. Code pushed to GitHub
2. GitHub Actions triggers pipeline
3. Docker image is built
4. Image pushed to AWS ECR
5. Application deployed to EC2 / Kubernetes

## Repository Structure
app/                 # Sample application  
Dockerfile           # Docker image definition  
.github/workflows/   # CI pipeline  
k8s/                 # Kubernetes manifests  

## Notes
Created for learning and demonstration of DevOps concepts.
