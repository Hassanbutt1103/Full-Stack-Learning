# Docker – Complete Documentation

## Table of Contents

1. Introduction to Docker
2. What is Containerization?
3. Why Do We Need Docker?
4. Docker Architecture
5. Docker Engine
6. Docker Client
7. Docker Daemon
8. Docker Images
9. Docker Containers
10. Docker Registry
11. Docker Hub
12. Docker Installation
13. Basic Docker Commands
14. Working with Docker Images
15. Working with Docker Containers
16. Dockerfile
17. Dockerfile Instructions
18. Docker Build Process
19. Docker Layers and Caching
20. Docker Volumes
21. Bind Mounts
22. Docker Networking
23. Docker Compose
24. Docker Compose YAML
25. Environment Variables
26. Multi-Stage Builds
27. Dockerizing Node.js Applications
28. Dockerizing React Applications
29. Dockerizing Next.js Applications
30. Dockerizing PostgreSQL
31. Dockerizing MongoDB
32. Dockerizing Redis
33. Dockerizing Full-Stack Applications
34. Docker Container Logs
35. Docker Resource Management
36. Docker Health Checks
37. Docker Security
38. Docker Optimization
39. Docker Production Deployment
40. Docker with CI/CD
41. Docker with Kubernetes
42. Docker Troubleshooting
43. Best Practices
44. Important Docker Commands
45. Docker Learning Roadmap

---

# 1. Introduction to Docker

Docker is an open-source platform that allows developers to build, package, distribute, and run applications inside isolated environments called containers.

Docker makes it possible to run an application consistently across different environments.

For example:

- Local Development
- Testing Environment
- Staging Environment
- Production Server
- Cloud Infrastructure

Without Docker, an application may work on one computer but fail on another because of differences in operating systems, dependencies, runtime versions, or configurations.

Docker solves this problem by packaging an application with its required dependencies.

### Example

Suppose you develop a Node.js application that requires:

- Node.js 22
- PostgreSQL
- Redis
- Environment Variables
- npm Packages

Instead of manually installing everything on another machine, you can package your application into Docker containers.

Another developer can run the same application using Docker without manually configuring every dependency.

---

# 2. What is Containerization?

Containerization is a technology that packages an application and its dependencies into an isolated, portable environment.

A container includes:

- Application Code
- Runtime
- Libraries
- Dependencies
- Configuration
- Required System Tools

Containers share the host operating system's kernel but operate in isolated environments.

### Containerization vs Virtualization

| Containerization | Virtualization |
|---|---|
| Uses containers | Uses virtual machines |
| Shares host OS kernel | Each VM runs its own OS kernel |
| Lightweight | Generally heavier |
| Starts quickly | Usually takes longer |
| Uses fewer resources | Uses more resources |
| Efficient for microservices | Useful for complete OS isolation |

### Example

Traditional setup:

```text
Computer
   |
   |-- Node.js Installation
   |-- PostgreSQL Installation
   |-- Redis Installation
   |-- Application
```

Docker setup:

```text
Computer
   |
   |-- Docker Engine
          |
          |-- Node.js Container
          |
          |-- PostgreSQL Container
          |
          |-- Redis Container
```

---

# 3. Why Do We Need Docker?

Docker solves several common software development problems.

### 1. Environment Consistency

Developers can use the same application environment across different machines.

### 2. Portability

Docker containers can run on supported environments such as Linux servers, cloud platforms, and developer machines.

### 3. Isolation

Each container can run independently with its own processes, filesystem, and networking configuration.

### 4. Scalability

You can run multiple instances of an application using containers.

### 5. Faster Deployment

Applications can be deployed without manually installing every dependency.

### 6. Resource Efficiency

Containers generally consume fewer resources than traditional virtual machines.

### 7. Microservices Architecture

Different services can run in separate containers.

For example:

```text
Application
    |
    |-- Authentication Service
    |-- User Service
    |-- Payment Service
    |-- Notification Service
    |-- Database Service
```

---

# 4. Docker Architecture

Docker follows a client-server architecture.

Its main components are:

1. Docker Client
2. Docker Daemon
3. Docker Engine
4. Docker Images
5. Docker Containers
6. Docker Registry

### Architecture

```text
             Docker Client
                   |
                   |
              Docker API
                   |
                   |
             Docker Daemon
                   |
          -------------------
          |        |        |
        Images  Containers Networks
                   |
                   |
              Docker Hub
```

### How It Works

1. Developer executes a Docker command.
2. Docker Client sends a request to Docker Daemon.
3. Docker Daemon processes the request.
4. Docker creates or manages containers and images.
5. Docker pulls images from a registry when required.

