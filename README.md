# Multi-Container App with Docker Compose

A small Flask app, Redis and Nginx running together with one command: `docker compose up`.

**Status:** in progress. The checklist below shows what is built so far.

## What this project shows

- Running several containers as one application with Docker Compose
- A Flask app that stores a visit counter in Redis
- Nginx as a reverse proxy in front of the app
- Health checks, so each service reports whether it is ready
- A named volume, so Redis data survives when containers are removed
- A GitHub Actions workflow that builds the images and scans them with Trivy

## Architecture

    browser -> nginx (port 80) -> flask app (port 5000) -> redis (port 6379)

Only Nginx is published to my machine. The app and Redis talk to each other on the Compose network and are not exposed.

## Project structure (planned)

    .
    |-- app/
    |   |-- app.py
    |   |-- requirements.txt
    |   `-- Dockerfile
    |-- nginx/
    |   `-- nginx.conf
    |-- docker-compose.yml
    |-- .github/workflows/build-and-scan.yaml
    `-- README.md

## Run it (once built)

    docker compose up -d --build
    docker compose ps
    curl http://localhost:8081

Port 8080 on my machine is already used by my kind cluster, so this project publishes Nginx on host port 8081.

To stop and remove everything:

    docker compose down

To also remove the Redis volume:

    docker compose down -v

## Progress

- [ ] Flask app with a visit counter
- [ ] Dockerfile for the app (non-root user)
- [ ] Redis service with a named volume
- [ ] Nginx reverse proxy
- [ ] docker-compose.yml with health checks
- [ ] Test: the counter survives a container restart
- [ ] GitHub Actions workflow: build and Trivy scan
- [ ] Screenshots and a short write-up

## What I want to learn

- How containers find each other by service name on a Compose network
- The difference between a bind mount and a named volume
- How health checks and startup order work in Compose
