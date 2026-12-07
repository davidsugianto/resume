# Portfolio — David Sugianto

## 1. Self-Service Service Scaffolding (Cekat)

**Context:** At Cekat, shipping a new service depended on asking the right person. Repos, cloud resources, secrets and namespaces were set up by hand, and each "how do I deploy" question got a different answer.

**Solution:** Built protected scaffold workflows that turn a service request into reviewed PRs: the service repo, cloud manifests (IAM, Artifact Registry, Secret Manager, service accounts), deployment values and namespace admission. Added language selection and validation before the repo is created, pinned service boilerplates, and multi-environment runs that open stacked PRs. Built a reference service to test the whole path end to end.

**Stack:** GitHub Actions, Terragrunt/OpenTofu, Helm, Argo CD, GCP

**Impact:**

- Onboarded 16+ services through the same PR-reviewed path
- Every new service gets the same repo, cloud and deployment setup
- No new service needs a manual ticket to a platform engineer

---

## 2. SDLC Release Pipeline (Cekat)

**Context:** Releases had no shared pipeline, and production deploys relied on individual knowledge. Staging and production needed one repeatable, auditable way to ship.

**Solution:** Built a shared pipeline on GitHub Actions and Argo CD. It builds an image once and promotes the same image from dev to staging to production. Production deploys only from release branches, behind protected approval. A release counts as finished only when Argo CD reports Synced and Healthy. Rollback is a single Git commit that restores manifests and provenance. Added a recorded emergency bypass, a QA window after deploy, and build-time secrets from Secret Manager through BuildKit. Targets are chosen by System and GKE cluster, which made dedicated clusters possible.

**Stack:** GitHub Actions, Argo CD, Docker BuildKit, Google Secret Manager, Helm

**Impact:**

- Production runs the same image that passed staging
- Rollback takes one step
- No secret values in images or logs
- Dedicated clusters added without per-System configuration fields

---

## 3. Argo CD Hub, SSO and Access Control (Cekat)

**Context:** Dev, staging and production clusters were managed separately, and access to internal tools was granted by hand with no per-team boundaries.

**Solution:** Brought six GKE clusters under one Argo CD hub. Set up Google SSO through Dex, with group lookup on Workload Identity and no static keys. Wrote an RBAC generator and a reconcile workflow that open PRs from one team-ownership file and never grant delete. Extended SSO with per-team read and write access to RedisInsight, the Temporal UI and the RabbitMQ management UI.

**Stack:** Argo CD, Dex, Workload Identity, Kubernetes RBAC, Google Workspace, GitHub Actions

**Impact:**

- One hub shows desired state for every workload cluster
- Access is granted per team from a single ownership file
- No static credentials for group lookup

---

## 4. Stateful Platform Services (Cekat)

**Context:** Teams shared one RabbitMQ vhost with a default user, and queues, caches and workflow engines had no ownership boundaries or standard way to request them.

**Solution:** Set up four isolated self-hosted Temporal services, each with its own project, service account, secrets, namespace and release. Added a platform RabbitMQ cluster with a vhost, scoped user and permissions per request, and Redis/Valkey with a Terraform module for Memorystore. Built scaffolders so each is requested through a PR, with per-team access and Google SSO on the web UIs.

**Stack:** Temporal, RabbitMQ, Redis/Valkey, Memorystore, Terraform, Helm, Dex

**Impact:**

- Each Temporal service is independent, with its own owner
- Queues and caches are requested through PRs, not by hand
- Teams reach the management UIs through SSO with their own access level

---

## 5. Datadog and OpenTelemetry Observability (Cekat)

**Context:** Platform components and cloud services reported little to Datadog, and metric volume and cost were growing without limits.

**Solution:** Added Datadog and OpenTelemetry metrics for GCP, Managed Kafka, Cloudflare, Argo CD, Argo Rollouts, MongoDB Atlas, RabbitMQ, Redis and Supabase, with metric allowlists to cut volume. Wrote Terraform modules for Datadog monitors, dashboards and metric tags. Built an in-cluster HTTP/gRPC synthetic runner with scheduling guardrails, monitors and a dashboard.

**Stack:** Datadog, OpenTelemetry, Terraform, Kubernetes, GCP

**Impact:**

- Platform and data services have metrics and monitors
- Allowlists cut metric volume
- Monitors and dashboards live in code
- Synthetic checks test services from inside the cluster

---

## 6. Predictive Capacity Planning System

**Context:** Tokopedia's peak campaigns (e.g., Harbolnas, Ramadan sale) required infrastructure provisioning weeks in advance. Teams relied on manual, assumption-based estimates — often over-provisioning (wasted cost) or under-provisioning (outage risk).

**Solution:** Designed a forecasting pipeline using Facebook Prophet that ingests business GMV targets, models historical QPS traffic patterns, and outputs per-service machine CPU spec recommendations. The system accounts for seasonality, growth trends, and campaign multipliers to produce infrastructure plans aligned with actual demand.

**Stack:** Go, Python, Prophet, ClickHouse, RocketMQ, ByteCloud APIs

**Impact:**

- Eliminated guesswork in capacity planning — all provisioning backed by data-driven forecasts
- Enabled cost-optimized scaling: right-sized infrastructure for each campaign window

---

## 7. Unified Service Metadata Platform

**Context:** Tokopedia's service topology was scattered across 10+ disconnected systems — CMDB, monitoring tools, deployment pipelines, and resource inventories each held partial views. No single source of truth existed for what services ran where, their dependencies, or their criticality.

