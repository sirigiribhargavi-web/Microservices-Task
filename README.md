# Docker Containerization Microservices Application

## Project Overview

This project focuses on running a Node.js microservices application in Docker containers.

The application has four independent services: User, Product, Order, and Gateway. Each service has its own Dockerfile, which is used to create an individual Docker image.

Docker Compose brings all four services together and manages their execution. A common bridge network is configured so that the services can communicate with each other.

## Application Components

| Service | Port | Description |
|---|---:|---|
| User Service | 3000 | Handles user-related operations |
| Product Service | 3001 | Handles product-related operations |
| Order Service | 3002 | Handles order-related operations |
| Gateway Service | 3003 | Routes requests to the respective services |

## Tools and Technologies

- Node.js 20 Alpine
- Express.js
- Docker
- Docker Compose
- Docker Bridge Network

## Folder Layout

```text
Microservices-Task/
│
├── Microservices/
│   ├── user-service/
│   │   ├── Dockerfile
│   │   ├── app.js
│   │   └── package.json
│   │
│   ├── product-service/
│   │   ├── Dockerfile
│   │   ├── app.js
│   │   └── package.json
│   │
│   ├── order-service/
│   │   ├── Dockerfile
│   │   ├── app.js
│   │   └── package.json
│   │
│   ├── gateway-service/
│   │   ├── Dockerfile
│   │   ├── app.js
│   │   └── package.json
│   │
│   └── docker-compose.yml
│
├── README.md
└── LICENSE
```

## Docker Implementation

A separate Dockerfile is maintained for each microservice.

The Docker configuration follows these steps:

1. Selects Node.js 20 Alpine as the base image.
2. Creates `/app` as the working directory.
3. Copies the package configuration files.
4. Installs the required npm dependencies.
5. Copies the service application code into the image.
6. Exposes the port used by the service.
7. Starts the application using the npm start command.

This approach keeps the services independent and allows each service to be built into its own Docker image.

## Starting the Application

### Requirements

Before starting, ensure Docker Desktop is installed and running.

### 1. Open the project directory

Navigate to the `Microservices` directory, where the Docker Compose file is available.

### 2. Build and start the containers

Run:

```bash
docker compose up --build
```

This command builds the images and starts all four services.

To run the containers in the background:

```bash
docker compose up --build -d
```

### 3. Confirm container status

```bash
docker ps
```

Verify that the User, Product, Order, and Gateway containers are running.

### 4. View application logs

```bash
docker compose logs <service-name>
```

For individual service logs:

```bash
docker compose logs user-service
docker compose logs product-service
docker compose logs order-service
docker compose logs gateway-service
```

## Testing the Services

Once the containers are running, the services can be accessed through their mapped localhost ports.

### User Service

```bash
curl http://localhost:3000/users
```

### Product Service

```bash
curl http://localhost:3001/products
```

### Order Service

```bash
curl http://localhost:3002/orders
```

### Gateway Service

The Gateway exposes routes for accessing the downstream services.

```bash
curl http://localhost:3003/api/users
```

```bash
curl http://localhost:3003/api/products
```

```bash
curl http://localhost:3003/api/orders
```

These requests can be used to verify the individual services and the Gateway integration.

## How the Services Communicate

A shared Docker bridge network named `microservices-network` is used for communication between the containers.

The Gateway Service connects to the User, Product, and Order services using their Compose service names.

This means the containers can communicate internally without requiring fixed container IP addresses.

The configured port mappings also allow requests to reach the services from the local machine.

## Troubleshooting

**Docker is not starting**

Check Docker Desktop and ensure the Docker Engine is running.

**A service is not accessible**

Check the container status and confirm that the correct port is mapped.

**A container exits after starting**

Check the application logs to identify startup errors:

```bash
docker compose logs <service-name>
```

**Changes are not reflected in the container**

Rebuild and restart the application:

```bash
docker compose up --build
```

**Services cannot communicate**

Verify that all services are connected to the `microservices-network` network and that the Gateway uses the correct service names and internal ports.

## Project Outcome

All four Node.js services have been configured with individual Dockerfiles and brought together using Docker Compose.

The Docker images were built successfully, and the containers were started and checked using Docker commands.

The application endpoints can be used to test the services locally, while the shared bridge network supports communication between the microservices.

This implementation provides practical experience with building Docker images, running containers, managing multiple services through Docker Compose, and configuring container networking.