---

# 5. Docker Engine

Docker Engine is the core technology responsible for building and running containers.

It includes:

- Docker Daemon
- Docker REST API
- Docker CLI

Docker Engine manages images, containers, networks, and volumes.

### Check Docker Version

```bash
docker --version
```

Detailed information:

```bash
docker version
```

---

# 6. Docker Client

Docker Client is the command-line interface used to communicate with Docker.

Developers use it to execute commands.

Examples:

```bash
docker build
docker run
docker pull
docker push
docker stop
docker start
```

The Docker CLI communicates with Docker Daemon through the Docker API.

---

# 7. Docker Daemon

Docker Daemon is a background service responsible for managing Docker resources.

Its responsibilities include:

- Building Images
- Creating Containers
- Starting Containers
- Stopping Containers
- Managing Networks
- Managing Volumes
- Pulling Images
- Pushing Images

On Linux, Docker Daemon commonly runs as:

```bash
sudo systemctl status docker
```

Start Docker:

```bash
sudo systemctl start docker
```

Restart Docker:

```bash
sudo systemctl restart docker
```

---

# 8. Docker Images

A Docker Image is a read-only template used to create containers.

It contains the application and everything required to run it.

For example, a Node.js Docker Image may contain:

- Linux Base Image
- Node.js Runtime
- npm
- Application Dependencies
- Application Files

### Pull an Image

```bash
docker pull node:22
```

### List Images

```bash
docker images
```

### Remove an Image

```bash
docker rmi node:22
```

### Inspect an Image

```bash
docker inspect node:22
```

### Image Naming Convention

```text
repository:tag
```

Example:

```text
node:22
postgres:17
redis:7
nginx:alpine
```

A tag identifies a particular image version or variant.

For production, prefer specific versions or immutable image digests instead of relying on the `latest` tag.

---

# 9. Docker Containers

A Docker Container is a running or stopped instance of a Docker Image.

An image is a template, whereas a container is an instance created from that template.

### Create and Run a Container

```bash
docker run nginx
```

Run in detached mode:

```bash
docker run -d nginx
```

Run with a custom name:

```bash
docker run -d --name my-nginx nginx
```

### List Running Containers

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

### Stop Container

```bash
docker stop my-nginx
```

### Start Container

```bash
docker start my-nginx
```

### Restart Container

```bash
docker restart my-nginx
```

### Remove Container

```bash
docker rm my-nginx
```

### Execute Commands Inside Container

```bash
docker exec -it my-nginx sh
```

For images containing Bash:

```bash
docker exec -it my-nginx bash
```

---

# 10. Docker Registry

A Docker Registry is a storage and distribution system for Docker Images.

It allows developers to store, manage, and distribute container images.

Popular registries include:

- Docker Hub
- GitHub Container Registry
- Amazon Elastic Container Registry (ECR)
- Google Artifact Registry
- Azure Container Registry

A registry can be public or private.

---

# 11. Docker Hub

Docker Hub is a cloud-based platform where developers can find and publish Docker Images.

Official Website:

https://hub.docker.com/

### Login

```bash
docker login
```

### Pull an Image

```bash
docker pull nginx
```

### Tag an Image

```bash
docker tag my-app username/my-app:v1
```

### Push an Image

```bash
docker push username/my-app:v1
```

### Logout

```bash
docker logout
```

---

# 12. Docker Installation

Docker can be installed on Linux, Windows, and macOS.

For Ubuntu, Docker Engine can be installed using the official Docker APT repository.

Official Installation Guide:

https://docs.docker.com/engine/install/ubuntu/

### Check Installation

```bash
docker --version
```

```bash
docker compose version
```

### Run Test Container

```bash
sudo docker run hello-world
```

If Docker is installed correctly, Docker downloads and executes the hello-world image.

---

# 13. Basic Docker Commands

| Command | Description |
|---|---|
| docker --version | Shows Docker version |
| docker version | Shows client and server versions |
| docker info | Displays Docker system information |
| docker ps | Lists running containers |
| docker ps -a | Lists all containers |
| docker images | Lists images |
| docker pull | Downloads an image |
| docker push | Uploads an image |
| docker build | Builds an image |
| docker run | Creates and runs a container |
| docker stop | Stops a container |
| docker start | Starts a container |
| docker restart | Restarts a container |
| docker rm | Removes a container |
| docker rmi | Removes an image |
| docker logs | Displays container logs |
| docker exec | Executes commands in a container |
| docker inspect | Displays detailed information |
| docker stats | Shows resource usage |
| docker network ls | Lists networks |
| docker volume ls | Lists volumes |

