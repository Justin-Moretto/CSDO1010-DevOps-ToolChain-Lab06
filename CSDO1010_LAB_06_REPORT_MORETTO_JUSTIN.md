# CSDO1010 Lab 06 — Containerization with Docker
**Student:** Justin Moretto
**Date:** 2026-05-12
**Course:** CSDO1010 – The DevOps Toolchain in Practice

---

## Table of Contents

1. [Overview](#1-overview)
2. [Prerequisites](#2-prerequisites)
3. [Task 1.1 — Clone the Repository](#3-task-11--clone-the-repository)
4. [Task 1.2 — Create the Dockerfile](#4-task-12--create-the-dockerfile)
5. [Task 1.3 — Build the Image](#5-task-13--build-the-image)
6. [Task 1.4 — Run and Verify Locally](#6-task-14--run-and-verify-locally)
7. [Task 1.5 — Tag and Push to Docker Hub](#7-task-15--tag-and-push-to-docker-hub)
8. [Generate Docker Hub Credentials](#8-generate-docker-hub-credentials)
9. [Create a Change Branch and Open a Pull Request](#9-create-a-change-branch-and-open-a-pull-request)
10. [Run the Latest Release](#10-run-the-latest-release)
11. [Summary](#11-summary)

---

## 1. Overview

This lab introduces containerization fundamentals using Docker and Nginx. The goal is to package a static one-page website into a Docker image, test it locally, push it to Docker Hub, and automate image rebuilds with GitHub Actions whenever website content changes.

| Tool | Function | Concept |
|---|---|---|
| Docker | Build | Containerization |
| Docker Hub | Registry | Image Management |
| GitHub Actions | CI/CD | Automation |
| Nginx | Runtime | Web Server |

---

## 2. Prerequisites

Docker Desktop was verified running before starting:

```
Client:  29.4.2
Server:  Docker Desktop 4.72.0 (225998)
Engine:  29.4.2
OS/Arch: linux/amd64
```

**Docker Hub account:** `justinmoretto`
**GitHub account:** `Justin-Moretto`

---

## 3. Task 1.1 — Clone the Repository

The upstream `yorku` template repository was not publicly available. The project was initialized locally and published to GitHub as a new repository with the correct structure.

**Repository:** https://github.com/Justin-Moretto/CSDO1010-DevOps-ToolChain-Lab06

Project structure created:

```
CSDO1010-DevOps-ToolChain-Lab06/
├── .github/
│   └── workflows/
│       └── dockerhub-on-docs-change.yaml
├── Docs/
│   ├── css/
│   │   └── style.css
│   ├── fav-icon/
│   ├── img/
│   ├── js/
│   └── index.html
├── Dockerfile
├── docker-compose.yml
└── README.md
```

```bash
git init
git add .
git commit -m "feat: initial lab06 containerization setup"
gh repo create CSDO1010-DevOps-ToolChain-Lab06 --public --source=. --remote=origin --push
```

---

## 4. Task 1.2 — Create the Dockerfile

**File:** `Dockerfile`

```dockerfile
FROM nginx:alpine

# Copy the entire Docs directory into Nginx's default web root
COPY Docs/ /usr/share/nginx/html/

EXPOSE 80
```

- `nginx:alpine` — minimal web server base image
- `COPY Docs/` — places static site content into Nginx's default web root
- `EXPOSE 80` — declares the HTTP port

---

## 5. Task 1.3 — Build the Image

```bash
docker build -t lab06-nginx:1.0 .
```

**Verification:**

```bash
docker images | grep lab06-nginx
```

```
REPOSITORY      TAG    IMAGE ID       CREATED          SIZE
lab06-nginx     1.0    0278fac6add5   <seconds ago>    26MB
```

Build completed successfully using `nginx:alpine` as the base. The `Docs/` directory was copied into `/usr/share/nginx/html/`.

---

## 6. Task 1.4 — Run and Verify Locally

**File:** `docker-compose.yml` (local build version)

```yaml
version: "3.9"

services:
  web:
    build:
      context: .
      dockerfile: Dockerfile
    image: lab06-nginx:1.0
    container_name: lab06-nginx
    ports:
      - "8080:80"
    restart: unless-stopped
```

**Start:**

```bash
docker compose up -d --build
```

**Verify:**

```bash
curl -I http://localhost:8080
```

```
HTTP/1.1 200 OK
Server: nginx/1.29.8
Date: Wed, 13 May 2026 03:18:25 GMT
Content-Type: text/html
Content-Length: 764
```

Site confirmed reachable at `http://localhost:8080` with HTTP 200.

**Stop:**

```bash
docker compose down
```

---

## 7. Task 1.5 — Tag and Push to Docker Hub

**Authenticate:**

```bash
docker login
# Logged in as: justinmoretto
```

**Tag:**

```bash
docker tag lab06-nginx:1.0 justinmoretto/lab06-nginx:1.0
```

**Push:**

```bash
docker push justinmoretto/lab06-nginx:1.0
```

```
1.0: digest: sha256:87c61e1c04a8660be7c2a700e7d10449f89c17a40f90c896c81b30c0d68b5c1a size: 856
```

Also pushed the `latest` tag:

```bash
docker tag lab06-nginx:1.0 justinmoretto/lab06-nginx:latest
docker push justinmoretto/lab06-nginx:latest
```

```
latest: digest: sha256:87c61e1c04a8660be7c2a700e7d10449f89c17a40f90c896c81b30c0d68b5c1a size: 856
```

**Docker Hub images:** `justinmoretto/lab06-nginx:1.0` and `justinmoretto/lab06-nginx:latest`

**Updated `docker-compose.yml`** to use the Hub image:

```yaml
version: "3.9"

services:
  web:
    image: justinmoretto/lab06-nginx:1.0
    container_name: lab06-nginx
    ports:
      - "8080:80"
    restart: unless-stopped
```

Verified with `docker compose up -d` → `curl -I http://localhost:8080` → `HTTP/1.1 200 OK`, then `docker compose down`.

---

## 8. Generate Docker Hub Credentials

### DOCKERHUB_USERNAME

Confirmed via `docker login` output: `justinmoretto`

### DOCKERHUB_TOKEN

A Docker Hub **Personal Access Token** was created at:
**Docker Hub → Account Settings → Security → Access Tokens**

- **Name:** `github-actions-lab06`
- **Access:** Read & Write
- Token value: `<redacted>`

### GitHub Repository Secrets

Both secrets added to `Justin-Moretto/CSDO1010-DevOps-ToolChain-Lab06`:

```bash
gh secret set DOCKERHUB_USERNAME --body "<redacted>" --repo Justin-Moretto/CSDO1010-DevOps-ToolChain-Lab06
gh secret set DOCKERHUB_TOKEN    --body "<redacted>" --repo Justin-Moretto/CSDO1010-DevOps-ToolChain-Lab06
```

**Confirmed secrets:**

```
DOCKERHUB_TOKEN     2026-05-13T03:24:32Z
DOCKERHUB_USERNAME  2026-05-13T03:22:00Z
```

---

## 9. Create a Change Branch and Open a Pull Request

### GitHub Actions Workflow

**File:** `.github/workflows/dockerhub-on-docs-change.yaml`

```yaml
name: Build and Push to Docker Hub on Docs Change

on:
  push:
    branches:
      - main
    paths:
      - "Docs/**"
      - "Dockerfile"
  pull_request:
    branches:
      - main
    paths:
      - "Docs/**"
      - "Dockerfile"

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to Docker Hub
        if: github.ref == 'refs/heads/main' && github.event_name == 'push'
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ secrets.DOCKERHUB_USERNAME }}/lab06-nginx
          tags: |
            type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}
            type=sha,prefix=sha-

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: ${{ github.ref == 'refs/heads/main' && github.event_name == 'push' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

### Create Branch

```bash
git checkout -b docs/update-homepage
```

### Make a Change

Edited `Docs/index.html` — added a lab context note and branch reference line.

```bash
git status
# modified: Docs/index.html
```

### Stage and Commit

```bash
git add Docs/
git commit -m "docs: update site content"
```

### Push and Open Pull Request

```bash
git push -u origin docs/update-homepage
gh pr create --title "docs: update site content" --base main --head docs/update-homepage
```

**PR:** https://github.com/Justin-Moretto/CSDO1010-DevOps-ToolChain-Lab06/pull/1

### CI Check Result (PR)

```
✅ build-and-push   SUCCESS   ~32s
   Workflow: Build and Push to Docker Hub on Docs Change
   Trigger:  pull_request
```

Build ran on the PR branch — no push (expected: push only occurs on merge to `main`).

### Review and Merge

```bash
gh pr merge 1 --squash --delete-branch
```

### CI Check Result (Post-Merge Push to main)

```
✅ build-and-push   SUCCESS   ~33s
   Workflow: Build and Push to Docker Hub on Docs Change
   Trigger:  push → main
```

The GitHub Actions pipeline detected the `Docs/` change on `main` and rebuilt + pushed the updated image to Docker Hub with `latest` and `sha-` tags.

### Clean Up

```bash
git push origin --delete docs/update-homepage   # (handled by --delete-branch flag)
```

---

## 10. Run the Latest Release

Updated `docker-compose.yml` to use `latest` from Docker Hub:

```yaml
version: "3.9"

services:
  web:
    image: justinmoretto/lab06-nginx:latest
    container_name: lab06-nginx
    ports:
      - "8080:80"
    restart: unless-stopped
```

**Pull and start:**

```bash
docker compose pull
docker compose up -d
```

**Verify:**

```bash
curl -I http://localhost:8080
```

```
HTTP/1.1 200 OK
Server: nginx/1.29.8
```

**Stop and clean up:**

```bash
docker compose down
```

---

## 11. Summary

| Task | Status |
|---|---|
| Repository initialized and pushed to GitHub | ✅ |
| Dockerfile created (`nginx:alpine` + `Docs/` copy) | ✅ |
| Image built: `lab06-nginx:1.0` | ✅ |
| Container run locally via Docker Compose — HTTP 200 | ✅ |
| Image tagged and pushed to Docker Hub (`1.0`, `latest`) | ✅ |
| GitHub secrets added (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`) | ✅ |
| GitHub Actions workflow configured (`dockerhub-on-docs-change.yaml`) | ✅ |
| Change branch `docs/update-homepage` created | ✅ |
| PR opened and CI check passed (build-only) | ✅ |
| PR squash-merged, post-merge CI pushed updated image | ✅ |
| Latest image pulled from Docker Hub and verified | ✅ |

**Docker Hub repository:** `justinmoretto/lab06-nginx`
**GitHub repository:** https://github.com/Justin-Moretto/CSDO1010-DevOps-ToolChain-Lab06
**GitHub Actions runs:** https://github.com/Justin-Moretto/CSDO1010-DevOps-ToolChain-Lab06/actions

> **Cleanup reminder:** No persistent cloud resources were created in this lab. Docker images remain on Docker Hub — delete them from the Docker Hub UI if no longer needed.
