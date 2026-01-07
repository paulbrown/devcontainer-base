# devcontainer-base

Project scaffold providing a minimal, reusable development container setup using Docker Compose.

## Project Overview

This repository contains a compact devcontainer base intended to be used as a starting point for projects that want a reproducible development environment via VS Code Dev Containers or plain Docker Compose.

## Quick Start

Prerequisites:
- Docker Engine
- Docker Compose (or Docker Desktop which bundles it)

Start the development environment:

```
docker-compose up --build
```

Run it in detached mode:

```
docker-compose up -d --build
```

Stop and remove containers:

```
docker-compose down
```

## Dev Container (VS Code)

You can open this folder in VS Code and use the Remote - Containers / Dev Containers extension to open the workspace inside the container defined by `docker-compose.yaml`.

Steps:
- Open the folder in VS Code
- Use "Reopen in Container" from the command palette (if configured with a devcontainer)