---

# 14. Working with Docker Images

Docker provides different commands to manage images.

### Download Image

```bash
docker pull postgres:17
```

### List Images

```bash
docker image ls
```

### Inspect Image

```bash
docker image inspect postgres:17
```

### Remove Image

```bash
docker image rm postgres:17
```

### Remove Unused Images

```bash
docker image prune
```

Remove all unused images:

```bash
docker image prune -a
```

Be careful: pruning may remove images that you intended to keep locally.

---

# 15. Working with Docker Containers

Containers can be created, started, stopped, inspected, and deleted.

### Run Container with Port Mapping

```bash
docker run -d -p 8080:80 nginx
```

Explanation:

```text
-p HOST_PORT:CONTAINER_PORT
```

Here:

- Host Port: 8080
- Container Port: 80

Open:

```text
http://localhost:8080
```

### Run Container with Environment Variables

```bash
docker run -d \
  --name my-app \
  -e NODE_ENV=production \
  -e PORT=3000 \
  my-app
```

### Run Container with Restart Policy

```bash
docker run -d \
  --restart unless-stopped \
  nginx
```

---

# 16. Dockerfile

A Dockerfile is a text file containing instructions used to build a Docker Image.

It defines:

- Base Image
- Working Directory
- Dependencies
- Application Files
- Environment Variables
- Network Port Documentation
- Startup Command

### Example Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

### Build Image

```bash
docker build -t my-node-app .
```

### Run Image

```bash
docker run -d -p 3000:3000 my-node-app
```

---

# 17. Dockerfile Instructions

## FROM

Defines the base image.

```dockerfile
FROM node:22-alpine
```

## WORKDIR

Defines the working directory inside the container.

```dockerfile
WORKDIR /app
```

## COPY

Copies files from the build context into the image.

```dockerfile
COPY package.json .
```

## ADD

Copies files and supports additional features such as extracting local tar archives.

```dockerfile
ADD app.tar.gz /app/
```

Prefer COPY for ordinary file copying.

## RUN

Executes commands during image building.

```dockerfile
RUN npm install
```

## CMD

Defines the default command executed when a container starts.

```dockerfile
CMD ["npm", "start"]
```

## ENTRYPOINT

Defines the main executable for the container.

```dockerfile
ENTRYPOINT ["node"]
```

## EXPOSE

Documents the port on which the application listens.

```dockerfile
EXPOSE 3000
```

It does not automatically publish the port to the host.

## ENV

Defines environment variables.

```dockerfile
ENV NODE_ENV=production
```

## ARG

Defines build-time variables.

```dockerfile
ARG NODE_VERSION=22
```

## USER

Specifies which user should run the application.

```dockerfile
USER node
```

## VOLUME

Declares a mount point for persistent data.

```dockerfile
VOLUME ["/app/data"]
```

## LABEL

Adds metadata to the image.

```dockerfile
LABEL maintainer="developer@example.com"
```

## HEALTHCHECK

Defines a health-check command.

```dockerfile
HEALTHCHECK --interval=30s \
  --timeout=5s \
  --retries=3 \
  CMD node healthcheck.js
```

---

# 18. Docker Build Process

Docker uses a build process to convert a Dockerfile into an image.

### Build Command

```bash
docker build -t my-app:v1 .
```

Explanation:

- docker build: Builds an image.
- -t: Assigns a name and tag.
- my-app:v1: Image name and version.
- .: Current directory is the build context.

### Build Without Cache

```bash
docker build --no-cache -t my-app .
```

### Build with Build Arguments

```bash
docker build \
  --build-arg NODE_VERSION=22 \
  -t my-app .
```

---

# 19. Docker Layers and Caching

Docker Images are constructed using layers.

Most Dockerfile instructions create filesystem layers.

Docker can reuse previously built layers to speed up subsequent builds.

### Example

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

CMD ["npm", "start"]
```

If only application source code changes, Docker can reuse the dependency installation layer.

This makes builds faster.

### Best Practice

Copy dependency files before copying the entire source code.

```dockerfile
COPY package*.json ./

RUN npm install

COPY . .
```

---

# 20. Docker Volumes

Docker Volumes provide persistent storage for containers.

Container filesystems are temporary by default. When a container is removed, its writable filesystem is removed as well.

Volumes allow important data to survive container removal.

Common use cases:

- PostgreSQL Database Storage
- MongoDB Database Storage
- Redis Persistence
- Uploaded Files
- Application Data

### Create Volume

```bash
docker volume create my-volume
```

### List Volumes

```bash
docker volume ls
```

### Inspect Volume

```bash
docker volume inspect my-volume
```

### Use Volume

```bash
docker run -d \
  --name postgres-db \
  -e POSTGRES_PASSWORD=secret \
  -v postgres-data:/var/lib/postgresql/data \
  postgres:17
