# ChatApp — End-to-End DevOps Project

An end-to-end DevOps portfolio project built around an existing full-stack, real-time chat application. The application is the workload; the main objective of this repository is to demonstrate how a software project is containerized, continuously integrated, security-scanned, deployed to Kubernetes, and eventually managed through GitOps, infrastructure as code, and monitoring.

> **Project status — 24 December 2026:** Docker, Docker Compose, Jenkins CI, SonarQube analysis and Quality Gate, Trivy image scanning, Docker Hub publishing, the AWS kubeadm Kubernetes cluster, MongoDB/backend/frontend workloads, and F5 NGINX Ingress are implemented. External browser access is working through the Dynu hostname `mychatapp.mywire.org` on HTTP NodePort `30080`. The application has been browser-tested: registration, login, real-time messaging, and online/offline presence work. A Dynu IP-update script is installed on the worker and runs through an enabled systemd timer every five minutes. The Jenkins CI host has passed an EC2 Stop/Start recovery test. Argo CD continuous delivery, monitoring, Terraform, and further operational hardening remain. This README is the main project overview; the separate GitOps repository contains Kubernetes deployment manifests and supporting deployment notes.

---

## Table of Contents

- [Project Overview](#project-overview)
- [End-to-End Project Flow](#end-to-end-project-flow)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [CI Pipeline — Jenkins](#ci-pipeline--jenkins)
- [Containerization and Local Deployment](#containerization-and-local-deployment)
- [AWS and Kubernetes Infrastructure](#aws-and-kubernetes-infrastructure)
- [Jenkins CI Host Reliability](#jenkins-ci-host-reliability)
- [Kubernetes Workloads](#kubernetes-workloads)
- [GitOps and Continuous Delivery — Next Phase](#gitops-and-continuous-delivery--next-phase)
- [Security and Reliability Practices](#security-and-reliability-practices)
- [Validation and Current Results](#validation-and-current-results)
- [Repository Structure](#repository-structure)
- [Run the Application Locally](#run-the-application-locally)
- [Configuration and Secrets](#configuration-and-secrets)
- [Design Decisions and Scope](#design-decisions-and-scope)
- [Roadmap](#roadmap)
- [Related Repository](#related-repository)
- [Credits and License](#credits-and-license)

## Project Overview

The project takes a full-stack chat application and builds an operational delivery workflow around it.

**Application components**
- **Frontend:** React 18 with Vite; built into static assets and served by Nginx.
- **Backend:** Node.js and Express REST API, with Socket.IO for real-time communication and JWT-based authentication.
- **Database:** MongoDB.

**DevOps objectives**
1. Manage the source code with Git and GitHub.
2. Build container images for the frontend and backend.
3. Run the application locally with Docker Compose.
4. Automate source analysis, image builds, vulnerability scanning, and image publishing with Jenkins.
5. Provision cloud infrastructure on AWS and create a Kubernetes cluster using kubeadm.
6. Deploy MongoDB, backend, and frontend workloads to Kubernetes.
7. Add an Ingress entry point and GitOps-based continuous delivery with Argo CD.
8. Add monitoring and codify infrastructure using Terraform.

The application source was adopted as an existing workload. The project work is primarily focused on the DevOps platform, delivery process, infrastructure, deployment, and operational practices—not on developing new chat application features.

## End-to-End Project Flow

### Implemented CI and deployment foundation

```text
Developer changes / GitHub source repository
                  |
                  v
           Jenkins Pipeline
                  |
        +---------+----------+
        |                    |
        v                    v
   SonarQube              Verify tools
   code analysis
        |
        v
   Quality Gate
        |
        v
 Build frontend and backend Docker images
        |
        v
    Trivy image scans
  - Critical OS vulnerabilities: gate
  - Library vulnerabilities: report
        |
        v
 Push versioned images to Docker Hub
        |
        v
       AWS EC2
  kubeadm Kubernetes cluster
        |
        v
 Kubernetes workloads
  MongoDB + Backend + Frontend
        |
        v
 Frontend Nginx routes:
  /       -> React static application
  /api    -> backend REST API
  /socket.io -> backend Socket.IO
        |
        v
 Users access the chat application
```

The Kubernetes application deployment is currently applied from the GitOps manifests. Jenkins image publishing and Kubernetes manifest updates are not yet connected as a fully automated delivery chain. External access is provided by F5 NGINX Ingress through a NodePort service and a Dynu hostname; a worker-side systemd timer updates the DNS record when the public IPv4 address changes.

### Target continuous-delivery flow

```text
GitHub source change
       |
       v
Jenkins CI: analyse -> quality gate -> build -> scan -> publish
       |
       v
Update image tag in GitOps repository
       |
       v
Argo CD detects the Git change
       |
       v
Synchronizes Kubernetes desired state
       |
       v
Kubernetes rolls out the updated application
```

Ingress and external access are implemented. The remaining delivery work is to install Argo CD, connect it to the GitOps repository, and implement the Jenkins-to-GitOps image update.

## Architecture

### Application architecture

The application follows a three-tier architecture. It is a modular full-stack application, not a set of independently deployed microservices.

```text
                         Browser
                            |
                            v
                  Frontend service / Nginx
                   React static application
                            |
                +-----------+-----------+
                |                       |
              /api                 /socket.io
                |                       |
                +-----------+-----------+
                            |
                            v
                    Backend service
                 Node.js / Express / JWT
                       Socket.IO
                            |
                            v
                         MongoDB
                     Database storage
```

Nginx serves the built React files and proxies API and Socket.IO requests to the backend. This keeps browser requests on the same origin and supports WebSocket upgrades.

### DevOps and cloud architecture

```text
                 GitHub source repository
                           |
                           v
                  Jenkins on AWS EC2
                  |       |       |
                  |       |       +---- Trivy
                  |       +------------ SonarQube
                  +-------------------- Docker
                           |
                           v
                       Docker Hub
                           |
                           v
                 AWS Kubernetes cluster
                    (kubeadm + Calico)
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
          Frontend       Backend       MongoDB
        Deployment     Deployment    Deployment
        2 replicas     1 replica     1 replica
             |             |             |
             +------ Kubernetes Services-+
                           |
                    Persistent Volume
                    for MongoDB data
```

The Jenkins/CI host and Kubernetes nodes are separate EC2 instances. The current Kubernetes cluster uses one control-plane node and one worker node.

## Technology Stack

| Area | Technology | Current status |
|---|---|---|
| Source control | Git, GitHub | Implemented |
| Frontend | React, Vite | Existing application |
| Backend | Node.js, Express, Socket.IO | Existing application |
| Database | MongoDB | Running locally and on Kubernetes |
| Containerization | Docker | Implemented |
| Local orchestration | Docker Compose | Implemented |
| Reverse proxy | Nginx | Implemented |
| Container registry | Docker Hub | Images published |
| CI automation | Jenkins | Implemented |
| Static code analysis | SonarQube | Analysis and Quality Gate implemented |
| Image vulnerability scanning | Trivy | Implemented |
| Cloud infrastructure | AWS EC2, VPC, subnet, security group | Provisioned manually |
| Container orchestration | Kubernetes with kubeadm | Cluster and application deployed |
| Kubernetes networking | Calico | Implemented |
| Persistent storage | Kubernetes PV/PVC, local storage | Implemented for MongoDB |
| Ingress | F5 NGINX Ingress Controller | Implemented and externally tested |\n| Dynamic DNS | Dynu + curl + systemd timer on worker | Implemented; five-minute update interval |
| Continuous delivery | Argo CD / GitOps | Planned |
| Infrastructure as code | Terraform | Planned |
| Monitoring | Prometheus, Grafana | Planned |

## CI Pipeline — Jenkins

The pipeline is defined in the root-level `Jenkinsfile`.

### Pipeline stages

1. **Checkout:** Jenkins checks out the configured Git repository and captures the full and short Git commit hashes.
2. **Verify tools:** Checks Docker and Git availability on the Jenkins agent.
3. **SonarQube Analysis:** Runs SonarScanner and sends source analysis results to SonarQube.
4. **Quality Gate:** Waits for the SonarQube Quality Gate result. The pipeline is aborted if the gate fails.
5. **Build images:** Builds backend and frontend images. Each image is tagged with the Jenkins build number and the short Git commit hash.
6. **Trivy Scan:** Scans both images for critical operating-system package vulnerabilities. A critical OS finding fails the pipeline. Backend library vulnerabilities are exported as a JSON report for review.
7. **Push to Docker Hub:** Authenticates using the Jenkins credential `dockerhub-credentials` and pushes both image tags.
8. **Post-build:** Logs out of Docker Hub and archives available Trivy JSON reports.

**Published image names**
- `abusufiyan70/chatapp-backend:<build-number-or-commit>`
- `abusufiyan70/chatapp-frontend:<build-number-or-commit>`

An example Kubernetes image tag used in the current deployment is `cf77b5f`, the short Git commit tag. Jenkins also publishes a build-number tag.

### CI quality and security notes

- SonarQube analysis and the Quality Gate are part of the pipeline.
- A suitable automated test suite with coverage output is not currently available, so a coverage threshold is not claimed as passing or enforced.
- Trivy's critical operating-system vulnerability scan is a pipeline gate.
- Backend library vulnerability results are archived for review rather than configured as a failing gate.

## Containerization and Local Deployment

The project has separate Dockerfiles for the backend and frontend.

### Backend image

- Uses a Node.js Alpine base image.
- Installs dependencies with `npm ci`.
- Copies backend application files.
- Exposes port `5001`.
- Starts the application with `npm start`.

### Frontend image

Uses a multi-stage build:
1. A Node.js Alpine build stage installs dependencies and runs the Vite production build.
2. A lightweight Nginx Alpine runtime stage serves the generated `dist` files.
3. The Nginx configuration is copied into the image.

This keeps the frontend runtime image separate from the Node.js build environment.

### Docker Compose

Docker Compose runs three services:
- `mongo`: MongoDB 8 with a named persistent volume and a database healthcheck.
- `backend`: Express/Socket.IO application on port 5001, dependent on MongoDB health.
- `frontend`: Nginx/React application exposed locally on port 8081, dependent on backend health.

MongoDB is not published as a host port in the Compose configuration. The backend and frontend are connected through the Compose network.

## AWS and Kubernetes Infrastructure

### AWS environment

| Component | Configuration |
|---|---|
| Region | `ap-south-1` |
| VPC | `chatapp-vpc` — `172.31.0.0/16` |
| Subnet | `chatapp-subnet-1` — `172.31.32.0/20` |
| Availability Zone | `ap-south-1a` |
| Security group | `k8s-nodes-sg` |
| Control-plane node | `k8s-control-plane` — private IP `172.31.41.228` |
| Worker node | `k8s-worker-1` — private IP `172.31.34.18` |
| Instance size | `t3.medium` nodes |
| Operating system | Ubuntu 26.04.1 |
| Container runtime | containerd 2.2.2 |
| Kubernetes | v1.37.4 |
| Pod networking | Calico v3.33.1 |

The cluster was created with kubeadm. Calico provides pod networking. Its IP pool uses VXLAN mode `Always`, selected after cross-node service/DNS communication problems with the earlier setting.

### Kubernetes deployment model

- Namespace: `chatapp`
- MongoDB: one replica, persistent storage, internal ClusterIP service.
- Backend: one replica, internal ClusterIP service on port 5001.
- Frontend: two replicas, internal ClusterIP service on port 80.
- Configuration is separated into ConfigMaps and Kubernetes Secrets.
- Health probes are configured for application workloads.

The cluster is a small learning environment, not a highly available production cluster. The control plane and worker are separate EC2 nodes, but there is only one of each.

## Jenkins CI Host Reliability

Jenkins and SonarQube run on a separate AWS EC2 instance from the Kubernetes nodes. Jenkins, SonarQube, and PostgreSQL run as Docker containers on the external Docker bridge network `ci-network` (`172.19.0.0/16`, gateway `172.19.0.1`). The Compose-managed Jenkins service uses the persistent named volume `jenkins_jenkins-data` for `/var/jenkins_home` and mounts the host Docker socket for image builds.

### Container restart and recovery

- Jenkins, SonarQube, and PostgreSQL use Docker restart policy `unless-stopped`.
- An EC2 Stop/Start recovery test confirmed that all three containers restarted automatically; PostgreSQL returned to healthy state.
- The instance's automatically assigned public IPv4 address changed after Stop/Start. Use the current address shown by EC2 rather than assuming the previous public IP remains valid.
- The Jenkins-to-SonarQube webhook uses the Docker-network service name `jenkins`, not the EC2 public IP.

### Stable Jenkins container address

The Jenkins Compose service is configured with the static address `172.19.0.10` on `ci-network`. SonarQube's `sonar.validateWebhooks.allowedAddresses` setting permits this Jenkins container address. Jenkins was recreated with the Compose configuration while retaining its existing named data volume; SonarQube and PostgreSQL were left running. The Jenkins static address was verified after recreation, and the webhook and a complete pipeline run succeeded.

If the Docker network subnet or Compose network is deliberately changed in the future, review the static address and SonarQube allowlist together. Do not expose the Docker bridge network publicly.

### Recovery validation

After the EC2 Stop/Start test, Jenkins and SonarQube web interfaces were accessible through the instance's current public IP. A subsequent pipeline completed successfully, including SonarQube analysis and Quality Gate, Trivy critical OS scans, and Docker Hub image publishing. Another successful pipeline run was completed after assigning Jenkins `172.19.0.10` and updating the SonarQube webhook allowlist.

## Kubernetes Workloads

| Workload | Image / component | Replicas | Service / port |
|---|---|---:|---|
| Frontend | `abusufiyan70/chatapp-frontend:cf77b5f` | 2 | `chatapp-frontend:80` |
| Backend | `abusufiyan70/chatapp-backend:cf77b5f` | 1 | `chatapp-backend:5001` |
| MongoDB | MongoDB image pinned by digest | 1 | `mongo:27017` |

### MongoDB persistence

MongoDB uses a PersistentVolume and PersistentVolumeClaim backed by local storage on the worker node:
- StorageClass: `chatapp-local`
- PV: `chatapp-pv`, 5 GiB, ReadWriteOnce, Retain
- PVC: `mongo-pvc`
- Local path on worker: `/mnt/chatapp-mongodb`
- Node affinity: `k8s-worker-1`

The PV's Retain policy helps avoid automatic deletion of the underlying data when the claim is released. It is **not a backup**: data remains dependent on the worker node and its disk.

### Backend configuration and health

- Backend listens on port 5001.
- `PORT` and `NODE_ENV` are supplied through a ConfigMap.
- `MONGODB_URI` and `JWT_SECRET` are supplied through a Kubernetes Secret.
- Readiness checks require the database status to be connected.
- The `/health` endpoint is used for health monitoring.

### Frontend and Nginx routing

The Nginx configuration is baked into the frontend image:
- `/` serves React static files and falls back to `index.html` for client-side routes.
- `/api` proxies requests to `chatapp-backend:5001`.
- `/socket.io` proxies Socket.IO traffic and forwards WebSocket upgrade headers.

The frontend has two replicas. The backend currently has one replica because the application's Socket.IO state is in memory; scaling the backend safely would require a shared Socket.IO adapter and an appropriate session/traffic design.

## GitOps and Continuous Delivery — Next Phase

The Kubernetes manifests are maintained separately from the application source in the [ChatApp GitOps repository](https://github.com/Abusufiyan01/chatapp-gitops).

The intended responsibility split is:
- **This repository:** application source, Dockerfiles, Nginx configuration, Docker Compose, Jenkinsfile, CI and project-wide documentation.
- **GitOps repository:** Kubernetes namespace, Deployments, Services, ConfigMaps, Secret examples, storage resources, and Argo CD application configuration when added.

The next delivery milestone is to install Argo CD, connect it to the GitOps repository, and automate image-tag updates after Jenkins successfully publishes an image. Argo CD will then reconcile the cluster with the manifests stored in Git.

## Security and Reliability Practices

Implemented:
- Secrets are supplied through environment configuration or Kubernetes Secrets rather than baked into application images.
- Local `.env` files are excluded from version control.
- Dockerfiles use `.dockerignore` to keep environment files out of image build contexts.
- Jenkins uses a stored credential for Docker Hub authentication.
- SonarQube Quality Gate is enforced in CI.
- Trivy critical OS vulnerability findings fail the image scan stage.
- MongoDB is not exposed as a public application endpoint in the local Compose setup or Kubernetes ClusterIP configuration.
- Kubernetes workloads have resource requests/limits and health probes.
- MongoDB runs with a persistent volume.

Known limitations and follow-up hardening:
- Kubernetes Secret values are base64-encoded by default, not automatically encrypted at rest. Cluster-level encryption and RBAC hardening remain security tasks.
- MongoDB local PV storage is tied to the worker node and requires a separate backup/restore plan.
- The cluster is not highly available.
- The current backend is one replica because Socket.IO uses in-memory state.
- Security-group access should be restricted to trusted source IPs and only required ports.
- External Ingress is exposed through worker NodePort TCP 30080 over HTTP; TLS is not configured. The current demo endpoint is publicly reachable, so do not use real or sensitive credentials. Restrict the security-group source CIDR when practical; this is not a production security baseline.
- Cloudinary profile-picture uploads are intentionally not configured: the application supports Cloudinary, but credentials were not added to the Kubernetes Secret. Profile-picture upload therefore remains unavailable in the deployed environment and is outside the DevOps project's current scope.

## Validation and Current Results

The following have been completed and observed during project work:
- Docker Compose application startup and container healthchecks.
- Jenkins CI execution with SonarQube Quality Gate passing (Build #43).
- Trivy image scanning and Docker Hub publishing in the pipeline.
- Kubernetes cluster nodes reaching Ready state.
- MongoDB PV/PVC binding and MongoDB authentication.
- Backend health endpoint returning HTTP 200 with database status `connected`.
- Frontend Deployment reaching 2/2 ready replicas and the frontend Service receiving pod endpoints.
- Browser access to the application through a local port-forward and SSH tunnel.
- F5 NGINX Ingress installed with Helm; the IngressClass and application Ingress route `/`, `/api`, and `/socket.io` to the frontend and backend services. The app was accessed through a local Windows hosts-file entry and SSH tunnel to the worker NodePort; the worker NodePort returned HTTP 200.
- Two users successfully registering/logging in and exchanging real-time messages, validating the frontend, backend, Nginx proxy, and Socket.IO path.
- Jenkins EC2 Stop/Start recovery: Docker automatically restarted Jenkins, SonarQube, and PostgreSQL; PostgreSQL became healthy; the web interfaces and webhook were verified; a complete pipeline succeeded.
- Jenkins was subsequently assigned static Docker-network IP `172.19.0.10`; the SonarQube webhook allowlist was updated and another complete pipeline succeeded.

Cloudinary-based profile-picture upload is not part of the current project validation because external Cloudinary credentials were intentionally left out of scope.

## Repository Structure

```text
.
├── backend/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── src/
├── frontend/
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── .dockerignore
│   └── src/
├── docker-compose.yml
├── Jenkinsfile
├── .env.example
├── LICENSE
└── README.md
```

The application source folders contain the existing frontend and backend code. The DevOps-specific implementation in this repository includes the Dockerfiles, Nginx reverse-proxy configuration, Compose orchestration, Jenkins pipeline, and project documentation.

## Run the Application Locally

### Prerequisites

- Docker Desktop or Docker Engine
- Docker Compose v2
- Git

### Start

```bash
git clone https://github.com/Abusufiyan01/full-stack_chatApp.git
cd full-stack_chatApp
```

Create a local environment file from the template:

```bash
cp .env.example .env
# PowerShell:
Copy-Item .env.example .env
```

Edit `.env` with your own values, then build and start the services:

```bash
docker compose up -d --build
docker compose ps
```

Open **http://localhost:8081**.

Useful commands:

```bash
docker compose logs backend
docker compose logs frontend
docker compose logs mongo
docker compose down
```

`docker compose down` removes the containers and network but keeps the named MongoDB volume. Do not use `docker compose down -v` unless you intend to delete the database volume.

## Configuration and Secrets

Use `.env.example` as the local configuration template. Do not commit the real `.env` file or paste secret values into issues or documentation.

The application configuration includes MongoDB root credentials, the backend MongoDB connection string, and the JWT signing secret. The backend source also supports Cloudinary environment variables for image uploads, but Cloudinary integration is currently outside this project's deployment scope.

Kubernetes runtime values are managed separately using ConfigMaps and Secrets in the GitOps deployment. Only example secret files belong in Git; actual secret values must remain outside version control.

## Design Decisions and Scope

- **kubeadm on EC2 instead of managed Kubernetes:** provides hands-on cluster administration while avoiding managed-cluster control-plane charges.
- **Native Kubernetes YAML for the application:** used for direct learning of Deployments, Services, storage, configuration, and probes. Helm is used to install third-party infrastructure components such as the F5 NGINX Ingress Controller; Kustomize is not part of the current scope.
- **No paid AWS Load Balancer dependency:** the planned ingress access method must avoid automatically provisioning a paid AWS load balancer.
- **Dynu Dynamic DNS:** a free Dynu hostname provides a stable name for the worker's changing public IPv4 address. A root-protected curl configuration and update script on the worker are run by a systemd timer every five minutes. The update credential is stored only on the worker and must never be committed to Git.
- **No cert-manager in the initial scope:** TLS can be revisited once a suitable domain/certificate approach is selected.
- **No Gitleaks in the current pipeline scope:** secret scanning can be added as a later enhancement.
- **No Cloudinary dependency:** profile-picture upload is not required to demonstrate the DevOps delivery workflow.
- **No automated coverage claim:** a coverage-producing test suite is not currently available, so the SonarQube coverage threshold is not treated as achieved.

## Roadmap

| Phase | Work | Status |
|---|---|---|
| 1 | Source repository and application review | Completed |
| 2 | Dockerfiles, image builds, Docker Hub | Completed |
| 3 | Docker Compose, networking, persistence, healthchecks | Completed |
| 4 | Jenkins CI pipeline | Completed |
| 5 | SonarQube analysis, Quality Gate, Trivy scanning | Implemented |
| 6 | AWS EC2 infrastructure and kubeadm cluster | Implemented manually |
| 7 | Kubernetes MongoDB, backend, frontend deployment | Implemented and application tested |
| 8 | F5 NGINX Ingress Controller and controlled application access | Completed and tested |
| 9 | Argo CD and GitOps continuous delivery | Next |
| 10 | Jenkins-to-GitOps image tag automation | Planned |
| 11 | Prometheus, Grafana, metrics and dashboards | Planned |
| 12 | Terraform infrastructure automation | Planned |
| 13 | Backup/restore, security hardening, rollback and final project audit | Planned |

## Related Repository

### Kubernetes deployment manifests

The [ChatApp GitOps repository](https://github.com/Abusufiyan01/chatapp-gitops) is a supporting repository for Kubernetes deployment configuration. It is intentionally not the main project presentation page. Use it when reviewing the Kubernetes YAML, storage configuration, and deployment-specific notes.

## Credits and License

The original chat application source is based on [iemafzalhassan/full-stack_chatApp](https://github.com/iemafzalhassan/full-stack_chatApp) and is used under the license included in this repository. The DevOps implementation and infrastructure work are documented here.

See [LICENSE](LICENSE) for license details.
