# ChatApp DevOps Project
 
An end-to-end DevOps portfolio project built around an existing full-stack real-time chat application. The focus is not the application itself but everything around it: containerization, orchestration, CI/CD, infrastructure as code, security scanning and monitoring.
 
> **Status (2026-12-22):** Docker, Jenkins CI, SonarQube analysis, Trivy scanning, Docker Hub publishing, and the initial AWS/kubeadm Kubernetes deployment are implemented. The application has been tested on the cluster, including two-user real-time messaging. Ingress, Argo CD/GitOps CD, Prometheus/Grafana, and Terraform remain planned. See the [Kubernetes GitOps repository](https://github.com/Abusufiyan01/chatapp-gitops) and its [project status audit](https://github.com/Abusufiyan01/chatapp-gitops/blob/main/PROJECT-STATUS.md) for deployment details, troubleshooting history, exclusions, and known limitations.
 
## Table of Contents
 
- [Architecture](#architecture)
- [Tech Stack and Status](#tech-stack-and-status)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [Key Design Decisions](#key-design-decisions)
- [Roadmap](#roadmap)
- [Credits](#credits)
## Architecture
 
The application is a **three-tier** architecture (a modular monolith, not microservices):
 
```text
                    Browser
                       |
                  http://localhost:8081
                       |
                       v
          +---------------------------+
          |  frontend  (container)    |
          |  Nginx + React (Vite)     |
          |  serves static files      |
          |  proxies /api, /socket.io |
          +---------------------------+
                       |
                 Docker network
                       |
                       v
          +---------------------------+
          |  backend  (container)     |
          |  Node.js / Express        |
          |  Socket.IO, JWT auth      |
          |  GET /health              |
          +---------------------------+
                       |
                 MongoDB URI
                       |
                       v
          +---------------------------+
          |  mongo  (container)       |
          |  MongoDB 8, port 27017    |
          |  not published to host    |
          +---------------------------+
                       |
                       v
               Named Docker volume
```
 
- **Presentation tier:** React + Vite, served as static files by Nginx.
- **Application tier:** Node.js + Express REST API and Socket.IO for real-time messaging.
- **Data tier:** MongoDB, reachable only over the internal Docker network.
## Tech Stack and Status
 
| Area | Technology | Status |
|---|---|---|
| Source control | Git, GitHub | Done |
| Containerization | Docker (multi-stage builds) | Done |
| Local orchestration | Docker Compose (healthchecks, restart policies) | Done |
| Reverse proxy | Nginx (REST and WebSocket proxying) | Done |
| Container registry | Docker Hub | Done |
| CI | Jenkins (checkout, analysis, image build, scan, publish) | Implemented |
| Code quality | SonarQube analysis and Quality Gate | Implemented; coverage threshold not enforced |
| Image security scanning | Trivy | Implemented; critical OS gate and library report |
| Infrastructure as code | Terraform | Planned |
| Cloud | AWS EC2 | Provisioned manually; Terraform pending |
| Orchestration | Kubernetes (kubeadm on EC2) | Initial cluster and app deployment implemented |
| Ingress | Kubernetes Ingress Controller | Planned |
| Continuous delivery | Argo CD and GitOps | Planned |
| Monitoring | Prometheus, Grafana | Planned |
 
## Getting Started
 
### Prerequisites
 
- Docker Desktop (or Docker Engine) with Docker Compose v2
- Git
### Run the stack
 
```bash
git clone https://github.com/Abusufiyan01/full-stack_chatApp.git
cd full-stack_chatApp
 
# create your own environment file from the template
cp .env.example .env        # PowerShell: Copy-Item .env.example .env
# edit .env and fill in your own values
 
docker compose up -d --build
```
 
Then open **http://localhost:8081**.
 
Useful commands:
 
```bash
docker compose ps            # service status and health
docker compose logs backend  # backend logs
docker compose down          # stop and remove containers (data volume is kept)
```
 
> Do **not** use `docker compose down -v` unless you want to delete the database volume.
 
### Pull the prebuilt images
 
The backend and frontend images are published on Docker Hub:
 
```bash
docker pull abusufiyan70/chatapp-frontend:v1
docker pull abusufiyan70/chatapp-backend:v1
```
 
## Configuration
 
All configuration is supplied through environment variables in a local `.env` file, which is **never committed**. Use `.env.example` as the template.
 
The variables cover:
 
- MongoDB root credentials used to initialize the database container
- The MongoDB connection string used by the backend (the host is the Compose service name `mongo`)
- The JWT signing secret
- Cloudinary credentials for image uploads
No secrets are baked into images or stored in the repository. Each service's `.dockerignore` excludes `.env` files from the build context.
 
## Project Structure
 
```text
.
├── backend/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── src/                  # Express API, Socket.IO, models, routes
├── frontend/
│   ├── Dockerfile            # multi-stage: Node build -> Nginx
│   ├── nginx.conf            # static files + /api and /socket.io proxy
│   ├── .dockerignore
│   └── src/                  # React application
├── docker-compose.yml
├── .env.example
├── LICENSE
└── README.md
```
 
## Key Design Decisions
 
**Multi-stage frontend image.** The first stage runs `npm ci` and `vite build`. The final stage is `nginx:alpine` containing only the compiled `dist/` files. The build stage image is about 527 MB on disk while the final image is about 107 MB, and it contains no Node.js, no `node_modules` and no source code, which reduces size and attack surface.
 
**Same-origin access through Nginx.** In production the frontend calls relative paths (`/api` and the Socket.IO endpoint). Nginx serves the static files and proxies those paths to the backend, so the browser only ever talks to one origin.
 
**WebSocket proxying.** The `/socket.io` location uses HTTP/1.1 and forwards the `Upgrade` and `Connection` headers so Socket.IO can upgrade from polling to WebSocket. This is verified in the browser by a `101 Switching Protocols` response.
 
**React Router support.** Nginx uses `try_files` with a fallback to `index.html` so refreshing on a client-side route does not return a 404.
 
**Healthcheck-based startup order.** MongoDB has a healthcheck, the backend waits for it with `condition: service_healthy`, the backend exposes `/health` that is checked in turn, and the frontend waits for the backend to be healthy. Plain `depends_on` only waits for a container to start, not to be ready.
 
**Database isolation and persistence.** MongoDB is not published to the host and is only reachable over the Docker network. Data lives in a named volume, so it survives container removal and recreation.
 
**Restart policies.** Services use `restart: unless-stopped` so the stack recovers after a Docker or machine restart.
 
## Roadmap
 
1. **Docker and local Compose** (done): multi-stage images, networking, persistent volume, healthchecks, Nginx proxy, and Docker Hub publishing.
2. **Jenkins CI, SonarQube and Trivy** (implemented): checkout, source analysis and Quality Gate, image builds, critical OS vulnerability gate, library report, and Docker Hub publishing. Automated test coverage is not yet enforced because a suitable coverage-producing test suite is not available.
3. **AWS and kubeadm Kubernetes** (implemented manually): VPC, subnet, security group, two EC2 nodes, containerd, Calico, and a working cluster. Terraform reproduction is still pending.
4. **Kubernetes application deployment** (implemented): MongoDB with local PV/PVC, backend and frontend Deployments/Services, ConfigMaps, Secrets, health probes, and two frontend replicas. Browser testing confirmed registration/login and two-user real-time messaging through the Nginx and Socket.IO paths.
5. **Ingress** (planned): provide an external entry point without automatically provisioning a paid AWS Load Balancer.
6. **GitOps continuous delivery** (planned): install Argo CD, connect this repository, and automate manifest image-tag updates from Jenkins.
7. **Monitoring** (planned): Prometheus metrics, Grafana dashboards, and basic alerts.
8. **Terraform** (planned): codify the AWS infrastructure and required node preparation.
9. **Final verification and documentation** (planned): security review, backup/restore procedure, deployment/rollback checks, and operational runbooks.

For the current Kubernetes manifests and the detailed project audit, see [chatapp-gitops](https://github.com/Abusufiyan01/chatapp-gitops).
## Credits
 
The chat application source code comes from [iemafzalhassan/full-stack_chatApp](https://github.com/iemafzalhassan/full-stack_chatApp) and is used under the license included in this repository. The DevOps implementation (Dockerfiles, Nginx configuration, Docker Compose setup and everything added in later phases) is my own work.
 
## License
 
See [LICENSE](LICENSE).
 