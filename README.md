# CodeAlpha - Docker Web Server

## Project Overview
This project demonstrates how to build and run an Nginx web server
inside a Docker container.

## Technologies Used
- Docker
- Nginx
- HTML
- CSS

## Project Structure
- index.html - Webpage
- Dockerfile - Docker image configuration

## Steps to Run

### 1. Build Docker Image
docker build -t codealpha-webserver .

### 2. Run Docker Container
docker run -d -p 8080:80 --name codealpha-container codealpha-webserver

### 3. Check Running Container
docker ps

### 4. Open Website
http://localhost:8080

## Output
Successfully deployed a custom HTML webpage using Nginx
inside a Docker container.

## Internship
CodeAlpha DevOps Internship