Vaishnavi’s DevOps Pipeline Project

This project demonstrates a complete DevOps automation pipeline using Jenkins, Docker, AWS EC2, and GitHub.
It deploys a simple Nginx-based web app automatically through Jenkins whenever new code is pushed to GitHub.

🧩 Project Overview

Tech Stack:

🐋 Docker – Containerization of the web application

⚙️ Jenkins – CI/CD automation tool

☁️ AWS EC2 – Server to host Jenkins and Docker

💻 GitHub – Source code repository for version control

⚙️ Pipeline Workflow

Developer pushes code to GitHub (main branch).

Jenkins pipeline is triggered (via manual build or webhook).

Jenkins:

Clones the GitHub repository

Builds the Docker image (mywebapp)

Runs a Docker container exposing port 8081

The web app becomes available on the EC2 public IP at
👉 http://<EC2-Public-IP>:8081

🧱 Project Structure
vaishnavi-devops-pipeline/
│
├── index.html          # Simple web page ("Hello from Vaishnavi’s DevOps Pipeline!")
├── Dockerfile          # Defines how the Nginx container is built
├── Jenkinsfile         # Jenkins pipeline stages (Clone → Build → Run)
└── README.md           # Project documentation

📦 Docker Commands Used
# Build Docker image
docker build -t mywebapp .

# Run container on port 8081
docker run -d -p 8081:80 mywebapp

# Verify running containers
docker ps

🧰 Jenkins Configuration

Go to Jenkins dashboard → New Item → Pipeline → OK

In “Pipeline Definition”, select Pipeline script from SCM

Set SCM = Git, and add your repo URL:

https://github.com/Vaishnavijali1/vaishnavi-devops-pipeline.git


Jenkins will use the Jenkinsfile in the repo to execute stages:

🌀 Clone Repository

🏗️ Build Docker Image

🚀 Run Container

🌐 Access the Application

After Jenkins builds successfully, open your browser:

http://<your-ec2-public-ip>:8081


You should see:

Hello from Vaishnavi’s DevOps Pipeline!

🧠 Key Learnings

Setting up Jenkins on AWS EC2

Integrating GitHub with Jenkins for automated builds

Using Docker to containerize and deploy web apps

Understanding end-to-end DevOps flow from code → deploy
<img width="1536" height="1024" alt="ChatGPT Image Oct 30, 2025, 03_11_18 PM" src="https://github.com/user-attachments/assets/e0a72bea-ed13-40b2-9a3f-67a606fe3bc4" />

