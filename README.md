# Multi-Environment Ticket Management Application

Docker-Based Deployment (Development & Production)

1. Project Overview

This project demonstrates the deployment of a multi-environment Ticket Management Application using Docker and Docker Compose.

The application consists of three independent services:

Development Backend: Flask-based backend for the development environment.

Production Backend: Flask-based backend for the production environment.

Frontend: React-based user interface that communicates with both backend environments.

2. Application Architecture

The application follows a containerized multi-service architecture.

Architecture Diagram

                USER / BROWSER
                      |
                      |
                FRONTEND (React)
                  Port 3000
                      |
              Docker Host / Browser
                      |
              -------------------
              |                 |
              |                 |
       Development API    Production API
          Port 3001          Port 3002
              |                 |
              |                 |
         Flask App          Flask App
              |                 |
              -------------------
                      |
               Docker Network
               

## Application Screenshots

### 1. Application Homepage
Users can choose the Development or Production environment.
<img width="1381" height="397" alt="frontend" src="https://github.com/user-attachments/assets/e8f6623a-1571-4a07-b963-708eacf85520" />

<img width="1581" height="304" alt="image" src="https://github.com/user-attachments/assets/cc27e487-1b86-4105-af98-57affe5ce731" />



### 2. Development Environment
Development ticket creation screen.

<img width="1375" height="518" alt="image" src="https://github.com/user-attachments/assets/0e8541b4-d661-419e-a8e9-2b0e4f4a3885" />


### 3. Production Environment
Production ticket creation screen.

<img width="1385" height="533" alt="image" src="https://github.com/user-attachments/assets/2a940464-4286-4c30-8ad7-cf3df533f818" />


## Docker Deployment 

The following `docker ps` output shows four running containers: frontend, development backend, production backend, and MongoDB.

<img width="1160" height="406" alt="docker" src="https://github.com/user-attachments/assets/125a649f-6bfe-47d8-8b7e-08f04b77106c" />


## Services and Observed Ports

| Container / Service | Host port shown in `docker ps` |
|---|---:|
| Frontend | 80 |
| Development backend | 3001 |
| Production backend | 3002 |
| MongoDB | 27017 |

**Current frontend URL:** http://localhost/

The development and production backend ports are mapped as `3001:3001` and `3002:3002`. Their exact API routes depend on the Flask application.
The frontend port is mapped as 80:80 

C Deployment Commands

Run these commands from the project root (the folder containing `docker-compose.yml`):

```bash
docker compose build
docker compose up -d
docker ps
```

To stop the application:

```bash
docker compose down
```

 ## Final Result

After successful deployment, the application should satisfy the following conditions:

Three Docker containers are running.

React frontend is accessible on port 80.

Development backend is accessible on port 3001.

Production backend is accessible on port 3002.

Frontend successfully communicates with both backend environments.

Docker networking is configured correctly.

Deployment documentation and screenshots are shared.

## Conclusion

This project demonstrates how Docker and Docker Compose can be used to deploy a multi-environment application consisting of a React frontend and two independent Flask backend services.

By implementing containerization, environment-specific configurations, Docker networking, and deployment verification, the project demonstrates practical knowledge of container management and application deployment.

