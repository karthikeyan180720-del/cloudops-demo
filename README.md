
# CloudOps Enterprise

### End-to-End AWS & DevOps Automation Project

A hands-on DevOps project demonstrating CI/CD automation, containerization, Kubernetes deployment, and AWS cloud infrastructure integration.

## Project Overview

CloudOps Enterprise automates application build, testing, Docker image creation, and Kubernetes deployment using Jenkins and DevOps tools.

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud | AWS EC2, IAM, VPC, ALB, S3 |
| CI/CD | Jenkins, GitHub Actions |
| Containers | Docker, Docker Hub |
| Orchestration | Kubernetes |
| Configuration Management | Ansible |
| Monitoring | AWS CloudWatch |
| Application | Node.js, Express |
| Version Control | Git, GitHub |

## CI/CD Pipeline

1. Developer pushes code to GitHub.
2. Jenkins checks out the source code.
3. Dependencies are installed.
4. Application tests are executed.
5. Docker image is built.
6. Docker image is pushed to Docker Hub.
7. Application is deployed to Kubernetes.
8. Deployment and application health are verified.
9. 
## Architecture Diagram

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[Jenkins CI/CD]
    C --> D[Install Dependencies]
    D --> E[Application Testing]
    E --> F[Docker Build]
    F --> G[Docker Hub]
    G --> H[Kubernetes Cluster]
    H --> I[Application Deployment]
    I --> J[Health Check]
```


## Project Structure

```text
cloudops-demo/
├── .github/workflows/
├── ansible/
├── k8s/
├── Dockerfile
├── Jenkinsfile
├── app.js
├── package.json
└── README.md
```

## Key Features

- Automated Jenkins CI/CD pipeline
- Docker image creation and publishing
- Kubernetes application deployment
- AWS cloud infrastructure integration
- Application health endpoint
- GitHub Actions OIDC testing

## Application Health Check

```text
GET /health
```

Expected response: Healthy application status.

## Repository

https://github.com/karthikeyan180720-del/cloudops-demo

## Developer

**S. Karthikeyan**

AWS & DevOps Engineer (Fresher)

BCA Graduate

GitHub: https://github.com/karthikeyan180720-del

Portfolio: https://karthikeyan180720-del.github.io/portfolio/

---

Learning | Building | Automating
