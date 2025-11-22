# Docker Jenkins Prometheus Grafana Pipeline

## Overview
This project sets up a CI/CD pipeline using Jenkins, Prometheus, and Grafana, all running on Alpine Linux in Docker containers.

## Deployment Instructions

1. Clone the repository:
   ```
   git clone <repository-url>
   cd docker-jenkins-prometheus-grafana
   ```

2. Build and start the services:
   ```
   docker-compose up --build
   ```

3. Access the services:
   - Jenkins: `http://localhost:8080`
   - Prometheus: `http://localhost:9090`
   - Grafana: `http://localhost:3000`

4. Configure Grafana to use Prometheus as a data source.

## Mermaid Flow Chart
```mermaid
graph TD;
    A[Start] --> B[Input Numbers];
    B --> C{Choose Operation};
    C -->|Add| D[Sum];
    C -->|Subtract| E[Difference];
    C -->|Multiply| F[Product];
    C -->|Divide| G[Quotient];
    D --> H[Output Result];
    E --> H;
    F --> H;
    G --> H;
    H --> A;
```

### Note
Make sure Docker and Docker Compose are installed on your machine before running the commands.