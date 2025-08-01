![Language](https://img.shields.io/badge/language-Java%20-blue.svg)
![Docker](https://img.shields.io/badge/docker-containerized-blue.svg)
![Docker Compose](https://img.shields.io/badge/docker--compose-multi--service-blue.svg)
![MySQL](https://img.shields.io/badge/database-MySQL%208.0-orange.svg)
![Spring Boot](https://img.shields.io/badge/technologies-Spring_boot%20-green.svg)
![Multi-Stage Build](https://img.shields.io/badge/build-multi--stage-purple.svg)

# Expenses-Tracker-WebApp - Containerized Solution

## Overview

A fully containerized expense tracking application built with Spring Boot and MySQL, demonstrating modern Docker practices including multi-stage builds, health checks, networking, and persistent volumes. This project showcases enterprise-ready containerization with Docker Compose orchestration for seamless development and deployment.

## Docker Architecture

```
┌─────────────────┐    ┌─────────────────┐
│   Spring Boot   │    │     MySQL       │
│  Container      │◀──▶│   Container     │
│  (Port 8080)    │    │  (Port 3307)    │
└─────────────────┘    └─────────────────┘
         │                       │
         └───────────────────────┘
                    │
            ┌─────────────────┐
            │  Docker Bridge  │
            │    Network      │
            │   (appbridge)   │
            └─────────────────┘
```

## Container Stack

### Application Container

- **Base Image**: `openjdk:17-jdk-alpine`
- **Build Strategy**: Multi-stage Maven build
- **Runtime**: Optimized Alpine Linux
- **Health Checks**: Spring Boot actuator endpoints
- **Security**: Non-root user execution

### Database Container

- **Image**: `mysql:8.0`
- **Persistent Storage**: Docker volumes
- **Health Monitoring**: mysqladmin ping checks
- **Network Isolation**: Custom bridge network

## Docker Features

### 🐳 Multi-Stage Build

```dockerfile
# Build stage
FROM maven:3.8.4-openjdk-17 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn clean package -DskipTests

# Runtime stage
FROM openjdk:17-jdk-alpine
RUN addgroup -g 1001 -S appuser && adduser -S appuser -G appuser
COPY --from=build /app/target/*.jar app.jar
USER appuser
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

### 🔗 Service Orchestration

- **Docker Compose**: Multi-container setup
- **Service Discovery**: Container name resolution
- **Dependency Management**: Startup order control
- **Environment Configuration**: Externalized config

### 🛡️ Health Monitoring

- **MySQL Health Check**: Connection validation
- **Application Health**: Spring Boot actuator
- **Restart Policies**: Automatic recovery
- **Resource Limits**: Memory and CPU constraints

## Quick Start with Docker

### Prerequisites

- Docker 20.10+
- Docker Compose 2.0+
- Git

### 1. Clone & Start

```bash
# Clone repository
git clone https://github.com/your-username/expenses-tracker.git
cd expenses-tracker

# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Access application
open http://localhost:8080
```

### 2. Container Management

```bash
# Check container status
docker-compose ps

# View service logs
docker-compose logs mainapp
docker-compose logs mysql

# Stop services
docker-compose down

# Stop and remove volumes
docker-compose down -v
```

## Docker Commands Reference

### Building Images

```bash
# Build application image
docker build -t expenses-tracker:latest .

# Build with specific tag
docker build -t expenses-tracker:v1.0.0 .

# Build with no cache
docker build --no-cache -t expenses-tracker:latest .
```

### Running Containers

```bash
# Run application only (requires external MySQL)
docker run -d \
  --name expenses-app \
  -p 8080:8080 \
  -e SPRING_DATASOURCE_URL="jdbc:mysql://host.docker.internal:3306/expenses_tracker" \
  -e SPRING_DATASOURCE_USERNAME=root \
  -e SPRING_DATASOURCE_PASSWORD=Test@123 \
  expenses-tracker:latest

# Run MySQL container
docker run -d \
  --name mysql-db \
  -p 3307:3306 \
  -e MYSQL_ROOT_PASSWORD=Test@123 \
  -e MYSQL_DATABASE=expenses_tracker \
  -v mysql_data:/var/lib/mysql \
  mysql:8.0
```

### Development Mode

```bash
# Development with volume mounting
docker run -d \
  --name expenses-dev \
  -p 8080:8080 \
  -v $(pwd)/src:/app/src \
  -e SPRING_PROFILES_ACTIVE=dev \
  expenses-tracker:latest

# Hot reload development
docker-compose -f docker-compose.dev.yml up
```

## Container Configuration

### Environment Variables

```bash
# Database Configuration
SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/expenses_tracker?allowPublicKeyRetrieval=true&useSSL=false
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=Test@123

# Application Configuration
SPRING_PROFILES_ACTIVE=docker
SERVER_PORT=8080
SPRING_JPA_HIBERNATE_DDL_AUTO=update

# JVM Tuning
JAVA_OPTS="-Xmx512m -Xms256m"
```

### Volume Management

```bash
# List volumes
docker volume ls

# Inspect MySQL volume
docker volume inspect expenses-tracker-webapp_mysql-data

# Backup database
docker exec mysql2 mysqldump -uroot -pTest@123 expenses_tracker > backup.sql

# Restore database
docker exec -i mysql2 mysql -uroot -pTest@123 expenses_tracker < backup.sql
```

## Docker Networking

### Network Configuration

```yaml
networks:
  appbridge:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16
```

### Service Communication

```bash
# Test connectivity between containers
docker exec Expensetracker ping mysql

# Check network details
docker network inspect expenses-tracker-webapp_appbridge

# View container IPs
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' Expensetracker
```

## Health Checks & Monitoring

### Container Health Status

```bash
# Check health status
docker-compose ps
docker inspect --format='{{.State.Health.Status}}' mysql2

# View health check logs
docker inspect --format='{{range .State.Health.Log}}{{.Output}}{{end}}' mysql2
```

### Application Monitoring

```bash
# View application metrics
curl http://localhost:8080/actuator/health
curl http://localhost:8080/actuator/metrics

# Container resource usage
docker stats

# Container logs with timestamps
docker-compose logs -t -f Expensetracker
```

## Troubleshooting

### Common Issues

```bash
# Container won't start
docker-compose logs Expensetracker

# Database connection issues
docker exec Expensetracker ping mysql
docker exec mysql2 mysql -uroot -pTest@123 -e "SHOW DATABASES;"

# Port conflicts
docker-compose down
lsof -i :8080
lsof -i :3307

# Clean up everything
docker-compose down -v --rmi all
docker system prune -a
```

### Performance Tuning

```bash
# Limit container resources
docker run -m 512m --cpus="1.0" expenses-tracker:latest

# Monitor container performance
docker stats --no-stream
docker exec Expensetracker top
```

## Security Best Practices

### Container Security

- Non-root user execution
- Minimal base images (Alpine)
- Regular security updates
- Secret management via environment variables

### Network Security

- Custom bridge networks
- Port exposure minimization
- Internal service communication

## Technologies Used

- **Containerization**: Docker, Docker Compose
- **Application**: Java 17, Spring Boot, Spring Security
- **Database**: MySQL 8.0
- **Build**: Maven, Multi-stage builds
- **Monitoring**: Spring Boot Actuator, Health checks

## Features

- **Containerized Architecture**: Complete Docker-based deployment
- **Service Orchestration**: Multi-container setup with Docker Compose
- **Health Monitoring**: Automated health checks and restart policies
- **Persistent Storage**: Docker volumes for data persistence
- **Network Isolation**: Custom bridge network for security
- **Development Ready**: Hot-reload development environment

## ScreenShots

![Example Image](screenshots/1.png) <br>
![Example Image](screenshots/2-2.png) <br>
![Example Image](screenshots/3-3.png) <br>
![Example Image](screenshots/4-4.png) <br>
![Example Image](screenshots/5-5.png) <br>
![Example Image](screenshots/6-6.png) <br>
![Example Image](screenshots/7.png) <br>
![Example Image](screenshots/8.png) <br>

## Contributions

Contributions are welcome! Please ensure Docker-related changes include appropriate health checks and follow multi-stage build patterns.

## License

This project is licensed under the MIT License.

---

**🐳 Fully Containerized** | **🚀 Development Ready** | **📊 Health Monitored**
