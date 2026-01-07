# Security Audit Tracker

> **DevOps Exam 2025** - A comprehensive security audit management system

## Description

**TODO: Student - Add a brief description of what this application does and why it's useful**

The Security Audit Tracker is a web-based application designed for managing security audits and findings across an organization's IT infrastructure. It helps security teams track vulnerability assessments, penetration tests, compliance checks, and remediation efforts.

## Application Overview

This application consists of three main services:

- **Frontend** (Port 8080): User interface built with HTML/CSS/JavaScript
- **Backend API** (Port 3000): RESTful API built with Node.js and Express
- **Database**: PostgreSQL database for data persistence

## Architecture

**TODO: Student - Add an architecture diagram showing how the services interact**
**TODO: Student - Explain how the containerized services communicate with each other**

## Prerequisites

**TODO: Student - List all required tools and their versions**

Example:
- Docker Desktop (version X.X or higher)
- Kubernetes (version X.X or higher)
- kubectl CLI
- Git
- Node.js (for local development only)

## Local Development Setup

**TODO: Student - Add instructions for running the application locally without containers**

### 1. Clone the Repository

```bash
# TODO: Add git clone command with your repository URL
```

### 2. Install Dependencies

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

### 3. Configure Environment Variables

```bash
# TODO: Add instructions for setting up .env files
```

### 4. Set Up Database

**TODO: Student - Add instructions for setting up the PostgreSQL database locally**

### 5. Start the Application

**TODO: Student - Add commands to start all services locally**

## Docker Setup

**TODO: Student - Complete this section with your Docker implementation**

### Building Docker Images

**TODO: Add commands to build Docker images for each service**

```bash
# Example:
# docker build -t security-audit-frontend ./frontend
# docker build -t security-audit-backend ./backend
```

### Running with Docker Compose

**TODO: Create docker-compose.yml and add instructions**

```bash
# TODO: Add docker-compose up command
```

### Docker Image Optimization

**TODO: Student - Document your multi-stage build approach and image size optimizations**

## Kubernetes Deployment

**TODO: Student - Complete this section with your Kubernetes implementation**

### Prerequisites

**TODO: List Kubernetes cluster requirements**

### Deploying to Kubernetes

**TODO: Add commands to deploy all services to Kubernetes**

```bash
# Example:
# kubectl apply -f k8s/
```

### Kubernetes Resources Created

**TODO: List all Kubernetes resources (Deployments, Services, ConfigMaps, Secrets, PVCs, etc.)**

- [ ] Frontend Deployment
- [ ] Backend Deployment
- [ ] Database StatefulSet/Deployment
- [ ] Services (ClusterIP, NodePort, LoadBalancer)
- [ ] ConfigMaps for configuration
- [ ] Secrets for sensitive data
- [ ] PersistentVolumeClaims for database storage
- [ ] Ingress (if applicable)

### Accessing the Application

**TODO: Add instructions for accessing the application running in Kubernetes**

## CI/CD Pipeline

**TODO: Student - Document your GitHub Actions workflow**

### Automated Tests

**TODO: Explain what tests run in the pipeline**

### Build Process

**TODO: Explain how Docker images are built and pushed**

### Deployment Automation

**TODO: Explain how automated deployment works (if implemented)**

## Testing

**TODO: Student - Document how to run tests**

### Running Unit Tests

```bash
# Backend tests
cd backend
npm test
```

### Running Integration Tests

**TODO: Add integration test instructions if applicable**

## Monitoring & Health Checks

**TODO: Student - Document health check endpoints and monitoring approach**

### Health Check Endpoints

- Backend API: `http://localhost:3000/api/health`
- Backend Readiness: `http://localhost:3000/api/ready`
- Frontend: `http://localhost:8080/health`

**TODO: Explain how these are used in Kubernetes liveness and readiness probes**

## Environment Variables

**TODO: Student - Document all environment variables and their purposes**

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| TODO | TODO | TODO | TODO |

## API Documentation

See [docs/API.md](docs/API.md) for detailed API documentation.

## Troubleshooting

**TODO: Student - Add common issues and solutions**

### Common Issues

**Issue: Backend can't connect to database**
- TODO: Add solution

**Issue: Frontend can't reach backend API**
- TODO: Add solution

## Git Workflow & Branching Strategy

**TODO: Student - Document your branching strategy and branch protection rules**

### Branch Protection

**TODO: Explain what branch protection rules you've implemented on main/master**

### Pull Request Process

**TODO: Explain your PR workflow**

## Project Structure

```
security-audit-tracker/
├── frontend/           # Frontend service
│   ├── public/        # Static files (HTML, CSS, JS)
│   ├── server.js      # Express server for serving frontend
│   └── package.json
├── backend/           # Backend API service
│   ├── src/          # Source code
│   │   ├── server.js # Main API server
│   │   └── database.js # Database connection
│   ├── tests/        # Test files
│   └── package.json
├── database/         # Database files
│   ├── migrations/   # Database schema
│   └── seeds/        # Sample data
├── docs/            # Documentation
└── .env.dist        # Environment variables template
```

## Security Considerations

**TODO: Student - Document security best practices you've implemented**

- [ ] No secrets in version control
- [ ] Environment variables for configuration
- [ ] Least privilege access in Kubernetes
- [ ] Regular security updates
- [ ] Input validation in API
- [ ] HTTPS/TLS (if implemented)

## Performance Optimization

**TODO: Student - Document any performance optimizations**

## Contributing

**TODO: Student - Add guidelines for contributing (related to your PR process)**

## License

MIT License - See LICENSE file for details

## DevOps Exam Checklist

**TODO: Student - Check off items as you complete them**

### Git & GitHub
- [ ] Repository created with correct naming convention
- [ ] .gitignore configured properly
- [ ] Branch protection rules enabled on main/master
- [ ] Meaningful commit messages throughout
- [ ] README.md completed with all sections

### Docker
- [ ] Dockerfile created for frontend
- [ ] Dockerfile created for backend
- [ ] Dockerfile created for database (or using official image)
- [ ] Multi-stage builds implemented
- [ ] Docker images optimized for size
- [ ] .dockerignore files created
- [ ] All services work in containers

### Docker Compose
- [ ] docker-compose.yml created
- [ ] All services defined
- [ ] Networks configured
- [ ] Volumes configured for persistence
- [ ] Environment variables properly managed
- [ ] Application starts with single command

### Kubernetes
- [ ] Deployment manifests created
- [ ] Service manifests created
- [ ] ConfigMaps created
- [ ] Secrets created
- [ ] PersistentVolumeClaims created
- [ ] Health checks (liveness probes) configured
- [ ] Readiness probes configured
- [ ] Resource limits set
- [ ] Application accessible and working

### CI/CD
- [ ] GitHub Actions workflow created
- [ ] Tests run automatically on PR
- [ ] Docker images built automatically
- [ ] Images pushed to registry
- [ ] Workflow succeeds on main branch

### Documentation
- [ ] README.md complete
- [ ] Architecture documented
- [ ] API documented
- [ ] Deployment process documented
- [ ] Troubleshooting guide included

---

**Application Version:** 1.0.0
**Exam:** DevOps Final Exam 2025
**Course:** Data Science, Protection & Security
