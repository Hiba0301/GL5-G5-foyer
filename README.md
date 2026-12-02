# GL5-G5-foyer

# Foyer Management Platform – CI/CD & Kubernetes Deployment

A cloud-native deployment project focused on containerizing, automating, deploying, and monitoring a multi-component Foyer Management application using DevOps practices and Kubernetes.

## Project Overview

This project aims to automate the build and deployment lifecycle of a Foyer Management application through a CI/CD pipeline and containerized infrastructure.

It combines application deployment, infrastructure provisioning, orchestration, and monitoring to provide a structured and repeatable deployment workflow.

The application consists of a backend service, a frontend application, and a MySQL database, deployed as separate components.

## Architecture

The project follows a containerized architecture:

- **Frontend:** Web application container.
- **Backend:** Java application built with Maven.
- **Database:** MySQL 8.0.
- **Containerization:** Docker.
- **Orchestration:** Kubernetes.
- **CI/CD:** Jenkins.
- **Infrastructure as Code:** Terraform.
- **Monitoring:** Prometheus.

### Architecture Diagram

```mermaid
flowchart TD
    A[Developer] --> B[Git Repository]
    B --> C[Jenkins CI/CD Pipeline]

    C --> D[Maven Build]
    D --> E[JUnit Tests]
    E --> F[SonarQube Analysis]
    F --> G[Nexus Repository]

    G --> H[Docker Image]
    H --> I[Kubernetes Deployment]

    I --> J[Frontend]
    I --> K[Backend]
    I --> L[MySQL Database]

    K --> M[Prometheus Monitoring]
```

## Technologies & Tools

| Category | Technologies |
|---|---|
| CI/CD | Jenkins |
| Build & Testing | Maven, JUnit |
| Code Quality | SonarQube |
| Artifact Management | Nexus |
| Containerization | Docker |
| Orchestration | Kubernetes |
| Infrastructure as Code | Terraform |
| Cloud | AWS / Amazon EKS |
| Monitoring | Prometheus |
| Version Control | Git, GitHub |
| Database | MySQL |

## Key Implementations

### 1. CI/CD Pipeline Automation

Implemented a Jenkins pipeline to automate the application delivery process, including:

- Git repository checkout.
- Maven application build.
- Automated unit testing with JUnit.
- Static code analysis using SonarQube.
- Artifact publishing to Nexus Repository.

### 2. Containerization

- Created Docker images for application components.
- Defined container configurations using Dockerfiles.
- Prepared application services for deployment in a containerized environment.

### 3. Kubernetes Deployment

- Defined Kubernetes Deployment resources for application components.
- Configured Kubernetes Services to enable communication and expose application services.
- Deployed the backend, frontend, and MySQL database as separate workloads.

### 4. Cloud Infrastructure Provisioning

Used Terraform to automate the provisioning of AWS infrastructure and support application deployment on Amazon EKS.

### 5. Monitoring

Configured Prometheus to scrape application metrics through the Spring Boot Actuator Prometheus endpoint.

The monitoring configuration defines scrape targets for Prometheus and the application service.

## Repository Structure

```text
GL5-G5-foyer/
│
├── frontend/               # Frontend application
├── src/                    # Backend source code
├── terraform/              # Infrastructure as Code
│
├── Dockerfile              # Application container configuration
├── Jenkinsfile             # CI/CD pipeline definition
├── deployment.yaml         # Kubernetes deployments
├── deployment-test.yaml    # Additional deployment configuration
├── service.yaml             # Kubernetes services
├── prometheus.yml           # Prometheus scrape configuration
│
├── pom.xml                  # Maven configuration
└── README.md
```

## Learning Outcomes

This project provided practical experience in:

- Designing and implementing CI/CD workflows.
- Automating application builds and testing.
- Containerizing application components.
- Deploying multi-component applications on Kubernetes.
- Provisioning cloud infrastructure using Terraform.
- Configuring application monitoring with Prometheus.
- Understanding the relationship between CI/CD, infrastructure automation, orchestration, and observability.

## Future Improvements

Potential extensions to this project include:

- Implementing progressive delivery using Argo Rollouts.
- Configuring Canary deployments to gradually introduce new application versions.
- Defining Prometheus-based analysis metrics and failure thresholds.
- Automating rollback to the last stable version when deployment metrics indicate service degradation.

These extensions would strengthen deployment reliability and introduce automated release management.

---

**Project Type:** Academic Team Project  
**Domain:** Cloud Computing, DevOps & Cloud Native Engineering  
**Repository:** [GitHub – GL5-G5-foyer](https://github.com/Hiba0301/GL5-G5-foyer)
