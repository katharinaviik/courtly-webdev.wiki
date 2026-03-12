# Project Plan

## Overview

Courtly is a badminton court reservation system that allows players to book courts online and allows venue managers to manage bookings, wallet transactions, and schedules.

This project improves the existing application by introducing production-quality practices such as improved deployment architecture, monitoring, logging, automated testing, and security improvements.

The goal is to make the system more reliable, observable, and scalable.

---

# Features and Improvements

The main work in this project focuses on improving the operational quality of the application rather than adding large new features.

Key improvements include:

- Structured logging for the backend services
- Monitoring and metrics collection
- Deployment improvements using Docker-based infrastructure
- Reverse proxy configuration using Nginx
- Improved automated testing
- Security hardening for authentication and API access
- Performance improvements for frequently used API endpoints

These improvements aim to make the application closer to a production-ready system.

---

# Iteration Plan

<head></head>
Iteration | Dates | Goal | Major Work | Milestone(s)
-- | -- | -- | -- | --
Iteration 1 | 9 – 16 Mar | Understand the existing Courtly architecture and prepare the project documentation. | Analyze the current system architecture, document the application components, create the GitHub Wiki, and define the scope of improvements. | Project Wiki created, Project Plan documented, architecture overview documented.
Iteration 2 | 17 – 23 Mar | Prepare a production-style deployment architecture. | Configure Nginx as a reverse proxy, configure Gunicorn for the Django backend, review Docker deployment setup, and document the deployment architecture. | Application running with Nginx + Gunicorn, Docker deployment verified.
Iteration 3 | 24 – 30 Mar | Implement centralized logging and error monitoring. | Implement structured logging in backend services, configure container logging, integrate Sentry for error monitoring, and verify error reporting. | Structured logging working, Sentry capturing application errors.
Iteration 4 | 31 Mar – 6 Apr | Introduce monitoring and metrics collection. | Configure system metrics collection, monitor CPU and memory usage, track API performance metrics, create monitoring dashboards, and configure alerting rules. | Metrics collection working, monitoring dashboard available, alerting configured.
Iteration 5 | 7 – 13 Apr | Improve automated testing and CI pipeline. | Add unit tests for booking logic and wallet transactions, configure GitHub Actions CI pipeline, and ensure tests run automatically on commits. | Automated tests implemented, CI pipeline running successfully.
Iteration 6 | 14 – 20 Apr | Improve application security and API performance. | Implement authentication and access control improvements, review API security, optimize database queries, and add database indexes for performance. | Security improvements implemented, API performance improvements verified.
Iteration 7 | 21 – 27 Apr | Prepare the final demonstration and presentation. | Finalize system improvements, complete documentation, prepare demonstration scenarios, and create presentation materials. | Final system ready, monitoring and logging demonstrated, presentation completed.