```

### Remove Volume

```bash
docker volume rm my-volume
```

Volumes should be used for important persistent application data.

---

# 21. Bind Mounts

Bind Mounts connect a specific directory or file on the host machine to a path inside a container.

They are especially useful during development.

### Example

```bash
docker run -d \
  -p 3000:3000 \
  -v $(pwd):/app \
  node:22-alpine
```

Here:

- Host Directory: Current project directory
- Container Directory: /app

### Bind Mount vs Volume

| Bind Mount | Docker Volume |
|---|---|
| Uses a specific host path | Managed by Docker |
| Developer controls location | Docker controls storage location |
| Useful for source code | Useful for persistent data |
| Easy to inspect directly | Managed through Docker commands |

---

# 22. Docker Networking

Docker Networking allows containers to communicate with each other and external networks.

Types of Docker Networks:

1. Bridge Network
2. Host Network
3. None Network
4. Overlay Network
5. Macvlan Network

### Bridge Network

The default networking driver for many standalone Docker containers.

Create Network:

```bash
docker network create my-network
```

Run Container:

```bash
docker run -d \
  --name backend \
  --network my-network \
  node:22-alpine
```

### List Networks

```bash
docker network ls
```

### Inspect Network

```bash
docker network inspect my-network
```

### Remove Network

```bash
docker network rm my-network
```

### Container-to-Container Communication

Containers attached to the same user-defined bridge network can communicate using their container names.

Example:

```text
backend
   |
   |---- PostgreSQL
   |
   |---- Redis
```

Backend connection URLs:

```env
DATABASE_URL=postgresql://user:password@postgres:5432/app
REDIS_URL=redis://redis:6379
```

Here, `postgres` and `redis` are container or service names resolvable through Docker networking.

---

# 23. Docker Compose

Docker Compose is a tool for defining and running multi-container applications.

Instead of starting every container separately, you can define all services inside one YAML file.

It is useful for:

- Full-Stack Applications
- Microservices
- Local Development
- Testing Environments
- Databases
- Redis
- Message Brokers

### Example Architecture

```text
Application
    |
    |-- Frontend
    |
    |-- Backend
    |
    |-- PostgreSQL
    |
    |-- Redis
```

All these services can be managed using Docker Compose.

### docker-compose.yml

```yaml
services:

  backend:
    build: .
    container_name: backend
    ports:
      - "3000:3000"
    depends_on:
      - postgres
      - redis

  postgres:
    image: postgres:17
    container_name: postgres
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: app
    volumes:
      - postgres-data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    container_name: redis
    ports:
      - "6379:6379"

volumes:
  postgres-data:
```

### Start Services

```bash
docker compose up
```

Run in Background:

```bash
docker compose up -d
```

### Stop Services

```bash
docker compose stop
```

### Stop and Remove Containers

```bash
docker compose down
```

### View Containers

```bash
docker compose ps
```

### View Logs

```bash
docker compose logs
```

### Rebuild Images

```bash
docker compose up --build
```

### Remove Containers and Volumes

```bash
docker compose down -v
```

Warning: This can permanently delete database data stored in Compose-managed volumes.

---

# 24. Docker Compose YAML

Docker Compose uses YAML configuration.

Important properties:

## services

Defines application services.

```yaml
services:
  backend:
    image: node:22
```

## build

Builds an image from a Dockerfile.

```yaml
build:
  context: .
  dockerfile: Dockerfile
```

## ports

Maps host ports to container ports.

```yaml
ports:
  - "3000:3000"
```

## environment

Defines environment variables.

```yaml
environment:
  NODE_ENV: production
```

## env_file

Loads environment variables from a file.

```yaml
env_file:
  - .env
```

## volumes

Defines persistent storage or bind mounts.

```yaml
volumes:
  - postgres-data:/var/lib/postgresql/data
```

## networks

Connects services to custom networks.

```yaml
networks:
  - app-network
```

## depends_on

Defines service startup dependencies.

```yaml
depends_on:
  - postgres
```

Note: depends_on alone does not guarantee that a database is ready to accept connections.

## restart

Defines restart behavior.

```yaml
restart: unless-stopped
```

## healthcheck

Defines service health checks.

```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U admin"]
  interval: 10s
  timeout: 5s
  retries: 5