**Solution:** Architected a centralized platform that ingests metadata from TCE, Redis, RDS, and other infrastructure systems in real time, normalizing and correlating records into a unified service graph. The platform tracks ownership, dependencies, SLO compliance, and multi-VDC placement for every service.

**Stack:** Go, ClickHouse, Redis, PostgreSQL, RocketMQ, ByteCloud APIs

**Impact:**

- Consolidated 10+ fragmented systems into one authoritative source
- Achieved 96.6% high-availability coverage and 100% multi-VDC resilience for P0/P1 services
- Enabled proactive risk assessment — teams could see blast radius and dependency chains before changes

---

## 8. SDLC Analytics Platform

**Context:** Engineering leadership lacked visibility into the software delivery lifecycle across business lines. Metrics like lead time, deployment frequency, and change failure rate were compiled manually in spreadsheets — slow, error-prone, and often stale by the time they reached decision-makers.

**Solution:** Built an analytics platform that instruments CI/CD pipelines, version control, and incident management tools to compute DORA metrics and quality indicators in near real-time. Dashboards surface trends by team, service, and business line, with drill-down into specific bottlenecks.

**Stack:** Go, PostgreSQL, ClickHouse, RocketMQ, ByteCloud APIs

**Impact:**

- Eliminated manual reporting — metrics available live instead of weekly spreadsheets
- Leadership gained real-time quality insights, accelerating data-driven decisions
- Bottleneck visibility drove targeted process improvements across teams

---

## 9. Cloud Migration Automation & Observability

**Context:** Tokopedia's migration to ByteCloud involved hundreds of online applications. Manual validation of migration readiness, infrastructure health checks, and cutover monitoring would have required an unsustainable amount of SRE toil.

**Solution:** Engineered automation tooling that validates pre-migration prerequisites (resource mappings, network policies, security groups), orchestrates staged cutovers, and provides real-time dashboards tracking migration progress, service health, and rollback readiness.

**Stack:** Go, PostgreSQL, BigQuery, NewRelic, Prometheus, GCP APIs, AWS APIs, ByteCloud APIs

**Impact:**

- Reduced manual migration effort by 90%
- Real-time visibility into infrastructure health and cutover readiness
- Supported cross-functional teams through validation and post-migration monitoring

---

## 10. Ephemeral Port Monitoring

**Context:** During Tokopedia's cloud migration to ByteCloud, some services experienced intermittent failures calling other services. Root cause analysis traced the issue to ephemeral port exhaustion on proxy servers — when all available ephemeral ports were consumed, new outbound connections failed, causing cascading service disruptions.

**Solution:** Initiated and led an ad-hoc project to build an Ephemeral Port Exporter that scrapes Linux kernel port usage metrics (`/proc/net/tcp`, `/proc/net/udp`) and exposes them as Prometheus metrics. Collaborated with the team to design dashboards in Grafana that track port utilization trends, connection states, and saturation thresholds, giving early warning before exhaustion occurs.

**Stack:** Go, Prometheus, Grafana, Linux kernel (/proc/net), ByteCloud

**Impact:**
- Proactive detection of port exhaustion before it caused service disruptions
- Eliminated repeated outages linked to ephemeral port depletion on transit proxies
- Improved overall system reliability during cloud migration with proper monitoring coverage

---

## 11. Cloud Cost Platform (FinOps)

**Context:** Tokopedia's multi-cloud (GCP, AWS, Alibaba Cloud) footprint made cost attribution difficult. Engineering teams had no visibility into their own infrastructure spend, and finance relied on monthly cloud provider invoices with minimal granularity.

**Solution:** Built a cost intelligence platform that ingests billing data from GCP and other providers into BigQuery, enriches it with organizational metadata (team, service, environment), and surfaces it through Looker Studio dashboards. Teams can drill into their spend by service, region, and resource type. Budget alerts and anomaly detection flag unexpected cost spikes.

**Stack:** Go, Redis, BigQuery, Apache Superset, Google Looker Studio, GCP APIs, AWS APIs, Alibaba Cloud APIs

**Impact:**

- Unified cost reporting across cloud providers
- Enabled team-level budgeting and resource planning
- Anomaly detection caught cost spikes before they became billing surprises

---

## 12. Distributed Cloud Infrastructure Event Platform

**Context:** Cloud infrastructure changes (instance provisioning, disk snapshots, network ACL updates) happened across multiple providers and regions, with no unified audit trail or automation trigger mechanism.

**Solution:** Designed an event-driven platform using GCP Pub/Sub and Go microservices that captures infrastructure lifecycle events from cloud provider APIs and webhooks, normalizes them into a common schema, and fans out to downstream automation workflows (compliance checks, cost tagging, inventory updates).

**Stack:** Go, GCP Pub/Sub, BigQuery

**Impact:**

- Full audit trail of infrastructure changes across cloud providers
- Enabled automated compliance and tagging workflows triggered by real-time events
- Foundation for future self-healing and auto-remediation automation

---

## 13. Containerized Infrastructure & CI/CD (Halalnode)

**Context:** Halalnode's deployments were manual — SSH into servers, pull code, restart services. No pipeline, no containerization, no repeatability.

**Solution:** Containerized all applications with Docker behind Nginx reverse proxies. Built GitLab CI/CD pipelines that run tests, build images, and deploy to staging/production. Automated server provisioning with Ansible, reducing setup time from hours to minutes.

**Stack:** Docker, Nginx, GitLab CI, Ansible, Prometheus, Grafana, PostgreSQL, MySQL, DigitalOcean Cloud

**Impact:**

- Deployment reliability: every release followed the same tested pipeline
- Reduced manual effort by 90% through Ansible automation
- Monitoring stack (Prometheus/Grafana)
