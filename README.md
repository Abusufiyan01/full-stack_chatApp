# ChatApp — End-to-End DevOps & GitOps Project

> A hands-on DevOps portfolio project demonstrating how a full-stack application is containerized, continuously integrated, security-scanned, deployed to Kubernetes on AWS, managed through GitOps, monitored, and configured to send operational alerts.

**Project status (last documented: 1 January 2027): Active and in progress — not yet complete.**

This is the main public-facing project document for recruiters, interviewers, engineers, friends, and anyone reviewing the repositories. It separates implemented and verified work from planned work and known limitations.

## At a glance

| Item | Details |
|---|---|
| Project | ChatApp — End-to-End DevOps & GitOps |
| Application | Real-time full-stack chat application |
| DevOps focus | CI/CD, containers, Kubernetes, GitOps, monitoring, alerting |
| Cloud | AWS EC2, region ap-south-1 |
| Kubernetes | Self-managed kubeadm cluster: one control-plane and one worker |
| Source repository | [full-stack_chatApp](https://github.com/Abusufiyan01/full-stack_chatApp) |
| Kubernetes/GitOps repository | [chatapp-gitops](https://github.com/Abusufiyan01/chatapp-gitops) |
| Container registry | [Docker Hub — abusufiyan70](https://hub.docker.com/u/abusufiyan70) |
| Demo endpoint | [http://mychatapp.mywire.org:30080](http://mychatapp.mywire.org:30080) (HTTP; depends on EC2 instances being running) |
| Delivery path | Jenkins → SonarQube → Trivy → Docker Hub → GitOps → Argo CD → Kubernetes |
| Monitoring | Prometheus, Grafana, Alertmanager, Telegram |
| Overall status | CI/GitOps deployment and monitoring/notification paths tested; hardening and further demonstrations remain |

> **Demo safety:** The public demo uses HTTP, not HTTPS. Do not use real or sensitive credentials. The hostname/IP can change or become unavailable when EC2 instances are stopped or restarted.

## 1. Project purpose

The goal is to build and operate a realistic DevOps delivery workflow around an existing application, rather than only deploying containers once.

The project demonstrates:
1. Understanding and running an existing full-stack application.
2. Containerizing frontend and backend.
3. Running the application locally with Docker Compose.
4. Building a Jenkins CI pipeline.
5. Integrating SonarQube analysis and a Quality Gate.
6. Scanning container images with Trivy and publishing versioned images to Docker Hub.
7. Building a self-managed Kubernetes cluster on AWS EC2 using kubeadm.
8. Deploying frontend, backend, and MongoDB with Kubernetes YAML.
9. Exposing the app through an NGINX Ingress Controller and NodePort.
10. Maintaining Kubernetes desired state in a separate GitOps repository.
11. Automating image-tag promotion from Jenkins and reconciling it with Argo CD.
12. Collecting metrics with Prometheus, visualizing them in Grafana, and sending alerts through Telegram.
13. Continuing with failure/rollback exercises, infrastructure as code, backup/restore, and security/reliability hardening.

The original application is an existing workload. The primary engineering focus is the DevOps platform, automation, infrastructure, deployment workflow, and operations around it.

## 2. Application overview

ChatApp is a real-time chat application with a React frontend, an Express backend, Socket.IO communication, and MongoDB persistence.

| Component | Technology | Responsibility |
|---|---|---|
| Frontend | React 18, Vite, JavaScript | User interface and chat experience |
| Frontend state/requests | Zustand, Axios, React Router | Client state, API requests, navigation |
| Backend | Node.js, Express | REST API, authentication, messages |
| Real-time | Socket.IO | Real-time messaging and online presence |
| Authentication | JWT, bcryptjs, cookies | Authentication and protected routes |
| Database | MongoDB, Mongoose | User and message persistence |
| Web serving | NGINX | Serves built frontend and proxies API/WebSocket traffic |

### Application request flow

~~~text
Browser
  |
  v
NGINX / Ingress
  |-- /             --> React frontend
  |-- /api          --> Express backend
  |-- /socket.io    --> Express + Socket.IO backend
                              |
                              v
                           MongoDB
~~~

The backend exposes a /health endpoint. The Kubernetes backend readiness check also verifies database connectivity.

## 3. End-to-end DevOps architecture

~~~text
Application source (GitHub)
          |
          v
    Jenkins Pipeline
          |
          +--> SonarQube analysis --> Quality Gate
          |
          +--> Build frontend/backend images
          |
          +--> Trivy image scans
          |
          +--> Push versioned images to Docker Hub
          |
          +--> Update image tags in GitOps repository
                          |
                          v
                   Argo CD detects Git change
                          |
                          v
                  Reconcile Kubernetes state
                          |
                          v
                 AWS kubeadm Kubernetes cluster
                    |         |          |
                    v         v          v
                 Frontend  Backend    MongoDB
                  2 pods    1 pod      1 pod
                    |
                    v
             F5 NGINX Ingress
                    |
                    v
             Public HTTP demo

Kubernetes/node metrics --> Prometheus --> Grafana dashboards
                                    |
                                    v
                                Alertmanager
                                    |
                                    v
                              Telegram bot
~~~

### AWS infrastructure layout

- AWS region: ap-south-1.
- A dedicated VPC, subnet, and Kubernetes node security group are used.
- Kubernetes runs on two EC2 instances: one control-plane and one worker.
- Nodes use Ubuntu and containerd.
- Calico provides pod networking using VXLAN mode.
- Jenkins and SonarQube run on a separate EC2 CI host.
- This is a small learning/portfolio environment, not a highly available production cluster.

## 4. Technology stack

| Area | Technology | Status |
|---|---|---|
| Source control | Git, GitHub | Implemented |
| Frontend | React, Vite, Zustand, Axios | Existing app |
| Backend | Node.js, Express, Socket.IO | Existing app |
| Database | MongoDB | Docker Compose and Kubernetes |
| Containers | Docker, Dockerfiles | Implemented |
| Local orchestration | Docker Compose | Implemented |
| Web server/proxy | NGINX | Implemented |
| Registry | Docker Hub | Images published |
| CI | Jenkins | Implemented |
| Static analysis | SonarQube | Analysis and Quality Gate |
| Image scanning | Trivy | Pipeline integration |
| Cloud | AWS EC2, VPC, subnet, security groups | Provisioned |
| Kubernetes | kubeadm, kubectl | Deployed |
| Runtime | containerd | Implemented |
| CNI | Calico | Implemented |
| Ingress | F5 NGINX Ingress Controller | Deployed |
| Dynamic DNS | Dynu, curl, systemd timer | Configured on worker |
| GitOps/CD | Argo CD | Deployed and integrated |
| Metrics | Prometheus | Deployed |
| Dashboards | Grafana | Deployed |
| Alert routing | Alertmanager | Reconciled and available |
| Notifications | Telegram bot | Test notification received |
| Infrastructure as code | Terraform | Planned |
| Backup/restore | MongoDB recovery exercise | Planned |

## 5. Continuous Integration — Jenkins

The pipeline is defined in the root-level Jenkinsfile.

### Pipeline stages

1. **Checkout:** checks out application source and captures full/short Git commit identifiers.
2. **Verify tools:** checks Docker and Git availability.
3. **SonarQube Analysis:** runs SonarScanner and publishes source analysis.
4. **Quality Gate:** waits for the SonarQube result and aborts the pipeline if the gate fails.
5. **Build images:** builds backend and frontend images tagged with Jenkins build number and short Git commit.
6. **Trivy Scan:** scans images for critical operating-system package vulnerabilities. Critical OS findings fail the pipeline. Backend library findings are exported as JSON under a non-blocking policy.
7. **Push to Docker Hub:** authenticates using a Jenkins credential and publishes both image tags.
8. **Update GitOps Repository:** checks out the GitOps repository, updates backend/frontend image tags, checks the diff, commits, and pushes to main.
9. **Post-build:** logs out of Docker Hub and archives available Trivy JSON reports.

Image names:
- abusufiyan70/chatapp-backend:<build-number-or-short-commit>
- abusufiyan70/chatapp-frontend:<build-number-or-short-commit>

Jenkins uses stored credentials for Docker Hub and GitOps access; credentials are not embedded in the Jenkinsfile. The pipeline retains the latest ten builds.

**Quality/security scope:** SonarQube Quality Gate is enforced. Trivy's critical OS scan is blocking; backend library findings are archived for review and are not currently a blocking gate. A complete automated test suite with coverage output is not currently claimed.

### CI host

Jenkins and SonarQube run as containers on a separate EC2 instance. Jenkins, SonarQube, and PostgreSQL are connected through the private Docker bridge network ci-network. Jenkins uses a persistent named volume for /var/jenkins_home and has Docker socket access for image builds.

Jenkins was assigned static address 172.19.0.10 on the private Docker network, and the SonarQube webhook allowlist was adjusted. An EC2 Stop/Start recovery test was performed: Docker restarted the CI containers, PostgreSQL returned healthy, and a subsequent pipeline succeeded.

## 6. Containerization and local deployment

Separate Dockerfiles are maintained for the backend and frontend.

### Backend image
- Node.js Alpine base image.
- Installs locked dependencies with npm ci.
- Copies backend source.
- Exposes port 5001.
- Starts with npm start.

### Frontend image
Uses a multi-stage build:
1. Node.js Alpine installs dependencies and runs the Vite production build.
2. NGINX Alpine serves the generated dist directory.
3. The project's NGINX configuration is copied into the runtime image.

### Docker Compose

| Service | Purpose | Local port |
|---|---|---:|
| mongo | MongoDB with named persistent volume and health check | Not published |
| backend | Express / Socket.IO API | 5001 |
| frontend | NGINX serving React and proxying API traffic | 8081 → 80 |

Compose includes MongoDB and backend health checks and starts dependent services in health-aware order.

## 7. Kubernetes on AWS

### Cluster platform

| Component | Configuration |
|---|---|
| Bootstrap | kubeadm |
| Kubernetes | v1.37.4 |
| Container runtime | containerd 2.2.2 |
| CNI | Calico v3.33.1 |
| Calico mode | VXLAN Always |
| Nodes | 1 control-plane + 1 worker |
| Application namespace | chatapp |
| Monitoring namespace | monitoring |
| Ingress class | chatapp-nginx |

### Application workloads

| Workload | Last recorded image/component | Desired replicas | Service port |
|---|---|---:|---:|
| Frontend | abusufiyan70/chatapp-frontend:8aa4631 | 2 | 80 |
| Backend | abusufiyan70/chatapp-backend:8aa4631 | 1 | 5001 |
| MongoDB | MongoDB image pinned by digest | 1 | 27017 |

The image tags above are from the last recorded successful Jenkins-to-GitOps deployment and may change after later builds.

### Kubernetes practices

- Native Kubernetes YAML is used for the application workloads.
- Deployments and ClusterIP Services provide workload management and service discovery.
- ConfigMaps provide non-sensitive configuration.
- Kubernetes Secrets provide sensitive application/database values.
- CPU and memory requests/limits are configured.
- Liveness and readiness probes are configured; backend readiness checks database connectivity.
- MongoDB is not exposed through a public Service.
- Argo CD manages the selected application manifests from Git.

### MongoDB storage

MongoDB uses a worker-local PersistentVolume:
- StorageClass: chatapp-local
- PV: chatapp-pv, capacity 5 GiB, ReadWriteOnce, Retain
- PVC: mongo-pvc
- Local worker path: /mnt/chatapp-mongodb
- Node affinity: worker node

The Retain policy is not a backup. Data remains dependent on the worker node and its storage; a separate backup/restore procedure is required.

### Ingress and public access

F5 NGINX Ingress Controller was installed using Helm. It watches the chatapp namespace and uses ingress class chatapp-nginx.

| Protocol | NodePort |
|---|---:|
| HTTP | 30080 |
| HTTPS listener | 30443 |

Ingress routing:

| Path | Service | Port |
|---|---|---:|
| / | chatapp-frontend | 80 |
| /api | chatapp-backend | 5001 |
| /socket.io | chatapp-backend | 5001 |

Socket.IO/WebSocket proxy configuration and extended proxy timeouts are included.

The Dynu hostname mychatapp.mywire.org provides the public demo name. A worker-side script and systemd timer update the DNS record to follow the worker's changing public IPv4 address. The update credential is stored on the worker and must not be committed to Git.

## 8. GitOps continuous delivery — Argo CD

Kubernetes application manifests are maintained separately in [Abusufiyan01/chatapp-gitops](https://github.com/Abusufiyan01/chatapp-gitops).

| Repository | Responsibility |
|---|---|
| full-stack_chatApp (this repository) | Application source, Dockerfiles, NGINX config, Docker Compose, Jenkinsfile, CI, main project documentation |
| chatapp-gitops | Kubernetes Deployments, Services, ConfigMaps, MongoDB resources, Ingress, Argo CD Application, deployment documentation |

### Argo CD configuration
- Application: chatapp
- Source: GitOps repository, branch main, repository root with an explicit manifest include list
- Destination namespace: chatapp
- Automated sync: enabled
- Self-heal: enabled
- Pruning: disabled intentionally

### Verified Jenkins → GitOps → Argo CD flow

1. Jenkins built and scanned frontend/backend images.
2. Jenkins pushed images to Docker Hub.
3. Jenkins updated both image tags in the GitOps repository.
4. Jenkins committed and pushed the GitOps change.
5. Argo CD detected the Git revision and synchronized the application.
6. Argo CD reported chatapp as Synced and Healthy.
7. Kubernetes reported backend 1/1, frontend 2/2, and MongoDB 1/1 available at the recorded check.
8. The user confirmed the deployed application was working.

The last recorded Deployment image tag was 8aa4631.

**Scope distinction:** Jenkins-to-GitOps image promotion and Argo CD reconciliation have been tested. Automatic Jenkins triggering from every GitHub source push is a separate behaviour and should not be claimed until webhook/trigger behaviour is independently verified. A controlled rollback demonstration is also pending.

## 9. Monitoring, dashboards, and alerting

The monitoring stack was deployed in namespace monitoring using prometheus-community/kube-prometheus-stack Helm chart version 96.13.1.

| Component | Role | Recorded state |
|---|---|---|
| Prometheus | Scrapes/stores time-series metrics | Deployed |
| Grafana | Dashboards and metric exploration | Deployed and accessed |
| Alertmanager | Groups/routes alerts | Reconciled and available |
| Prometheus Operator | Manages Prometheus/Alertmanager resources | Deployed |
| kube-state-metrics | Kubernetes object/state metrics | Deployed |
| node-exporter | Node operating-system metrics | Deployed |

Metrics Server is installed separately for Kubernetes resource metrics; it is not a replacement for Prometheus.

### Metrics and dashboards validated

Provisioned Kubernetes and Node Exporter dashboards are available in Grafana. Prometheus queries checked during setup included:
- up — scrape target status.
- kube_node_info — Kubernetes node information.
- node_memory_MemAvailable_bytes — available node memory.
- CPU utilization derived from node_cpu_seconds_total.
- Grafana scrape target status.

Grafana initially experienced a memory-related readiness/restart issue. Its memory limit was increased to 768Mi, after which the replacement pod became Ready.

### Custom alert rules

Six custom Prometheus alert rules were accepted by the Prometheus Operator:

| Alert | Detection | Severity |
|---|---|---|
| ChatAppDeploymentReplicasMismatch | Available ChatApp replicas below desired replicas | Warning |
| ChatAppContainerRestart | Increase in ChatApp container restart count | Warning |
| ChatAppCrashLooping | ChatApp container waiting in CrashLoopBackOff | Critical |
| NodeHighCPU | Node CPU utilization above 80% | Warning |
| NodeHighMemory | Node memory usage above 85% | Warning |
| NodeDiskSpaceLow | Root filesystem available space below 10% | Critical |

### Telegram integration

Alertmanager sends routed alerts to a Telegram bot.
- The bot token is stored in Kubernetes Secret telegram-bot-token in namespace monitoring.
- The token is not stored in Git or this documentation.
- The chart's Watchdog route is directed to a defined null receiver to suppress that notification.
- Alertmanager was verified with READY=1, RECONCILED=True, and AVAILABLE=True.
- A temporary TelegramNotificationTest alert fired and Telegram delivery was confirmed by the user.

This verifies the notification path, not every possible failure scenario. Controlled workload-failure tests and alert tuning remain planned.

### Monitoring limitations

This is a learning environment, not a production-grade monitoring platform:
- Prometheus uses one replica and emptyDir storage.
- Prometheus retention is 2 days with a 2GB retention-size cap; data is ephemeral across pod recreation/replacement.
- Grafana persistence is disabled.
- Alertmanager uses one replica.
- No durable monitoring backup or high-availability configuration is claimed.
- Some kubeadm control-plane component and kube-proxy scrape targets were previously down due to connection refusal. They were not modified during Telegram integration and remain a follow-up investigation.

## 10. Security and reliability

### Implemented
- Secrets are supplied through runtime environment configuration or Kubernetes Secrets, not baked into images.
- Local .env files are excluded from version control; Docker build contexts use .dockerignore.
- Jenkins uses stored credentials for Docker Hub and GitOps access.
- SonarQube Quality Gate is enforced in CI.
- Trivy critical OS vulnerability findings fail the image scan stage.
- MongoDB is internal and not exposed through a public Service.
- Kubernetes workloads have resource requests/limits and health probes.
- MongoDB uses a PersistentVolume/PersistentVolumeClaim.
- Argo CD automated sync and self-healing are enabled for selected application manifests.
- Telegram bot token is stored in a Kubernetes Secret and excluded from Git.

### Known limitations
1. **No high availability:** one control-plane and one worker; small single-instance CI/monitoring services.
2. **MongoDB storage dependency:** worker-local storage means worker/disk loss can cause data loss. Retain is not backup.
3. **Backup/restore not yet verified:** a tested MongoDB recovery procedure remains planned.
4. **Backend scaling:** backend is one replica. Socket.IO state is in memory; safe scaling needs a shared adapter/session and traffic design.
5. **HTTP-only demo:** public access is HTTP on NodePort 30080; TLS is not configured for the demo.
6. **Kubernetes Secrets:** base64 encoding alone is not encryption at rest. RBAC and cluster-level encryption hardening remain.
7. **Cloudinary:** source code supports Cloudinary, but credentials were not configured in Kubernetes. Profile-picture upload is not claimed as working in the deployed environment.
8. **Trivy policy:** critical OS findings block the build; library findings are archived for review under a non-blocking policy.
9. **Test coverage:** a coverage-producing automated test suite is not currently claimed.
10. **Monitoring durability:** Prometheus storage is ephemeral, Grafana persistence is disabled, and Alertmanager has one replica.
11. **Network exposure:** administrative interfaces should be restricted to trusted source IPs. Do not use sensitive credentials on the public demo.
12. **Scrape gaps:** some kubeadm control-plane and kube-proxy targets were previously down and remain to be investigated.

## 11. Verified milestones and evidence

### Application and container foundation
- Built separate frontend and backend Docker images.
- Ran MongoDB, backend, and frontend with Docker Compose.
- Configured Compose health checks and persistent MongoDB volume.
- Configured NGINX to serve the frontend and proxy API/Socket.IO requests.

### Jenkins, SonarQube, Trivy, Docker Hub
- Configured Jenkins checkout, tool verification, SonarQube analysis, Quality Gate, image build, Trivy scan, and Docker Hub publishing.
- SonarQube Quality Gate returned OK in a successful pipeline run (Build #43 was a previously recorded successful run).
- Trivy critical OS scan gate passed in the successful pipeline run.
- Images were pushed with build and short-commit tags.
- Jenkins CI host recovered through an EC2 Stop/Start test; containers restarted and a subsequent pipeline succeeded.

### Kubernetes and application deployment
- Created kubeadm cluster on AWS EC2 with Calico networking.
- Deployed MongoDB, backend, and frontend in namespace chatapp.
- Configured MongoDB persistent storage, ConfigMaps, Secrets, Services, probes, and resource requests/limits.
- Installed F5 NGINX Ingress Controller with Helm.
- Validated browser access and application functionality, including login and real-time chat.

### GitOps delivery
- Added Jenkins GitOps image-update stage.
- Verified Jenkins committed and pushed updated backend/frontend image tags.
- Verified Argo CD synchronization and healthy application status.
- Verified image tag 8aa4631 in both Deployments at the recorded successful run.
- Verified backend 1/1, frontend 2/2, MongoDB 1/1 available.

### Monitoring and alerting
- Deployed Prometheus, Grafana, Alertmanager, Prometheus Operator, kube-state-metrics, and node-exporter.
- Validated node/Kubernetes metrics and provisioned dashboards.
- Created six custom alert rules and verified Prometheus Operator acceptance.
- Corrected Alertmanager configuration and verified reconciliation.
- Fired a temporary test alert and confirmed Telegram notification delivery.

## 12. Roadmap

| Priority | Remaining task | Goal |
|---:|---|---|
| 1 | Controlled ChatApp failure exercise | Observe Kubernetes recovery, Prometheus alert state, and Telegram notification |
| 2 | Alert tuning | Review false positives and recovery notifications |
| 3 | Source-push trigger verification | Inspect GitHub webhook/Jenkins trigger and test automatic build |
| 4 | Controlled rollback | Revert a GitOps image change and verify Argo CD restores previous version |
| 5 | Investigate scrape gaps | Review kubeadm control-plane and kube-proxy targets carefully |
| 6 | MongoDB backup/restore | Implement and test database recovery |
| 7 | Terraform | Plan/import existing AWS resources carefully before managing them as code |
| 8 | Security/reliability review | Review RBAC, Secrets, security groups, probes, resources, and recovery |
| 9 | Portfolio evidence | Capture safe architecture diagrams, screenshots, pipeline evidence, and demo walkthrough |

The project should remain labelled **in progress** until remaining milestones are implemented and verified.

## 13. Repository structure

### Application and CI repository (this repository)

~~~text
full-stack_chatApp/
├── backend/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── src/
├── frontend/
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── .dockerignore
│   └── src/
├── jenkins/
│   ├── Dockerfile
│   └── docker-compose.yml
├── sonarqube/
│   └── docker-compose.yml
├── docker-compose.yml
├── Jenkinsfile
├── sonar-project.properties
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
~~~

### GitOps repository

The [chatapp-gitops repository](https://github.com/Abusufiyan01/chatapp-gitops) contains:
- backend/ — backend Deployment, Service, and ConfigMap.
- frontend/ — frontend Deployment and Service.
- mongodb/ — MongoDB Deployment, Service, storage class, PV/PVC, and safe example configuration.
- ingress/ — ChatApp Ingress resources.
- nginx-ingress/ — F5 NGINX Ingress Helm values.
- argocd/ and platform/argocd/ — Argo CD Application and supporting configuration.
- PROJECT-STATUS.md, MANUAL-CHANGES.md, DECISION-LOG.md, and CLAUDE-PROJECT-HANDOFF.md — detailed project records and handoff notes.

## 14. Run the application locally

### Prerequisites
- Git
- Docker Desktop or Docker Engine
- Docker Compose v2

### Clone and start

~~~bash
git clone https://github.com/Abusufiyan01/full-stack_chatApp.git
cd full-stack_chatApp
~~~

Create .env from the template:

~~~bash
cp .env.example .env
~~~

On Windows PowerShell:

~~~powershell
Copy-Item .env.example .env
~~~

Edit .env with your own values. Never commit the real file.

~~~bash
docker compose up -d --build
docker compose ps
~~~

Open **http://localhost:8081**.

Useful commands:

~~~bash
docker compose logs backend
docker compose logs frontend
docker compose logs mongo
docker compose down
~~~

docker compose down removes containers and network but retains the named MongoDB volume. Do not use docker compose down -v unless you intend to delete the database volume.

## 15. Configuration and secret handling

- Use .env.example as the local configuration template.
- Do not commit .env, passwords, JWT secrets, Docker Hub credentials, GitHub credentials, Telegram bot tokens, or Dynu update credentials.
- Kubernetes runtime secrets are created outside Git-tracked example files.
- Telegram bot token is stored in Kubernetes Secret telegram-bot-token in namespace monitoring.
- Never paste secrets into public issues, screenshots, logs, README files, or interview material.
- Example files are templates only and do not contain working credentials.

## 16. Design decisions

- **kubeadm instead of managed Kubernetes:** provides hands-on cluster administration and avoids managed control-plane charges.
- **AWS EC2:** provides cloud-hosted Linux nodes for Kubernetes and CI services.
- **Native YAML for ChatApp:** makes Deployments, Services, storage, probes, and configuration explicit. Helm is used for third-party components such as NGINX Ingress and the monitoring stack.
- **Separate GitOps repository:** separates application source/CI from Kubernetes desired state.
- **Argo CD self-heal enabled, prune disabled:** demonstrates reconciliation while reducing automatic resource deletion risk.
- **NodePort instead of a paid cloud load balancer:** keeps demo infrastructure cost-conscious.
- **Dynu dynamic DNS:** provides a stable hostname when the worker's public IPv4 changes.
- **Single backend replica:** avoids unsafe scaling of the current in-memory Socket.IO design.
- **Ephemeral monitoring storage:** chosen for learning/cost constraints; not a durable monitoring design.
- **No TLS or External Secrets completion claim:** these are not part of the demonstrated project scope.
- **No Cloudinary deployment claim:** Cloudinary is not configured in the Kubernetes runtime.

## 17. Project documentation and links

| Resource | Link |
|---|---|
| Main application + DevOps repository | [full-stack_chatApp](https://github.com/Abusufiyan01/full-stack_chatApp) |
| Kubernetes manifests + GitOps repository | [chatapp-gitops](https://github.com/Abusufiyan01/chatapp-gitops) |
| Current GitOps project status | [PROJECT-STATUS.md](https://github.com/Abusufiyan01/chatapp-gitops/blob/main/PROJECT-STATUS.md) |
| Manual implementation notes | [MANUAL-CHANGES.md](https://github.com/Abusufiyan01/chatapp-gitops/blob/main/MANUAL-CHANGES.md) |
| Decision log | [DECISION-LOG.md](https://github.com/Abusufiyan01/chatapp-gitops/blob/main/DECISION-LOG.md) |
| Project handoff | [CLAUDE-PROJECT-HANDOFF.md](https://github.com/Abusufiyan01/chatapp-gitops/blob/main/CLAUDE-PROJECT-HANDOFF.md) |
| Docker Hub account | [abusufiyan70](https://hub.docker.com/u/abusufiyan70) |
| Public demo | [mychatapp.mywire.org:30080](http://mychatapp.mywire.org:30080) |

## 18. Credits and license

The original chat application source is based on [iemafzalhassan/full-stack_chatApp](https://github.com/iemafzalhassan/full-stack_chatApp). The original project license is included in this repository.

The DevOps implementation documented here covers containerization, CI pipeline, cloud infrastructure, Kubernetes deployment, GitOps delivery, monitoring, alerting, and operational work carried out around that application.

See LICENSE for license details.

---

**Project statement:** This is an actively developed, hands-on DevOps portfolio project. Achievements are based on implemented configurations and observed tests; remaining work and limitations are stated openly rather than presented as completed production capabilities.
