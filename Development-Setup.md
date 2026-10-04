# Development Setup

## Purpose

This document explains how to set up the StockSense development environment and run the application locally.

The goal is to make the project reproducible so that a developer can clone the repository, install the required tools and dependencies, configure the environment, and start developing without needing undocumented setup steps.

---

# Development Environment

StockSense will be developed as a full-stack web application consisting of:

```text
React Frontend
      ↓
Node.js + Express API
      ↓
PostgreSQL Database
```

The development environment will therefore contain tools for:

* Frontend development
* Backend development
* Database development
* Version control
* Testing
* API testing
* Application configuration

---

# Prerequisites

Before working on StockSense, the following should be installed.

## Required

### Node.js

Node.js will be used to run the backend and JavaScript-based development tooling.

The project should use a supported Long-Term Support (LTS) version of Node.js.

The installed version can be checked with:

```bash
node --version
```

and:

```bash
npm --version
```

---

### Git

Git is used for version control.

Check the installation with:

```bash
git --version
```

Git will be used to:

* Track changes
* Create branches
* Commit work
* Merge features
* Collaborate
* Connect the project to GitHub

---

### PostgreSQL

PostgreSQL will be used as the application's relational database.

The local PostgreSQL installation will provide a development database that mirrors the structure of the production database as closely as practical.

The exact database name and credentials should be configured through environment variables rather than hard-coded into the application.