```

---

# 25. Environment Variables

Environment variables allow applications to receive configuration without hardcoding values.

Example:

```env
NODE_ENV=production
PORT=3000
DATABASE_URL=postgresql://admin:password@postgres:5432/app
REDIS_URL=redis://redis:6379
```

Use environment variables in Docker Compose:

```yaml
services:
  backend:
    build: .
    env_file:
      - .env
```

### Important Security Rule

Never commit sensitive environment files to GitHub.

Add them to `.gitignore`:

```gitignore
.env
.env.local
.env.production
```

For production secrets, use an appropriate secrets-management solution.

---

# 26. Multi-Stage Builds

Multi-stage builds allow developers to use multiple build stages inside one Dockerfile.

They help reduce final image size by excluding unnecessary build tools and dependencies.

### Example

```dockerfile
FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build


FROM node:22-alpine AS production

WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./

RUN npm ci --omit=dev

COPY --from=builder /app/dist ./dist

USER node

EXPOSE 3000

CMD ["node", "dist/index.js"]
```

### Benefits

- Smaller Production Images
- Better Security
- Faster Deployment
- Reduced Dependencies
- Separation of Build and Runtime Environments

---

# 27. Dockerizing Node.js Applications

Docker can package Node.js applications into containers.

### Project Structure

```text
node-app/
│
├── src/
│   └── index.js
│
├── package.json
├── package-lock.json
├── Dockerfile
├── .dockerignore
└── .env
```

### package.json

```json
{
  "scripts": {
    "start": "node src/index.js"
  },
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

### index.js

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
  res.send("Hello from Docker!");
});

app.listen(3000, "0.0.0.0", () => {
  console.log("Server running on port 3000");
});
```

### Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

### .dockerignore

```text
node_modules
npm-debug.log
.env
.git
.gitignore
coverage
```

### Build

```bash
docker build -t node-app .
```

### Run

```bash
docker run -d -p 3000:3000 node-app
```

Open:

```text
http://localhost:3000
```

---

# 28. Dockerizing React Applications

React applications can be built using Docker and served through Nginx.

### Dockerfile

```dockerfile
FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build


FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Build

```bash
docker build -t react-app .
```

### Run

```bash
docker run -d -p 8080:80 react-app
```

Open:

```text
http://localhost:8080
```

Note: This example assumes a Vite React application that generates its production output in `dist`. Create an appropriate Nginx configuration for client-side routing when required.

---

# 29. Dockerizing Next.js Applications

Next.js applications can be deployed using Docker.

A standalone production build is a useful approach.

### next.config.js

```javascript
const nextConfig = {
  output: "standalone",
};

module.exports = nextConfig;
```

### Dockerfile

```dockerfile
FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build


FROM node:22-alpine AS runner

WORKDIR /app

ENV NODE_ENV=production

COPY --from=builder /app/public ./public

COPY --from=builder /app/.next/standalone ./

COPY --from=builder /app/.next/static ./.next/static

EXPOSE 3000

CMD ["node", "server.js"]
```

### Build Image

```bash
docker build -t next-app .
```

### Run Container

```bash
docker run -d -p 3000:3000 next-app
```

Open:

```text
http://localhost:3000
```

---

# 30. Dockerizing PostgreSQL

PostgreSQL can run inside a Docker container.

### Run PostgreSQL

```bash
docker run -d \
  --name postgres-db \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=mydb \
  -p 5432:5432 \
  -v postgres-data:/var/lib/postgresql/data \
  postgres:17
```

### Connect to PostgreSQL

```bash
docker exec -it postgres-db psql -U admin -d mydb
```

### List Databases

```sql
\l
```

### List Tables

```sql
\dt
```

### Exit

```sql
\q
```

Use persistent volumes to protect database data when containers are recreated.

---

# 31. Dockerizing MongoDB

MongoDB can also run inside Docker.

### Run MongoDB

```bash
docker run -d \
  --name mongodb \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=secret \
  -p 27017:27017 \
  -v mongo-data:/data/db \
  mongo:8
```

### Connect to MongoDB

```bash
docker exec -it mongodb mongosh \
  -u admin \
  -p secret \
  --authenticationDatabase admin
```

### MongoDB Connection URL

```env
MONGODB_URI=mongodb://admin:secret@localhost:27017/mydb?authSource=admin
```

When connecting from another container on the same Docker network, use the MongoDB service name instead of localhost.

---

# 32. Dockerizing Redis

Redis is an in-memory data structure store commonly used for caching, queues, sessions, and real-time applications.

### Run Redis

```bash
docker run -d \
  --name redis \
  -p 6379:6379 \
  redis:7-alpine
```

