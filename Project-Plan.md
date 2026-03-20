## Overview

Courtly is a badminton court management and booking system designed to replace manual reservation processes such as phone calls or social media messages. The platform allows players to view available courts and book time slots online, while venue managers can manage court schedules, approve wallet top-ups, monitor transactions, and perform operational tasks.

The current system already provides the core booking functionality using a full-stack architecture with a Next.js frontend and a Django REST backend. However, several improvements are needed to make the application closer to a production-quality system.

This project focuses on improving the operational and infrastructure aspects of the system, including deployment architecture, observability, monitoring, testing, security, and performance improvements.

The existing deployment for Courtly uses DigitalOcean. Therefore, this course project will deploy the system using a different platform, Render, which supports container-based deployments, logging, metrics collection, and managed databases.

---

## Main Improvements

The following production-quality improvements will be implemented.

### Observability

- Centralized structured logging
- Error monitoring using Sentry
- Metrics collection for CPU, memory, and request performance
- Alerting for system failures

### Deployment Improvements

- Use of Nginx as a gateway and reverse proxy
- Deployment on a cloud platform different from the original deployment
- Improved container deployment setup

### Testing and CI/CD

- Additional automated unit tests
- Continuous Integration pipeline using GitHub Actions

### Security Improvements

- Improved authentication validation
- Better API access control
- Input validation and security hardening

### Performance Improvements

- Database query optimization
- Indexing frequently accessed data
- Improved API response performance

---

## Deployment Platform

The deployment platform selected for this project is **Render**.

Render provides infrastructure for deploying containerized applications and supports logging, metrics, monitoring, and managed databases. It allows Docker-based services to be deployed easily and provides built-in observability tools.

The deployment architecture will include:

- Nginx as a gateway and reverse proxy
- Django backend served by Gunicorn
- Next.js frontend
- PostgreSQL database
- Docker-based service deployment

This architecture enables better scalability, observability, and reliability compared to the original development setup.

---

## Iteration Plan

The project will be implemented in seven iterations. Each iteration focuses on improving a specific aspect of the system.

---

### Iteration 1 (9 – 16 Mar)

**Goal**

Understand the current Courtly system architecture and prepare the project documentation and development environment.

**Major Work**

- Analyze the existing frontend and backend architecture
- Review the repository structure and components
- Identify improvement areas for the project
- Create the GitHub Wiki
- Write the initial Project Plan documentation

**Milestone**

Project documentation and architecture overview completed in the GitHub Wiki.

---

### Iteration 2 (17 – 23 Mar)

**Goal**

Improve the deployment architecture by introducing a gateway layer and preparing the system for production-style deployment.

**Major Work**

- Configure Nginx as a reverse proxy gateway
- Review and update Docker deployment configuration
- Prepare the system for deployment on the selected platform
- Document the deployment architecture
- Replace Django’s built-in authentication with a separate Identity Provider

**Milestone**

Application successfully running through the Nginx gateway and deployment architecture documented.

---

### Iteration 3 (24 – 30 Mar)

**Goal**

Implement centralized logging and error monitoring to improve system observability.

**Major Work**

- Implement structured logging in backend services
- Log important application events such as bookings and wallet transactions
- Integrate Sentry for runtime error monitoring
- Test error reporting functionality

**Milestone**

Structured logging implemented and error monitoring successfully capturing application errors.

---

### Iteration 4 (31 Mar – 6 Apr)

**Goal**

Introduce system monitoring and metrics collection.

**Major Work**

- Collect metrics for CPU usage, memory usage, and API response times
- Configure monitoring dashboards
- Monitor request error rates and system performance
- Configure alerting rules for system failures

**Milestone**

Metrics collection and monitoring dashboard operational.

---

### Iteration 5 (7 – 13 Apr)

**Goal**

Improve automated testing and implement a Continuous Integration pipeline.

**Major Work**

- Implement unit tests for booking logic
- Add tests for wallet transactions
- Configure GitHub Actions CI pipeline
- Ensure tests run automatically when code is pushed

**Milestone**

Automated tests implemented and CI pipeline running successfully.

---

### Iteration 6 (14 – 20 Apr)

**Goal**

Improve system security and API performance.

**Major Work**

- Review authentication and authorization logic
- Improve API access control
- Validate API inputs
- Optimize database queries
- Add database indexes for frequently accessed data

**Milestone**

Security improvements implemented and API performance optimized.

---

### Iteration 7 (21 – 27 Apr)

**Goal**

Finalize the project and prepare the system demonstration.

**Major Work**

- Verify that all improvements work correctly
- Finalize documentation
- Prepare system demonstration scenarios
- Prepare presentation materials

**Milestone**

Final system ready for demonstration and presentation.