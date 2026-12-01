# CodeAlpha Docker Web Server

## About
A simple web server deployed using Docker as part of the CodeAlpha DevOps Internship.

## Technologies Used
- Docker
- Nginx
- HTML

## Project Features
- Containerized Nginx web server
- Custom HTML welcome page
- Docker image creation
- Successful container deployment
- Port mapping for browser access

## How to Run

Build the Docker image:

```bash
docker build -t codealpha-webserver .
```

Run the container:

```bash
docker run -d --name codealpha-container -p 8081:80 codealpha-webserver
```

Open in browser:

```text
http://localhost:8081
```

## Output

Welcome to My Docker Web Server!

Internship Project - CodeAlpha

Web Server: Nginx

Containerization: Docker

Successfully Deployed!

## Deployment Status
Successfully deployed and tested locally using Docker.

## Internship
CodeAlpha DevOps Internship
