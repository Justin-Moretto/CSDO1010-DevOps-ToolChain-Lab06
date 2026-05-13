# CSDO1010 Lab 06 – Containerization with Docker

Serves a static one-page website through **Nginx** packaged as a Docker image.

## Quick Start

```bash
docker compose up -d --build
# Visit http://localhost:8080
docker compose down
```

## Docker Hub

```
justinmoretto/lab06-nginx:latest
justinmoretto/lab06-nginx:1.0
```

## Structure

```
.
├── Dockerfile
├── docker-compose.yml
├── Docs/
│   ├── index.html
│   ├── css/style.css
│   ├── img/
│   ├── js/
│   └── fav-icon/
└── .github/workflows/
    └── dockerhub-on-docs-change.yaml
```
