# Docker Compose for Nginx Static Website Deployment

## Project Overview

This project demonstrates how to deploy a static HTML website using Nginx and Docker Compose on an AWS EC2 instance.

Docker Compose is used to manage the Nginx container through a single YAML configuration file.

## Technologies Used

- AWS EC2
- Amazon Linux 2023
- Docker
- Docker Compose
- Nginx
- HTML
- Linux

## Project Architecture

User → Web Browser → AWS EC2 → Docker Container → Nginx → HTML Website

## Project Implementation

### 1. AWS EC2 Setup

- Created an EC2 instance using Amazon Linux 2023.
- Configured a Security Group.
- Allowed SSH traffic on port 22.
- Allowed HTTP traffic on port 80.

### 2. Docker Installation

Installed Docker on the EC2 instance.

```bash
sudo dnf update -y
sudo dnf install docker -y
sudo systemctl start docker
sudo systemctl enable docker
```

### 3. Docker Compose Installation

Installed Docker Compose CLI plugin and verified its version.

```bash
docker compose version
```

### 4. Website Creation

Created a static HTML website inside the project directory.

```text
docker-compose-nginx/
├── docker-compose.yml
└── site/
    └── index.html
```

### 5. Docker Compose Configuration

Created `docker-compose.yml` to configure the Nginx container.

```yaml
services:
  nginx:
    image: nginx:latest
    container_name: nginx-web
    ports:
      - "80:80"
    volumes:
      - ./site:/usr/share/nginx/html
    restart: always
```

### 6. Deploy Nginx Container

Started the Nginx container using Docker Compose.

```bash
sudo docker compose up -d
```

Verified the running container:

```bash
sudo docker compose ps
```

### 7. Access the Website

Accessed the deployed website using the EC2 public IP address.

```text
http://<EC2-PUBLIC-IP>
```

## Key Learning Outcomes

- Learned Docker Compose fundamentals.
- Created and managed Docker Compose YAML configuration.
- Deployed an Nginx web server using Docker.
- Hosted a static HTML website inside a Docker container.
- Practiced Docker volume mapping.
- Configured EC2 Security Groups for HTTP access.
- Accessed a containerized website through a public IP.

## Future Enhancements

- Integrate Watchtower for automatic container image updates.
- Implement multi-environment configurations.
- Add CI/CD automation using Jenkins or GitHub Actions.