### Connect to Redis

```bash
docker exec -it redis redis-cli
```

### Set Value

```redis
SET username Hassan
```

### Get Value

```redis
GET username
```

### Exit

```redis
EXIT
```

For production, configure authentication, network access, persistence, and resource limits appropriately.

---

# 33. Dockerizing Full-Stack Applications

Docker Compose can manage an entire full-stack application.

Example architecture:

```text
             Client
                |
                |
             Nginx
                |
          -------------
          |           |
       Frontend     Backend
                       |
                -------------
                |           |
             PostgreSQL    Redis
```

### docker-compose.yml

```yaml
services:

  frontend:
    build: ./frontend
    ports:
      - "8080:80"
    depends_on:
      - backend

  backend:
    build: ./backend
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://admin:secret@postgres:5432/app
      REDIS_URL: redis://redis:6379
    depends_on:
      postgres:
        condition: service_healthy

  postgres:
    image: postgres:17
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: app
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U admin -d app"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine

volumes:
  postgres-data:
```

### Start Full Application

```bash
docker compose up -d --build
```

### View All Services

```bash
docker compose ps
```

### Stop Application

```bash
docker compose down
```

---

# 34. Docker Container Logs

Logs help developers debug application problems.

### View Logs

```bash
docker logs my-container
```

### Follow Logs

```bash
docker logs -f my-container
```

### Last 100 Lines

```bash
docker logs --tail 100 my-container
```

### Logs with Timestamps

```bash
docker logs -t my-container
```

### Docker Compose Logs

```bash
docker compose logs -f backend
```

---

# 35. Docker Resource Management

Docker allows developers to limit and monitor container resources.

Important resources:

- CPU
- Memory
- Storage
- Network

### Set Memory Limit

```bash
docker run -d \
  --memory=512m \
  nginx
```

### Set CPU Limit

```bash
docker run -d \
  --cpus=1.5 \
  nginx
```

### Monitor Containers

```bash
docker stats
```

### Inspect Container Resource Configuration

```bash
docker inspect my-container
```

Resource limits help prevent one container from consuming excessive system resources.

---

# 36. Docker Health Checks

Health checks allow Docker to monitor whether an application is functioning correctly.

A container can be:

- Starting
- Healthy
- Unhealthy

### Dockerfile Example

```dockerfile
HEALTHCHECK --interval=30s \
  --timeout=5s \
  --start-period=10s \
  --retries=3 \
  CMD wget -q --spider http://localhost:3000/health || exit 1
```

### Docker Compose Example

```yaml
services:
  backend:
    build: .
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://localhost:3000/health"]
      interval: 30s
      timeout: 5s
      retries: 3
```

Note: The health-check command must exist inside the image. A health check reports status; it does not automatically repair an unhealthy application.

---

# 37. Docker Security

Security is an important part of Docker development and deployment.

### 1. Use Official Images

Prefer trusted and maintained images.

### 2. Use Non-Root Users

Avoid running applications as root whenever possible.

```dockerfile
USER node
```

### 3. Do Not Store Secrets in Dockerfile

Avoid:

```dockerfile
ENV DATABASE_PASSWORD=secret
```

Use secure secret-management approaches.

### 4. Use .dockerignore

Prevent unnecessary files from entering the build context.

```text
node_modules
.env
.git
dist
coverage
```

### 5. Use Minimal Images

Smaller images reduce unnecessary packages and potential attack surface.

### 6. Scan Images

Docker Scout can help identify vulnerabilities in container images.

Documentation:

https://docs.docker.com/scout/

### 7. Limit Container Privileges

Avoid unnecessary privileged mode.

### 8. Keep Images Updated

Regularly update base images and application dependencies.

---

# 38. Docker Optimization

Docker optimization improves image size, build speed, and runtime performance.

### 1. Use Multi-Stage Builds

Separate build dependencies from production dependencies.

### 2. Use .dockerignore

Exclude unnecessary files.

### 3. Use Docker Layer Caching

Place frequently changing instructions later in the Dockerfile.

### 4. Use npm ci

For Node.js applications with a lockfile:

```dockerfile
RUN npm ci
```

### 5. Use Smaller Base Images

Example:

```dockerfile
FROM node:22-alpine
```

However, choose an image compatible with your application and native dependencies.

### 6. Avoid Unnecessary Packages

Install only what the application needs.

### 7. Remove Temporary Files

Avoid leaving package-manager caches and temporary build files in the final image.

---

# 39. Docker Production Deployment

Docker makes it easier to deploy applications to VPS and cloud infrastructure.

