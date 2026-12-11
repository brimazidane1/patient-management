# 🏥 Patient Management System — Enterprise Microservices

A production-grade, event-driven Patient Management System built from scratch with **Java 21**, **Spring Boot**, **gRPC**, **Apache Kafka**, **Docker**, and **AWS Infrastructure as Code (CDK & CloudFormation via LocalStack)**.

---

## 📑 Table of Contents
- [System Architecture](#-system-architecture)
- [Microservices & Modules Overview](#-microservices--modules-overview)
- [Tech Stack & Tools](#-tech-stack--tools)
- [Prerequisites](#-prerequisites)
- [Local Development Setup (Docker)](#-local-development-setup-docker)
  - [1. Create Internal Network](#1-create-internal-network)
  - [2. Build Microservice Docker Images](#2-build-microservice-docker-images)
  - [3. Run Databases & Kafka Broker](#3-run-databases--kafka-broker)
  - [4. Run Microservices](#4-run-microservices)
- [Environment Variables Reference](#-environment-variables-reference)
- [API Documentation & Endpoints](#-api-documentation--endpoints)
- [Running Automated Integration Tests](#-running-automated-integration-tests)
- [Cloud Deployment (AWS / LocalStack)](#-cloud-deployment-aws--localstack)
- [Troubleshooting](#-troubleshooting)

---

## 🏗️ System Architecture

All external client requests enter through a single entry point (**API Gateway**), which validates JWT tokens via the **Auth Service** before routing traffic to internal microservices. Inter-service communication uses **gRPC** for synchronous operations and **Apache Kafka** for asynchronous event streaming.

```text
                        [External Client / REST Assured]
                                       │
                                       ▼
                     [Application Load Balancer (ALB)] (AWS / LocalStack)
                                       │
                                       ▼
                   [API Gateway] (Spring Cloud Gateway :4004)
                     │                                     │
      (JWT Validation / /auth/**)                 (/api/patients/**)
                     │                                     │
                     ▼                                     ▼
        [Auth Service] (:4005)                 [Patient Service] (:4000)
                     │                             │       │       │
                     ▼                             │       │       │
         [PostgreSQL (auth-db)]                    │       │       │
                                                   │       │       │
                      ┌────────────────────────────┘       │       └────────────────────────┐
                      ▼                                    ▼                                ▼
          [PostgreSQL (patient-db)]          (gRPC / Protobuf :9001)           (Apache Kafka Topic: "patient")
                                                           │                                │
                                                           ▼                                ▼
                                             [Billing Service] (:4001)         [Analytics Service] (:4002)
```

---

## 🧩 Microservices & Modules Overview

| Module | Internal Port | Host Port (Dev) | Responsibility |
| :--- | :--- | :--- | :--- |
| **`api-gateway`** | `4004` | `4004` | Single entry point, request routing, path rewriting, and custom `JwtValidationGatewayFilterFactory`. |
| **`auth-service`** | `4005` | *(Internal)* | User authentication (`POST /login`), BCrypt password verification, JWT generation, and token validation (`GET /validate`). |
| **`patient-service`** | `4000` | *(Internal)* | Core CRUD REST APIs for patient records, validation groups, gRPC client, and Kafka event producer. |
| **`billing-service`** | `4001` (HTTP)<br>`9001` (gRPC) | `4001` / `9001` | High-performance synchronous gRPC server to initialize patient billing accounts upon registration. |
| **`analytics-service`** | `4002` | `4002` | Event-driven Kafka consumer listening to the `patient` topic and deserializing Protobuf byte arrays. |
| **`integration-tests`** | — | — | Standalone JUnit 5 + REST Assured test suite verifying end-to-end Auth and Patient flows through the API Gateway. |
| **`infrastructure`** | — | — | AWS CDK (Java) project generating CloudFormation templates for VPC, RDS, MSK, ECS Fargate, and ALB. |

---

## 🛠️ Tech Stack & Tools

* **Language & Framework:** Java 21 (LTS), Spring Boot 3.x, Spring WebFlux, Spring Data JPA, Spring Security
* **Communication Protocols:** REST (JSON), gRPC (HTTP/2 + Protocol Buffers), Apache Kafka
* **Databases:** PostgreSQL 17, H2 In-Memory DB (initial prototyping)
* **API Documentation:** SpringDoc OpenAPI 3 / Swagger UI
* **Testing:** JUnit 5 (Jupiter), REST Assured, Hamcrest
* **Containerization & Cloud:** Docker, AWS CDK (Java), AWS CloudFormation, LocalStack, AWS CLI v2

---

## 📋 Prerequisites

Ensure the following tools are installed on your machine:
1. **JDK 21** (`java --version`)
2. **Maven 3.9++**
3. **Docker Desktop** (must be running before executing containers)
4. **LocalStack Desktop / CLI** (with Hobby/Pro Auth Token for ECS, RDS, and MSK simulation)
5. **AWS CLI v2** (`aws --version`)
6. **Git Bash** (recommended for Windows users to execute `.sh` scripts)

---

## 🚀 Local Development Setup (Docker)

### 1. Create Internal Network
Create a dedicated bridge network so containers can resolve each other by container name:
```bash
docker network create internal
```

### 2. Build Microservice Docker Images
Run the following commands from the root `patient-management` directory to build all images using multi-stage Maven builds:
```bash
docker build -t patient-service:latest ./patient-service
docker build -t billing-service:latest ./billing-service
docker build -t analytics-service:latest ./analytics-service
docker build -t auth-service:latest ./auth-service
docker build -t api-gateway:latest ./api-gateway
```

### 3. Run Databases & Kafka Broker

**Start Patient Service PostgreSQL Database (`patient-service-db`):**
```bash
docker run -d \
  --name patient-service-db \
  --network internal \
  -p 5000:5432 \
  -e POSTGRES_USER=admin_user \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=db \
  -v ~/db_volumes/patient-service-db:/var/lib/postgresql/data \
  postgres:latest
```

**Start Auth Service PostgreSQL Database (`auth-service-db`):**
```bash
docker run -d \
  --name auth-service-db \
  --network internal \
  -p 5001:5432 \
  -e POSTGRES_USER=admin_user \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=db \
  -v ~/db_volumes/auth-service-db:/var/lib/postgresql/data \
  postgres:latest
```

**Start Apache Kafka Broker (`kafka` in KRaft mode):**
```bash
docker run -d \
  --name kafka \
  --network internal \
  -p 9092:9092 \
  -p 9094:9094 \
  -e KAFKA_CFG_NODE_ID=0 \
  -e KAFKA_CFG_PROCESS_ROLES=controller,broker \
  -e KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=0@kafka:9093 \
  -e KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093,EXTERNAL://:9094 \
  -e KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://kafka:9092,EXTERNAL://localhost:9094 \
  -e KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=CONTROLLER:PLAINTEXT,EXTERNAL:PLAINTEXT,PLAINTEXT:PLAINTEXT \
  -e KAFKA_CFG_CONTROLLER_LISTENER_NAMES=CONTROLLER \
  -e KAFKA_CFG_INTER_BROKER_LISTENER_NAME=PLAINTEXT \
  apache/kafka:latest
```

### 4. Run Microservices

**1. Billing Service (`billing-service`):**
```bash
docker run -d \
  --name billing-service \
  --network internal \
  -p 4001:4001 \
  -p 9001:9001 \
  billing-service:latest
```

**2. Analytics Service (`analytics-service`):**
```bash
docker run -d \
  --name analytics-service \
  --network internal \
  -p 4002:4002 \
  -e SPRING_KAFKA_BOOTSTRAP_SERVERS=kafka:9092 \
  analytics-service:latest
```

**3. Auth Service (`auth-service`) — *Internal only, accessed via API Gateway*:**
```bash
docker run -d \
  --name auth-service \
  --network internal \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://auth-service-db:5432/db \
  -e SPRING_DATASOURCE_USERNAME=admin_user \
  -e SPRING_DATASOURCE_PASSWORD=password \
  -e SPRING_JPA_HIBERNATE_DDL_AUTO=update \
  -e SPRING_SQL_INIT_MODE=always \
  -e JWT_SECRET=Y2hhbmdlbWV0b2F2ZXJ5c2VjdXJlYW5kbG9uZ3NlY3JldGtleWZvcnRlc3Rpbmc= \
  auth-service:latest
```

**4. Patient Service (`patient-service`) — *Internal only, accessed via API Gateway*:**
```bash
docker run -d \
  --name patient-service \
  --network internal 
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://patient-service-db:5432/db 
  -e SPRING_DATASOURCE_USERNAME=admin_user 
  -e SPRING_DATASOURCE_PASSWORD=password 
  -e SPRING_JPA_HIBERNATE_DDL_AUTO=update 
  -e SPRING_SQL_INIT_MODE=always 
  -e BILLING_SERVICE_ADDRESS=billing-service 
  -e BILLING_SERVICE_GRPC_PORT=9001 
  -e SPRING_KAFKA_BOOTSTRAP_SERVERS=kafka:9092 
  patient-service:latest
```

5. **API Gateway (`api-gateway`) — Public Entry Point:**
   ```bash
   docker run -d \
     --name api-gateway \
     --network internal \
     -p 4004:4004 \
     -e AUTH_SERVICE_URL=http://auth-service:4005 \
     api-gateway:latest
   ```

---

## ⚙️ Environment Variables Reference

### `patient-service`

| Variable | Local Docker Value | LocalStack / AWS Value | Description |
| :--- | :--- | :--- | :--- |
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://patient-service-db:5432/db` | `jdbc:postgresql://<rds-endpoint>:<port>/patient-service-db` | PostgreSQL JDBC connection URL. |
| `SPRING_DATASOURCE_USERNAME` | `admin_user` | `admin_user` | Database username. |
| `SPRING_DATASOURCE_PASSWORD` | `password` | *(Injected from AWS Secrets Manager)* | Database password. |
| `SPRING_JPA_HIBERNATE_DDL_AUTO` | `update` | `update` | Auto-updates DB schema from JPA entities. |
| `SPRING_SQL_INIT_MODE` | `always` | `always` | Executes `data.sql` seed script on startup. |
| `BILLING_SERVICE_ADDRESS` | `billing-service` | `host.docker.internal` | Hostname of the Billing gRPC server. |
| `BILLING_SERVICE_GRPC_PORT` | `9001` | `9001` | Port of the Billing gRPC server. |
| `SPRING_KAFKA_BOOTSTRAP_SERVERS` | `kafka:9092` | `localhost.localstack.cloud:5410,...` | Kafka broker connection address. |

### `auth-service`

| Variable | Local Docker Value | LocalStack / AWS Value | Description |
| :--- | :--- | :--- | :--- |
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://auth-service-db:5432/db` | `jdbc:postgresql://<rds-endpoint>:<port>/auth-service-db` | Auth PostgreSQL JDBC URL. |
| `SPRING_DATASOURCE_USERNAME` | `admin_user` | `admin_user` | Database username. |
| `SPRING_DATASOURCE_PASSWORD` | `password` | *(Injected from AWS Secrets Manager)* | Database password. |
| `SPRING_JPA_HIBERNATE_DDL_AUTO` | `update` | `update` | Auto-creates `users` table. |
| `SPRING_SQL_INIT_MODE` | `always` | `always` | Seeds default admin user (`testuser@test.com`). |
| `JWT_SECRET` | `<Base64-Encoded-256bit-Secret>` | `<Base64-Encoded-256bit-Secret>` | Secret key used to sign and verify JWTs. |

### `analytics-service`

| Variable | Local Docker Value | LocalStack / AWS Value | Description |
| :--- | :--- | :--- | :--- |
| `SPRING_KAFKA_BOOTSTRAP_SERVERS` | `kafka:9092` | `localhost.localstack.cloud:5410,...` | Kafka broker address for consumer group `analytics-service`. |

### `api-gateway`

| Variable | Local Docker Value | LocalStack / AWS Value | Description |
| :--- | :--- | :--- | :--- |
| `AUTH_SERVICE_URL` | `http://auth-service:4005` | `http://host.docker.internal` | Base URL used by `JwtValidationGatewayFilterFactory`. |
| `SPRING_PROFILES_ACTIVE` | *(default)* | `prod` | Switches routing rules to `application-prod.yml`. |

---

## 📖 API Documentation & Endpoints

All requests are routed through the API Gateway (`http://localhost:4004`):

### Authentication Endpoints (Public)

* **Login & Obtain JWT:** `POST http://localhost:4004/auth/login`
  ```json
  {
    "email": "testuser@test.com",
    "password": "password123"
  }
  ```
* **Validate Token:** `GET http://localhost:4004/auth/validate` *(Header: `Authorization: Bearer <token>`)*

### Patient Endpoints (Protected — Requires `Authorization: Bearer <token>`)

* **Get All Patients:** `GET http://localhost:4004/api/patients`
* **Create Patient:** `POST http://localhost:4004/api/patients` *(Triggers Billing gRPC + Kafka `PATIENT_CREATED` event)*
  ```json
  {
    "name": "John Doe",
    "email": "john.doe@example.com",
    "address": "123 Main Street",
    "dateOfBirth": "1995-09-09",
    "registeredDate": "2025-01-15"
  }
  ```
* **Update Patient:** `PUT http://localhost:4004/api/patients/{id}`
* **Delete Patient:** `DELETE http://localhost:4004/api/patients/{id}`

### OpenAPI / Swagger Specs

* **Patient Service OpenAPI JSON:** `GET http://localhost:4004/api-docs/patients`
* **Auth Service OpenAPI JSON:** `GET http://localhost:4004/api-docs/auth`

---

## 🧪 Running Automated Integration Tests

1. Ensure `auth-service-db`, `auth-service`, `patient-service-db`, `patient-service`, and `api-gateway` containers are running.
2. Execute the REST Assured test suite from the `integration-tests` module:
   ```bash
   cd integration-tests
   mvn test
   ```

---

## ☁️ Cloud Deployment (AWS / LocalStack)

The `infrastructure` module uses AWS CDK (Java) to synthesize a CloudFormation template (`cdk.out/localstack.template.json`) containing a VPC, 2 RDS PostgreSQL instances with TCP health checks, an MSK Kafka cluster, an ECS Fargate cluster, and an Application Load Balancer.

### Step 1: Start LocalStack & Configure AWS CLI

1. Start LocalStack Desktop (or CLI) with your Hobby/Pro `LOCALSTACK_AUTH_TOKEN`.
2. Configure dummy credentials for AWS CLI:
   ```bash
   aws configure
   # AWS Access Key ID: test
   # AWS Secret Access Key: test
   # Default region name: us-east-1
   # Default output format: json
   ```

### Step 2: Synthesize the CloudFormation Template

Run the `LocalStack.java` main class inside the `infrastructure` module (via IntelliJ IDEA or Maven) to generate `infrastructure/cdk.out/localstack.template.json`.

### Step 3: Deploy Stack via Script

Navigate to the `infrastructure` directory and run `localstack-deploy.sh`:
```bash
cd infrastructure
chmod +x localstack-deploy.sh
./localstack-deploy.sh
```

What `localstack-deploy.sh` executes:
```bash
#!/bin/bash
set -e # Stops the script if any command fails

aws --endpoint-url=http://localhost:4566 cloudformation delete-stack \
  --stack-name patient-management

aws --endpoint-url=http://localhost:4566 cloudformation deploy \
  --stack-name patient-management \
  --template-file "./cdk.out/localstack.template.json"

aws --endpoint-url=http://localhost:4566 elbv2 describe-load-balancers \
  --query "LoadBalancers[0].DNSName" --output text
```
Once complete, use the printed ALB DNS URL (e.g., `http://<alb-dns>:4004/auth/login`) to interact with the deployed stack.

---

## 🔧 Troubleshooting

* **gRPC / Protobuf classes not found in IntelliJ:** Run `mvn clean compile` on the service, then right-click `target/generated-sources/protobuf/java` and `grpc-java` → **Mark Directory as** → **Generated Sources Root**.
* **`localstack-deploy.sh` fails on Windows:** Ensure the file uses **LF** line endings (not CRLF) and run it inside **Git Bash**.
* **LocalStack CloudFormation stack stuck:** Open **LocalStack Desktop** → **Resource Browser** → **CloudFormation**, select the `patient-management` stack, and click **Remove Selected** (or restart the LocalStack container).

---

## 🙏 Acknowledgments

Built while following the enterprise microservices course by **Chris Blakely**.
