



# DevOps Freelance Project

## Project Overview
This project demonstrates an automated CI/CD pipeline using AWS EC2, Jenkins, Docker, GitHub, and Nginx.

## Technologies Used
- AWS EC2
- Ubuntu Linux
- Git and GitHub
- Jenkins
- Docker
- Nginx
- GitHub Webhooks

## Architecture

Developer → GitHub → GitHub Webhook → Jenkins → Docker → AWS EC2 → Website

## Project Workflow

1. Developer pushes code to GitHub.
2. GitHub Webhook triggers Jenkins automatically.
3. Jenkins downloads the latest source code.
4. Jenkins connects to the Website EC2 server using SSH.
5. Docker builds a new website image.
6. The old container is replaced with a new container.
7. Nginx serves the updated website on port 80.

## Deployment Features
- Automated CI/CD pipeline
- GitHub webhook integration
- Docker-based deployment
- Nginx web server
- Automatic container restart

## Project Status
Successfully deployed and tested.

## Author
DevOps Portfolio Project

## Architecture Diagram
see [Project Architecture](docs/architecture.md) for the deployment workflow.

## Project Screenshots

### AWS EC2 Instances
![AWS EC2](screenshots/aws-ec2-instances.png)

### Jenkins Pipeline Success
![Jenkins Success](screenshots/jenkins-pipeline-success.png)

### Live Website
![Live Website](screenshots/live-website.png)