Typical deployment architecture:

```text
             Internet
                 |
                 |
              Nginx
                 |
          ----------------
          |              |
       Frontend        Backend
                          |
                    -------------
                    |           |
                 PostgreSQL    Redis
```

### Production Deployment Steps

1. Prepare the application.
2. Create a production Dockerfile.
3. Create Docker Compose configuration.
4. Configure environment variables and secrets.
5. Build Docker Images.
6. Push Images to a Registry.
7. Connect to the VPS.
8. Pull Images.
9. Start Containers.
10. Configure Domain and SSL.
11. Monitor Logs and Resources.

### Build Production Image

```bash
docker build -t my-app:v1 .
```

### Run Production Container

```bash
docker run -d \
  --name production-app \
  --restart unless-stopped \
  -p 3000:3000 \
  my-app:v1
```

For production databases, use persistent storage, backups, access controls, and appropriate monitoring.

---

# 40. Docker with CI/CD

Docker can be integrated into CI/CD pipelines.

CI/CD stands for:

- Continuous Integration
- Continuous Delivery
- Continuous Deployment

A typical pipeline:

```text
Developer
    |
    |
Git Push
    |
    |
GitHub Repository
    |
    |
GitHub Actions
    |
    |
Run Tests
    |
    |
Build Docker Image
    |
    |
Push to Registry
    |
    |
Deploy to VPS
```

### Example GitHub Actions Workflow

File:

```text
.github/workflows/docker.yml
```

```yaml
name: Docker Build

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Setup Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build Docker Image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: false
          tags: my-app:latest
```

This example builds an image. A production workflow can additionally run tests, authenticate to a registry, push the image, and deploy it.

---

# 41. Docker with Kubernetes

Docker and Kubernetes are commonly discussed together in container-based infrastructure.

Docker is used to build and package container images.

Kubernetes is a container orchestration platform that manages containerized applications across clusters.

### Kubernetes Responsibilities

- Container Orchestration
- Scaling
- Load Balancing
- Service Discovery
- Rolling Updates
- Self-Healing
- Deployment Management

### Architecture

```text
              Kubernetes Cluster
                       |
                ----------------
                |              |
              Node 1         Node 2
                |              |
             --------       --------
             |      |       |      |
           Pod 1  Pod 2   Pod 3  Pod 4
             |      |       |      |
          Container Container Container
```

Modern Kubernetes generally uses CRI-compatible runtimes such as containerd or CRI-O rather than Docker Engine directly.

Docker-built images can still be used in Kubernetes.

---

# 42. Docker Troubleshooting

## Problem 1: Docker Daemon Not Running

Error:

```text
Cannot connect to the Docker daemon
```

Solution:

```bash
sudo systemctl start docker
```

## Problem 2: Port Already in Use

Error:

```text
Bind for 0.0.0.0:3000 failed: port is already allocated
```

Solution:

```bash
docker ps
```

Find the conflicting container or use another host port.

```bash
docker run -p 3001:3000 my-app
```

## Problem 3: Container Exits Immediately

Check logs:

```bash
docker logs my-container
```

Inspect container:

```bash
docker inspect my-container
```

## Problem 4: Image Not Found

Pull the image:

```bash
docker pull node:22
```

## Problem 5: Database Connection Failed

Check:

- Database container status
- Database credentials
- Docker network
- Database hostname
- Database port
- Database health

## Problem 6: Permission Denied

Check file ownership and permissions.

```bash
ls -la
```

Avoid solving permission issues by running every container as root.

---

# 43. Docker Best Practices

1. Use official and trusted base images.
2. Prefer specific image versions.
3. Use multi-stage builds.
4. Create a proper .dockerignore file.
5. Avoid running containers as root.
6. Never hardcode passwords or API keys.
7. Use Docker Volumes for persistent data.
8. Use Docker Compose for local multi-service applications.
9. Configure health checks.
10. Monitor container resources.
11. Keep Docker Images small.
12. Use meaningful container names.
13. Implement automated image scanning.
14. Keep application dependencies updated.
15. Use CI/CD for automated deployments.
16. Configure database backups.
17. Avoid unnecessary exposed ports.
18. Use dedicated Docker networks.
19. Configure restart policies appropriately.
20. Test production images before deployment.

---

# 44. Important Docker Commands

## Container Commands

```bash
docker ps
docker ps -a
docker run nginx
docker start container-name
docker stop container-name
docker restart container-name
docker rm container-name
docker exec -it container-name sh
docker logs container-name
docker inspect container-name
docker stats
```

## Image Commands

