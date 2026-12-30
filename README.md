# 🚀 Company Website – Automated CI/CD Pipeline Using Jenkins & Docker

## 📌 Project Overview

This project demonstrates an automated Continuous Integration and Continuous Deployment (CI/CD) pipeline using Jenkins, Docker, Docker Hub, and AWS EC2.

The main objective is to automate the process of building Docker images, pushing images to Docker Hub, and deploying a company website on a separate EC2 deployment server.

The pipeline uses Jenkins agents to perform build and deployment operations on different servers.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud infrastructure |
| Ubuntu Linux | Operating system |
| Git & GitHub | Source code management |
| Jenkins | CI/CD automation |
| Jenkins Agents | Distributed build and deployment |
| Docker | Application containerization |
| Docker Hub | Docker image registry |
| Nginx | Web server |
| SSH | Secure remote deployment |

## 🏗️ Project Architecture

```text
                 Developer
                     |
                     |
                  GitHub
                     |
                     |
                  Jenkins
                     |
          -----------------------
          |                     |
      Build Agent           Deploy Agent
          |                     |
     Docker Build                |
          |                     |
     Docker Image                |
          |                     |
          v                     |
       Docker Hub                |
          |                     |
          |---------------------|
                     |
                Docker Pull
                     |
              Deployment EC2
                     |
                Docker Run
                     |
                   Nginx
                     |
              Company Website
                     |
                Port 9090
```

## ⚙️ Project Implementation

### 1. GitHub Integration

- Created a GitHub repository.
- Stored website source code.
- Integrated GitHub with Jenkins.
- Configured Jenkins to retrieve the latest source code from the main branch.

### 2. Docker Containerization

Created a Dockerfile using Nginx Alpine.

```dockerfile
FROM nginx:alpine

COPY index.html style.css /usr/share/nginx/html/

EXPOSE 80
```

Build Docker image:

```bash
docker build -t company-website .
```

### 3. Jenkins CI/CD Pipeline

Created a Jenkins declarative pipeline with four stages.

**Stage 1: Build Docker Image**

- Jenkins retrieves source code from GitHub.
- Executes Docker build on the build agent.
- Creates versioned Docker images.

**Stage 2: Push Image to Docker Hub**

- Authenticates with Docker Hub using Jenkins credentials.
- Pushes the Docker image to Docker Hub.
- Maintains both latest and build-number tags.

**Stage 3: Deploy Application**

- Connects to the deployment EC2 instance using SSH.
- Pulls the latest Docker image from Docker Hub.
- Stops and removes the previous container.
- Starts a new container with the updated image.

**Stage 4: Verify Deployment**

- Checks the running Docker containers.
- Verifies successful application deployment.

### 4. Distributed Jenkins Agents

Configured separate Jenkins agents for distributed execution.

| Agent Label | Responsibility |
|---|---|
| build-agent | Docker image building and pushing |
| deploy-agent | Remote application deployment and verification |

### 5. AWS EC2 Deployment

Used a separate EC2 instance as the deployment server.

The application runs inside a Docker container using Nginx.

```bash
docker ps
```

Access the website:

```text
http://YOUR_EC2_PUBLIC_IP:9090
```

## 🔐 Jenkins Credentials

Configured Jenkins credentials for secure authentication.

- Docker Hub credentials for image publishing.
- SSH private key credentials for deployment server access.

Sensitive credentials are stored securely in Jenkins Credentials.

## 📂 Project Structure

```text
company-website/
│
├── Dockerfile
├── Jenkinsfile
├── README.md
├── index.html
└── style.css
```

## 🎯 Key Learnings

- Implementing CI/CD pipelines using Jenkins.
- Configuring distributed Jenkins agents.
- Building and managing Docker images.
- Pushing images to Docker Hub.
- Deploying applications on AWS EC2.
- Automating remote deployment using SSH.
- Managing Linux servers and Docker containers.
- Implementing automated deployment verification.

## 👨‍💻 Author

**Sawhan T**

Aspiring DevOps Engineer | Cloud Enthusiast

GitHub: https://github.com/sawhan-t

---

⭐ If you find this project useful, feel free to explore the repository!
