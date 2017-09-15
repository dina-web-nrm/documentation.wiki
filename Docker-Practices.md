See development guidelines branch issue-31 for discussion: https://github.com/DINA-Web/guidelines/blob/issue-31/DINA-Web-Development-Guidelines.md

# Modules run by Docker

- Email server
- User management
    - Keycloak
    - MySQL for Keycloak
    - API
    - Frontend UI (Ember)
- Proxy for HTTPS
- ...

# Setup methods

1. Everything as Docker scripts, setup automatically
2. Basic things as Docker scripts, setup manually using documented setup scripts
3. No Docker, only manual setup. (Might be suitable for temporary or internal tools)

## Method A: Single repository

Single repository that contains backend and frontend dockerized. For example, accounts-docker.

**Pros:**
- Simpler to set up (?)

**Cons:**
- Forces you to use Docker, or tweak the respository for other tools (?)
- Messy file structure (?)

## Method B: Separate repositories

Separate repositories for
- Backend
- Frontend
- Dockerized module, which pulls from back- and frontend repositories

**Pros:**
- Easier for someone to create a separate project (e.g. using Vagrant or Ansible), pull the source code, and not be distracted by the Docker-configuration
- Clean file structure, separation of tools and service (?)

**Cons:**
- More complicated to set up (?)

## Method X)

Basic application set-up locally, backend services (API's, databases) as Docker containers.

This method is used temporarilty for User management module development.
