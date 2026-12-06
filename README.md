# Microservices Deployment Using Docker and Docker Compose
## 1. Project Overview

This project demonstrates the containerization of a Node.js-based microservices application using Docker and Docker Compose.

The application consists of four independent services: User, Product, Order, and Gateway. Each service has its own Dockerfile, and Docker Compose is used to build and run all services together.

A shared Docker bridge network enables communication between the services.

## 2. Application Architecture

| Service | Port | Responsibility |
|---|---:|---|
| User Service | 3000 | User management |
| Product Service | 3001 | Product management |
| Order Service | 3002 | Order management |
| Gateway Service | 3003 | Routes requests to other services |

## 3. Technologies Used

- Node.js 20 Alpine
- Express.js
- Axios
- Docker
- Docker Compose
- Docker Bridge Network
- Git and GitHub

## 4. Project Structure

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
├── Screenshots/
│   ├── docker_ContainersList.png
│   ├── docker-dektop-containers.png
│   └── gateway-service-status.png
│
├── README.md
├── LICENSE
└── .gitignore
```

## 5. Prerequisites

Ensure the following tools are installed:

- Docker Desktop
- Docker Compose
- Git

Docker Desktop should be running before executing the application.

## 6. Dockerfile Configuration

Each microservice has an individual Dockerfile using Node.js 20 Alpine as the base image.

The Dockerfiles perform the following operations:

1. Select the Node.js base image.
2. Set `/app` as the working directory.
3. Copy the package.json file.
4. Install dependencies using `npm install`.
5. Copy the application source code.
6. Expose the respective service port.
7. Start the application using `npm start`.

## 7. Building and Running the Application

### Step 1: Clone the Repository

```bash
git clone https://github.com/sirigiribhargavi-web/Microservices-Task.git
cd Microservices-Task
```

### Step 2: Navigate to the Microservices Directory

```bash
cd Microservices
```

### Step 3: Build and Start All Services

```bash
docker compose up --build
```

To run containers in the background:

```bash
docker compose up --build -d
```

### Step 4: Verify Running Containers

```bash
docker ps
```

All four microservice containers should appear with a running status.

### Step 5: View Application Logs

```bash
docker compose logs
```

To check an individual service:

```bash
docker compose logs user-service
```

Replace `user-service` with the required service name to view its logs.

## 8. API Testing

The following endpoints were tested using Windows PowerShell and `curl.exe`.

### User Service – Port 3000

```powershell
curl.exe http://localhost:3000/health
curl.exe http://localhost:3000/users
```

### Product Service – Port 3001

```powershell
curl.exe http://localhost:3001/health
curl.exe http://localhost:3001/products
```

### Order Service – Port 3002

```powershell
curl.exe http://localhost:3002/health
curl.exe http://localhost:3002/orders
```

### Gateway Service – Port 3003

```powershell
curl.exe http://localhost:3003/health
curl.exe http://localhost:3003/api/users
curl.exe http://localhost:3003/api/products
curl.exe http://localhost:3003/api/orders
```

All four health-check endpoints and the Gateway API endpoints were tested successfully.

The Order Service returned an empty array (`[]`) because no orders were available in the current application data.

## 9. Docker Networking

All four services are connected through a shared Docker bridge network named `microservices-network`.

The Gateway Service communicates with the User, Product, and Order services using their Docker Compose service names.

This allows containers to communicate internally without depending on container IP addresses.

The configured port mappings make the services accessible through localhost.

## 10. Troubleshooting

| Issue | Suggested Solution |
|---|---|
| Docker Engine not running | Start Docker Desktop |
| Port already in use | Check whether another application is using the port |
| Container exits unexpectedly | Check logs using `docker compose logs` |
| Services cannot communicate | Verify the shared Docker network configuration |
| Changes not reflected | Rebuild using `docker compose up --build` |
| PowerShell curl warning | Use `curl.exe` instead of `curl` |

Useful Docker commands:

```powershell
docker ps
docker ps -a
docker images
docker compose logs
docker compose down
```

## 11. Execution Screenshots

The following screenshots demonstrate the application execution and testing.

### Docker Containers – All Four Services Running

![Docker Containers](Screenshots/docker_ContainersList.png)

### Docker Desktop – Running Containers

![Docker Desktop Containers](Screenshots/docker-dektop-containers.png)

### Health Checks and Gateway API Testing

![Health Checks](Screenshots/gateway-service-status.png)

## 12. Conclusion

The four Node.js microservices were successfully containerized using individual Dockerfiles and orchestrated using Docker Compose.

All four containers were started and verified successfully. The application endpoints and Gateway integrations were also tested.

This project demonstrates practical implementation of Docker image creation, container management, port mapping, Docker Compose orchestration, and communication between microservices using a shared Docker network.
