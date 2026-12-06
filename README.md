# Zero Library – Azure Deployment

Deployment of the Zero Library (Django + PostgreSQL digital library for the Faculty of Engineering, Red Sea University) on a **Microsoft Azure** virtual machine.

## Contents
- `docker-compose.yaml` – Django, PostgreSQL and Nginx services
- `nginx.conf` – Nginx reverse proxy configuration for HTTP and HTTPS
- [Deployment Guide.md](Deployment%20Guide.md) – setting up the VM, DuckDNS, Let's Encrypt SSL and certificate auto-renewal
- [Migration.md](Migration.md) – moving the database and media files from the on-premises server to Azure
- `.env.example` – environment variables template (copy it to `.env`)

## Quick start
```bash
cp .env.example .env   # then edit the values
docker compose up -d --build
```
