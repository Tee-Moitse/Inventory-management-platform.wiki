# Deployment & CI/CD

## Purpose

This document describes how StockSense will be prepared for production deployment and how Continuous Integration and Continuous Deployment (CI/CD) can be used to automate testing and deployment.

The goal is to create a repeatable deployment process that reduces manual errors and ensures that changes are tested before reaching production.

---

# Deployment Architecture

StockSense consists of three main application layers:

```text
                    Internet
                       │
                       ▼
              ┌─────────────────┐
              │ React Frontend  │
              └────────┬────────┘
                       │
                       │ HTTP/JSON
                       ▼
              ┌─────────────────┐
              │ Node + Express  │
              │      API        │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │   PostgreSQL    │
              │    Database     │
              └─────────────────┘
```

In production, these components may be hosted separately depending on the deployment providers and infrastructure selected.

The final hosting providers will be determined during deployment.

---

# Environments

StockSense will use different environments for different stages of development.

## Development

The development environment runs locally on the developer's machine.

It is used for:

* Building features
* Testing changes
* Working with the local database
* Debugging
* Experimenting safely

---

## Testing / CI Environment

Automated tests will run in an isolated environment.

This environment allows the project to verify that changes do not break existing functionality before they are merged or deployed.

---

## Production

Production is the live environment used by real users.

Production should contain:

* The deployed frontend
* The deployed backend API
* The production database
* Production environment variables
* HTTPS
* Appropriate security configuration
* Monitoring and logging where applicable

Production should not be used for experimentation.

---

# Frontend Deployment

The React frontend will be built into production-ready static assets.

A typical production build process will:

```text
React Source Code
       ↓
Install Dependencies
       ↓
Run Tests
       ↓
Create Production Build
       ↓
Deploy Build
       ↓
Live Website
```

The deployed frontend will communicate with the production backend API.

The production API URL should be provided through the appropriate frontend configuration.

---

# Backend Deployment

The Node.js + Express backend will run as a production server.

The deployment process will:

1. Install backend dependencies.
2. Configure production environment variables.
3. Build or prepare the application if required.
4. Start the Express server.
5. Connect securely to the production PostgreSQL database.
6. Expose the API through HTTPS.

The backend must not depend on development-only configuration.

---

# Database Deployment

The PostgreSQL database will be hosted in a production environment rather than running on the developer's computer.

The production database should:

* Use secure credentials
* Restrict unauthorized access
* Use encrypted connections where supported
* Receive schema changes through migrations
* Have appropriate backup arrangements
* Not be exposed unnecessarily to the public internet

Database credentials must be stored securely as environment variables or through a suitable secret-management system.

---

# Database Migrations in Production

Database changes should be managed through migrations.

For example:

```text
Current Production Database
          ↓
Run Migration
          ↓
Updated Database Schema
          ↓
New Application Version
```

Migrations should be tested before being applied to production.

A deployment should not rely on manually changing production database tables.

---

# Environment Variables

Development and production environments will use different configuration values.

For example:

```text
Development
DATABASE_URL=<local-database>

Production
DATABASE_URL=<production-database>
```

Other configuration values may include:

```text
PORT
AUTH_SECRET
FRONTEND_URL
```

Production secrets must never be stored directly in source code.

They should be configured through the hosting platform or an appropriate secret-management mechanism.

---

# HTTPS

Production StockSense deployments should use HTTPS.

HTTPS protects communication between users and the application by encrypting network traffic.

This is especially important because StockSense will transmit:

* Login credentials
* Authentication information
* Business information
* Inventory information
* Sales information
* Supplier information

HTTP should not be used for normal production application traffic.

---

# Domain

A production deployment may eventually use a custom domain.

For example:

```text
stocksense.example
```

The exact domain will be determined when the application is ready for public deployment.

The frontend and API may use separate domains or subdomains depending on the final hosting architecture.

---

# Continuous Integration

Continuous Integration (CI) means automatically checking code changes when they are pushed to the repository or submitted for review.

The goal is to detect problems early.

A CI pipeline may perform:

```text
Code Push
    ↓
Install Dependencies
    ↓
Lint
    ↓
Run Tests
    ↓
Build Application
    ↓
Report Result
```

If a check fails, the change should be investigated before being merged.

---

# GitHub Actions

GitHub Actions can be used to automate CI/CD workflows.

A workflow can be triggered by events such as:

* Pushes to a branch
* Pull requests
* Merges into the main branch

An initial CI workflow may perform:

1. Checkout repository
2. Set up Node.js
3. Install dependencies
4. Run linting
5. Run automated tests
6. Build the application

---

# Example CI Workflow

Conceptually:

```text
Developer pushes code
        ↓
GitHub Actions starts
        ↓
Install dependencies
        ↓
Run linting
        ↓
Run tests
        ↓
Build frontend/backend
        ↓
       ┌───────┐
       │ Pass? │
       └───┬───┘
        Yes│   │No
           │   └──→ Fix issue
           ▼
       Continue
```

The exact GitHub Actions configuration will be created during implementation.

---

# Continuous Deployment

Continuous Deployment (CD) extends CI by automatically deploying successfully tested changes.

A possible production workflow is:

```text
Pull Request
      ↓
Code Review
      ↓
Merge to Main
      ↓
CI Checks
      ↓
Tests Pass
      ↓
Production Build
      ↓
Deploy
      ↓
Live Application
```

Automatic production deployment should only be introduced once the deployment process is reliable.

---

# Pull Requests

Pull requests will provide a review point before changes are merged into the main branch.

A pull request should normally include:

* Description of the change
* Related GitHub Issue
* Testing performed
* Any important technical decisions
* Screenshots where useful for frontend changes

Automated CI checks should run against pull requests.

---

# Branch Protection

As the project becomes more mature, the main branch may be protected against direct changes.

Possible requirements include:

* Pull request required
* CI checks must pass
* Code review required
* No direct force pushes
* Branch must be up to date before merging

These protections help keep the main branch stable.

---

# Build Process

The production build should produce optimized application assets.

The build process may include:

* Installing dependencies
* Running tests
* Running linting
* Building the React application
* Preparing the backend
* Running required database migrations
* Deploying the resulting application

The exact steps depend on the final hosting architecture.

---

# Deployment Strategy

The initial deployment strategy should remain simple.

The application should first be deployed successfully using a manageable architecture before introducing more complex infrastructure.

Th
