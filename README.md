# Containerizing a Node.js Microservices Project with Docker Compose

## 1. Project Overview

This project focuses on containerizing a Node.js-based microservices application using Docker and Docker Compose.

The application consists of four independent services: User, Product, Order, and Gateway. Each service has its own Dockerfile, allowing it to be built and executed as an individual Docker container.

Docker Compose is used to manage all four services together. A shared Docker bridge network enables communication between the services using their respective service names.

## 2. Application Architecture

| Service | Port | Responsibility |
|---|---:|---|
| User Service | 3000 | Manages user-related operations |
| Product Service | 3001 | Manages product-related operations |
| Order Service | 3002 | Handles order-related operations |
| Gateway Service | 3003 | Acts as the entry point for API requests |

## 3. Technologies Used

- Node.js 20 Alpine
- Express.js
- Axios
- Docker
- Docker Compose
- Docker Bridge Networking
- Git and GitHub

## 4. Project Structure

```text
Microservices-Task/
│
├── Microservices/
│   │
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

## 5. Prerequisites

The following tools are required to run the application:

- Docker Desktop
- Docker Compose
- Git
- Node.js (optional for running services locally outside Docker)

Ensure that Docker Desktop is running before executing Docker commands.

## 6. Dockerfile Implementation

Each microservice has its own Dockerfile.

Node.js 20 Alpine is used as the base image to keep the application containers lightweight.

The Dockerfiles follow these steps:

1. Select Node.js 20 Alpine as the base image.
2. Set `/app` as the working directory.
3. Copy the package configuration files.
4. Install the required dependencies using `npm install`.
5. Copy the application source code into the container.
6. Expose the respective application port.
7. Start the application using `npm start`.

This approach allows each microservice to be built and maintained independently.

## 7. Docker Compose Configuration

A `docker-compose.yml` file is used to build and run all four microservices.

The configuration includes:

- Four application services.
- Individual Docker image builds using their respective Dockerfiles.
- Port mappings for accessing services through localhost.
- A shared Docker bridge network named `microservices-network`.
- Service dependencies where configured.

The shared network allows the Gateway Service to communicate with the User, Product, and Order services using Docker Compose service names rather than container IP addresses.

## 8. Building and Running the Application

### Step 1: Clone the Repository

```bash
git clone https://github.com/sirigiribhargavi-web/Microservices-Task.git
```

Navigate to the project directory:

```bash
cd Microservices-Task
```

### Step 2: Navigate to the Microservices Folder

The Docker Compose configuration is available inside the `Microservices` directory.

```bash
cd Microservices
```

### Step 3: Build Docker Images and Start Services

Execute:

```bash
docker compose up --build
```

This command builds the Docker images and starts all four microservices.

To run the containers in the background:

```bash
docker compose up --build -d
```

### Step 4: Verify Running Containers

```bash
docker ps
```

This displays the running containers, their status, and port mappings.

All four microservice containers should be running.

### Step 5: View Application Logs

To view logs from all services:

```bash
docker compose logs
```

To check individual service logs:

```bash
docker compose logs user-service
docker compose logs product-service
docker compose logs order-service
docker compose logs gateway-service
```

## 9. API Endpoints

The following endpoints are available for testing the application.

### User Service

**Base URL:** http://localhost:3000

Health Check:

```powershell
curl.exe http://localhost:3000/health
```

List Users:

```powershell
curl.exe http://localhost:3000/users
```

### Product Service

**Base URL:** http://localhost:3001

Health Check:

```powershell
curl.exe http://localhost:3001/health
```

List Products:

```powershell
curl.exe http://localhost:3001/products
```

### Order Service

**Base URL:** http://localhost:3002

Health Check:

```powershell
curl.exe http://localhost:3002/health
```

List Orders:

```powershell
curl.exe http://localhost:3002/orders
```

### Gateway Service

**Base URL:** http://localhost:3003

Health Check:

```powershell
curl.exe http://localhost:3003/health
```

The Gateway Service provides access to the downstream microservices through the following endpoints.

Get Users:

```powershell
curl.exe http://localhost:3003/api/users
```

Get Products:

```powershell
curl.exe http://localhost:3003/api/products
```

Get Orders:

```powershell
curl.exe http://localhost:3003/api/orders
```

## 10. Application Testing and Validation

After starting the containers, the application was tested using PowerShell and `curl.exe`.

The following checks were performed:

1. Verified the health endpoint of each microservice.
2. Retrieved user details from the User Service.
3. Retrieved product details from the Product Service.
4. Checked the Order Service response.
5. Verified the Gateway health endpoint.
6. Accessed User, Product, and Order APIs through the Gateway.

The Gateway API responses confirmed that requests could reach the respective downstream services.

The Order Service returned an empty array (`[]`) when no orders were available, which is a valid response for the current application data.

## 11. Docker Networking

All four microservices are connected through a custom Docker bridge network named `microservices-network`.

The Gateway Service communicates with the User, Product, and Order services using their Docker Compose service names.

This allows internal communication between containers without depending on dynamically assigned container IP addresses.

The configured port mappings also allow the services to be accessed from the local machine through localhost.

## 12. Troubleshooting

### Check Running Containers

```powershell
docker ps
```

### Check All Containers

```powershell
docker ps -a
```

### View Application Logs

```powershell
docker compose logs
```

### Check Logs for a Specific Service

```powershell
docker compose logs user-service
docker compose logs product-service
docker compose logs order-service
docker compose logs gateway-service
```

### Rebuild and Restart Services

```powershell
docker compose up --build
```

### Stop and Remove Containers

```powershell
docker compose down
```

### Check Available Docker Images

```powershell
docker images
```

### Common Issues

- **Docker Engine is not running:** Start Docker Desktop before executing Docker Compose commands.
- **Port already in use:** Check whether another application is using the required port.
- **Container exits unexpectedly:** Review the application logs to identify startup errors.
- **Service communication failure:** Verify that all services are connected to the shared Docker network.
- **Changes are not reflected:** Rebuild the Docker images using `docker compose up --build`.
- **PowerShell curl warning:** Use `curl.exe` instead of `curl` when executing API requests in Windows PowerShell.

## 13. Execution Screenshots

The following screenshots can be included as evidence of the implementation:

### Docker Containers

![Docker Containers](screenshots/docker-containers.png)

### Docker Desktop – Running Containers

![Docker Desktop Containers](screenshots/docker-desktop-containers.png)

### Health Checks & Gateway API Testing– All Four Services

![Health Checks](screenshots/health-checks.png)
   
These screenshots demonstrate the successful build, execution, and validation of the application.

## 14. Conclusion

The four Node.js microservices were successfully containerized using individual Dockerfiles and orchestrated through Docker Compose.

All four Docker images were built successfully, and the corresponding containers were started and verified.

The application was tested through individual service endpoints as well as the Gateway APIs.

This implementation provided practical experience with Docker image creation, container management, port mapping, Docker Compose orchestration, and communication between microservices using a shared Docker network.
