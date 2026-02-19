#  Traefik + NGINX — Containerized Reverse Proxy Stack

A web infrastructure project using **Docker Compose** that places NGINX behind Traefik as a secure reverse proxy. Features automatic service discovery, HTTPS termination via self-signed certificate, and full network isolation.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration Explained](#configuration-explained)
- [Testing the Stack](#testing-the-stack)
- [Traefik Dashboard](#traefik-dashboard)
- [Security Design](#security-design)
- [Scalability](#scalability)
- [Common Issues](#common-issues)
- [Technologies Used](#technologies-used)

---

## Overview

This project demonstrates a real-world container networking pattern where **NGINX is never exposed directly to the internet**. Instead, all traffic flows through **Traefik**, which handles:

- Routing incoming requests to the correct backend service
- Terminating HTTPS so the client always communicates over an encrypted connection
- Automatically discovering new containers via the Docker socket — no manual route registration needed

This mirrors how modern microservice platforms (like those on Kubernetes or Docker Swarm) manage traffic at scale.

---

## Architecture

```
Client Browser (HTTPS :443 / HTTP :80)
              │
              ▼
  ┌───────────────────────┐
  │        Traefik        │
  │   Reverse Proxy /     │
  │   TLS Terminator      │
  │                       │
  │  • Port 80  → 301 redirect to HTTPS
  │  • Port 443 → HTTPS entrypoint      
  │  • Port 8080→ Dashboard             
  │  • Reads /var/run/docker.sock       
  └──────────┬────────────┘
             │  Internal Docker Network (webnet)
             │  Plain HTTP (trusted internal traffic)
             ▼
  ┌───────────────────────┐
  │         NGINX         │
  │   Serves Static HTML  │
  │                       │
  │  • Port 80 (internal) │
  │  • NOT exposed to host│
  └───────────────────────┘
```

**Traffic flow:**
1. Browser sends a request to `https://localhost`
2. Traefik receives it on port 443, terminates TLS using the self-signed cert
3. Traefik matches the request against its routers and forwards it to NGINX over the internal `webnet` network
4. NGINX responds with the static HTML page
5. Traefik returns the response to the browser

---

## Prerequisites

Ensure the following are installed and available in your environment:

| Tool | Version | Purpose |
|------|---------|---------|
| Docker Engine | 20.x+ | Container runtime |
| Docker Compose | v2+ | Multi-container orchestration |
| OpenSSL | Any | Generating self-signed certificates |

> **Windows Users:** It is strongly recommended to run this project inside **WSL 2 (Ubuntu)** with Docker Desktop's WSL integration enabled. This avoids file path translation issues and ensures Docker socket mounting works correctly.

---

## Project Structure

```
traefik-nginx-project/
├── docker-compose.yml          # Orchestrates all services
├── nginx/
│   └── html/
│       └── index.html          # Static website content
└── traefik/
    ├── certs/
    │   ├── cert.pem            # Self-signed TLS certificate
    │   └── key.pem             # Private key
    └── config/
        ├── traefik.yml         # Static configuration (entrypoints, providers)
        └── dynamic.yml         # Dynamic configuration (TLS certificates)
```

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/traefik-nginx-project.git
cd traefik-nginx-project
```

### 2. Generate the Self-Signed Certificate

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout traefik/certs/key.pem \
  -out traefik/certs/cert.pem \
  -subj "/CN=localhost/O=DevProject/C=US"
```

> This creates a certificate valid for 365 days. Browsers will show a security warning — this is expected for self-signed certificates. In production, replace with a Let's Encrypt certificate.

### 3. Start the Stack

```bash
docker compose up -d
```

### 4. Verify Containers Are Running

```bash
docker compose ps
```

Both `traefik` and `nginx-web` should show a status of `Up`.

### 5. Check Service Discovery

```bash
docker compose logs traefik | grep -i nginx
```

You should see Traefik confirm it discovered the NGINX container on the `webnet` network.

---

## Testing the Stack

**Visit the website:**
```
https://localhost
```
Accept the certificate warning (expected for self-signed certs) and you should see the static HTML page.

**Verify the HTTP → HTTPS redirect:**
```bash
curl -I http://localhost
# Expected: HTTP/1.1 301 Moved Permanently
# Location: https://localhost/
```

**Verify HTTPS is working:**
```bash
curl -k https://localhost
# Expected: your index.html content
# The -k flag skips certificate verification for self-signed certs
```

**Tear down the stack:**
```bash
docker compose down
```

---

## Traefik Dashboard

The Traefik dashboard provides a real-time view of all discovered routers, services, middlewares, and their health status.

```
http://localhost:8080
```

Here you can confirm:
- The `nginx` router is active and pointing to the correct service
- The TLS configuration is applied
- The HTTP → HTTPS redirect middleware is in place

> **Note:** The dashboard is exposed without authentication in this project for simplicity. In a production environment, protect it with Traefik's BasicAuth middleware or restrict it to an internal network only.

---

## Security Design

| Mechanism | How It's Implemented | Why It Matters |
|-----------|---------------------|----------------|
| Network isolation | NGINX has no `ports` mapping | Attackers cannot directly reach NGINX from outside Docker |
| TLS encryption | Self-signed cert loaded at Traefik layer | Client-to-proxy traffic is encrypted |
| Forced HTTPS | HTTP entrypoint has a redirect to HTTPS | Prevents accidental plaintext sessions |
| Selective exposure | `exposedByDefault: false` in Traefik | New containers (e.g., databases) are not accidentally exposed |
| Read-only socket | Docker socket mounted with `:ro` flag | Traefik can observe but not control Docker |

---

## Scalability

Because Traefik uses automatic service discovery, NGINX can be horizontally scaled with a single command:

```bash
docker compose up -d --scale nginx=3
```

Traefik will immediately detect all three NGINX replicas and load-balance traffic across them using a round-robin strategy — no configuration changes required. This is the fundamental advantage of a label-driven reverse proxy over statically configured alternatives.

Similarly, adding a new service (an API, an admin panel, etc.) requires no changes to Traefik's configuration. The new service simply declares its own labels and Traefik discovers and routes to it automatically.

---

## Common Issues

**Traefik dashboard not loading**
- Check that port 8080 is not already in use on your host: `lsof -i :8080`

**HTTPS not working / certificate errors beyond the expected warning**
- Confirm the cert files exist: `ls traefik/certs/`
- Confirm the paths in `dynamic.yml` match the volume mount in `docker-compose.yml` (should be `/certs/cert.pem` and `/certs/key.pem` inside the container)

**NGINX not being discovered by Traefik**
- Confirm both services are on the same network in `docker-compose.yml`
- Confirm `traefik.enable=true` is present in NGINX's labels
- Check logs: `docker compose logs traefik`

**`version` attribute warning in logs**
- This is harmless. Remove the `version: "3.8"` line from `docker-compose.yml` to silence it

---

## Technologies Used

- **[Docker](https://www.docker.com/)** — Container runtime and networking
- **[Docker Compose](https://docs.docker.com/compose/)** — Multi-container orchestration
- **[Traefik v2](https://traefik.io/)** — Cloud-native reverse proxy and load balancer
- **[NGINX Alpine](https://hub.docker.com/_/nginx)** — Lightweight web server for static content
- **OpenSSL** — TLS certificate generation

---

## License

This project is open source and available under the [MIT License](LICENSE).