# CodeAlpha Web Server Using Docker

## Project Overview

This project demonstrates how to deploy a web server using Docker and Nginx on an AWS EC2 instance.

A Student Registration Form is developed using HTML and CSS, containerized using Docker, and hosted through the Nginx web server.

## Technologies Used

- HTML5
- CSS3
- Docker
- Nginx
- AWS EC2
- Linux
- Git & GitHub

## Project Structure

```text
CodeAlpha_WebServer_Docker/
│
├── index.html
├── style.css
├── Dockerfile
└── README.md
```

## Project Architecture

User Browser → AWS EC2 → Docker Container → Nginx Web Server → Student Registration Website

## Dockerfile

```dockerfile
FROM nginx:latest

COPY index.html /usr/share/nginx/html/index.html

COPY style.css /usr/share/nginx/html/style.css

EXPOSE 80
```

## Deployment Steps

### 1. Clone Repository

```bash
git clone https://github.com/chanduyadav334/CodeAlpha_WebServer_Docker.git
```

### 2. Navigate to Project

```bash
cd CodeAlpha_WebServer_Docker
```

### 3. Build Docker Image

```bash
sudo docker build -t codealpha-webserver:v1 .
```

### 4. Run Docker Container

```bash
sudo docker run -d -p 8081:80 --name codealpha-webserver codealpha-webserver:v1
```

### 5. Verify Running Container

```bash
sudo docker ps
```

### 6. View Container Logs

```bash
sudo docker logs codealpha-webserver
```

### 7. Monitor Container Resources

```bash
sudo docker stats --no-stream codealpha-webserver
```

### 8. Stop Container

```bash
sudo docker stop codealpha-webserver
```

### 9. Restart Container

```bash
sudo docker start codealpha-webserver
```

## Access the Application

Open your browser:

```text
http://YOUR_EC2_PUBLIC_IP:8081
```

Make sure port 8081 is allowed in the EC2 Security Group.

## Learning Outcomes

- Understanding Docker images and containers.
- Creating and using Dockerfiles.
- Deploying an Nginx web server.
- Configuring Docker port mapping.
- Hosting applications on AWS EC2.
- Monitoring Docker containers.
- Performing basic container troubleshooting.

## Internship Information

**Organization:** CodeAlpha

**Internship Role:** DevOps Intern

**Project:** Web Server Using Docker

**Developed by:** Chandu Yadav

## Author

Chandu Yadav

GitHub: chanduyadav334