```bash
docker images
docker pull nginx
docker push username/image
docker build -t my-app .
docker rmi image-name
docker image prune
```

## Volume Commands

```bash
docker volume create my-volume
docker volume ls
docker volume inspect my-volume
docker volume rm my-volume
docker volume prune
```

## Network Commands

```bash
docker network create my-network
docker network ls
docker network inspect my-network
docker network connect my-network container-name
docker network disconnect my-network container-name
docker network rm my-network
```

## Docker Compose Commands

```bash
docker compose up
docker compose up -d
docker compose down
docker compose ps
docker compose logs
docker compose logs -f
docker compose restart
docker compose build
docker compose up --build
docker compose exec backend sh
```

## System Cleanup

```bash
docker system df
docker system prune
docker system prune -a
```

Be careful with cleanup commands because they can remove unused resources needed by other projects.

---

# 45. Docker Learning Roadmap

Follow this learning sequence to understand Docker from beginner to advanced level.

## Level 1: Fundamentals

Learn:

- What is Docker?
- Containerization
- Virtualization
- Docker Architecture
- Docker Engine
- Docker Images
- Docker Containers
- Docker Hub

## Level 2: Docker Commands

Practice:

- docker pull
- docker run
- docker ps
- docker stop
- docker start
- docker rm
- docker logs
- docker exec
- docker inspect

## Level 3: Dockerfile

Learn:

- FROM
- WORKDIR
- COPY
- ADD
- RUN
- CMD
- ENTRYPOINT
- EXPOSE
- ENV
- ARG
- USER
- HEALTHCHECK

## Level 4: Storage and Networking

Learn:

- Docker Volumes
- Bind Mounts
- Bridge Networks
- Host Networks
- Container Communication
- Persistent Storage

## Level 5: Docker Compose

Practice:

- YAML Configuration
- Multiple Containers
- Service Dependencies
- Environment Variables
- Networks
- Volumes
- Health Checks

## Level 6: Application Dockerization

Build Docker Images for:

- Node.js
- React
- Next.js
- PostgreSQL
- MongoDB
- Redis
- Express.js
- Hono.js

## Level 7: Advanced Docker

Learn:

- Multi-Stage Builds
- BuildKit
- Docker Layer Caching
- Image Optimization
- Docker Security
- Resource Limits
- Health Checks
- Private Registries

## Level 8: DevOps and Production

Learn:

- Docker with GitHub Actions
- CI/CD Pipelines
- Docker on Linux VPS
- Nginx Reverse Proxy
- SSL Configuration
- Container Monitoring
- Docker with Kubernetes

---

# 46. Practical Projects

Build these projects to gain hands-on Docker experience.

### Project 1: Node.js Docker Application

Create a simple Express application and run it inside a Docker container.

### Project 2: Node.js + PostgreSQL

Create a backend application connected to a PostgreSQL Docker container.

### Project 3: Node.js + Redis

Implement caching using Redis inside Docker.

### Project 4: MERN Stack with Docker

Run these services:

- React Frontend
- Node.js Backend
- MongoDB Database

Use Docker Compose to manage everything.

### Project 5: Full-Stack Production Application

Create a production-ready architecture containing:

- Next.js Frontend
- Hono.js Backend
- PostgreSQL Database
- Redis Cache
- Nginx Reverse Proxy
- Docker Compose
- Environment Variables
- Persistent Volumes
- Health Checks

### Project 6: Automated Docker Deployment

Create a CI/CD pipeline using GitHub Actions that builds Docker images and deploys them to a Linux VPS.

---

# 47. Important Official Resources

Learn Docker using its official documentation.

- Docker Official Website: https://www.docker.com/
- Docker Documentation: https://docs.docker.com/
- Docker Get Started: https://docs.docker.com/get-started/
- Docker Hub: https://hub.docker.com/
- Dockerfile Reference: https://docs.docker.com/reference/dockerfile/
- Docker Compose Documentation: https://docs.docker.com/compose/
- Docker Networking: https://docs.docker.com/engine/network/
- Docker Volumes: https://docs.docker.com/engine/storage/volumes/
- Docker Security: https://docs.docker.com/engine/security/

---

# Conclusion

Docker is an essential technology in modern software development and DevOps.

It simplifies application packaging, development, testing, deployment, and infrastructure management.

For Full-Stack Developers, understanding Docker is particularly important because modern applications commonly depend on multiple services such as Node.js, PostgreSQL, MongoDB, Redis, Nginx, and background workers.

Master Docker fundamentals first, then practice Dockerfiles, Volumes, Networking, and Docker Compose. Finally, move towards production deployment, CI/CD, and Kubernetes.