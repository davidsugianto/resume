# David Sugianto

Jakarta, ID | davidsugianto23@gmail.com | [GitHub](https://github.com/davidsugianto) | [Linkedin](https://www.linkedin.com/in/davidsugianto8) | [Download PDF](David_Sugianto_Resume.pdf)

> Site reliability and platform engineer with 5+ years of experience in cloud infrastructure, observability and FinOps automation for high-traffic e-commerce platforms. Now building Cekat's GCP/GKE developer platform: service scaffolding, GitOps delivery with Argo CD, and infrastructure as code.

## Experience

**Platform Engineer** | Cekat.AI | _Sep 2026 – Present_

> Work on Cekat's internal developer platform on GCP/GKE as a Platform Engineer, covering service scaffolding, GitOps delivery, infrastructure as code, stateful services and observability. 31 Systems run in production.

- Built the scaffold automation that turns a service request into reviewed PRs for the repo, cloud manifests, deployment values and namespace. Onboarded 16+ services, including ai-data, backoffice, crm-core, cdp, bizops and Activepieces.
- Shipped the SDLC release pipeline on GitHub Actions and Argo CD. It builds an image once and promotes that same image to production. Production needs approval, and the pipeline has one-step rollback, an emergency bypass and a QA window after deploy. A release finishes only when Argo CD reports Synced and Healthy. Targets are chosen by System and GKE cluster, which enabled dedicated clusters.
- Put six GKE clusters (dev, staging, production and the Activepieces clusters) under one Argo CD hub. Set up Argo CD Google SSO through Dex with Workload Identity, and an RBAC generator that opens PRs from team-ownership data and blocks delete grants. Added Google SSO with per-team access to RedisInsight, the Temporal UI and the RabbitMQ UI.
- Wrote Terragrunt/OpenTofu changes applied through Atlantis. Added Terraform modules for Memorystore Valkey and for Datadog monitors, dashboards and metric tags. Added KEDA autoscaling with a scaffolder.
- Set up self-hosted Temporal for four Systems (cdp, chat, bizops, social-monitor-temporal), a platform RabbitMQ cluster and Redis/Valkey, with per-team access and SSO.
- Added Datadog and OpenTelemetry metrics for GCP, Managed Kafka, Cloudflare, Argo CD, MongoDB Atlas, RabbitMQ, Redis and Supabase, with allowlists to cut metric volume. Built an in-cluster HTTP/gRPC synthetic runner with Datadog monitors and a dashboard.
- Wrote platform handbooks for the SDLC, Temporal, External Secrets Operator, Redis and RabbitMQ operators, and migration tracking.

**Site Reliability Engineer** | ByteDance | _Mar 2025 – Aug 2026_

> Develop tools for predictive capacity planning, SDLC analytics and service metadata. Reached 100% L0/L1 service monitoring coverage. Wrote cloud migration automation for critical services with multi-VDC resilience.

- Created a predictive capacity planning system using the Facebook Prophet framework to convert GMV/QPS forecasts into TCE infrastructure machine specs for Tokopedia peak campaigns, adopted by SRE teams since March 2026 across 8+ major promotional events (PayDay, Double Date, Ramadan), supporting up to $25.9M GMV per peak day and 58,000 cores while holding peak utilization to 20–45% and eliminating assumption-based provisioning.
- Developed an SDLC analytics platform tracking 27 quality metrics across 36 engineering teams (segmented by Overall Tokopedia, C-End, and Developer Platform). It removed manual reporting (5 engineers → 0) and gives leadership real-time bug resolved rates of 94.44% (online) and 100% (P0).
- Consolidated 10+ systems into a single source of truth for service metadata, covering 1,502 resources (761 TCE + 741 Non-TCE PSMs) and 22 teams. It ingests TCE/Redis/RDS resource data in real time, reaches 96.6% HA coverage and 100% multi-VDC resilience for P0/P1 services, and surfaced 50 HA and 20 cost-optimization recommendations for Tokopedia RD teams.
- Automated large-scale cloud migrations and added observability tooling for them. Cut manual effort by 90% and migration planning from 15 days to 1 hour for 200+ services. Showed SRE teams infrastructure health, migration progress and cutover readiness in real time.
- Onboarded 38 critical services to GEC observability standards (Success Rate, QPS, Latency) with 99.9% uptime monitoring, and built a GMV/P0 business-scenario monitoring dashboard for 6 P0 scenarios, used by 50 monthly active users across SRE and engineering teams.
- Supported cross-functional migration of 50+ online applications to ByteCloud with zero critical incidents and <15 minutes downtime per service, validating readiness and monitoring post-migration health.
- Authored the SRE Observability Operation Handbook, cutting new SRE onboarding time by 40% and reducing incident escalations by 25%.

**System Engineer** | Tokopedia | _Mar 2021 – Mar 2025_

> Worked on FinOps and infrastructure automation for a high-traffic e-commerce platform. Managed Infrastructure as Code (IaC), built distributed event systems and handled incident response.

- Built a cloud cost platform on Looker Studio and BigQuery for cost reporting, budgeting, and resource planning.
- Developed a service inventory platform showing service configurations, dependencies, and infrastructure details.
- Implemented a distributed event platform using Pub/Sub and Go to track cloud infrastructure lifecycle changes and drive automation workflows.
- Managed infrastructure as code with Terraform and Ansible to remove manual configuration drift.
- Independently handled on-call support and incident response, keeping 99.9%+ system uptime across production infrastructure and platform services.
- Took part in post-mortems and RCAs.

**DevOps Engineer** | Halalnode | _Jul 2019 – Feb 2021_

> Set up cloud operations with containerization, CI/CD pipeline standards and infrastructure automation. Deployed monitoring stacks.

- Containerized infrastructure with Docker/Nginx and wrote GitLab CI/CD pipelines to standardize delivery.
- Automated infrastructure provisioning with Ansible, cutting manual effort by 90%.
- Deployed Prometheus/Grafana monitoring stacks for system and application observability.
- Provisioned and maintained self-hosted PostgreSQL/MySQL databases via Docker for internal applications.

## Skills

**Cloud**: AWS, GCP, Alibaba Cloud, ByteCloud, DigitalOcean, Cloudflare <br>
**IaC**: Terraform, OpenTofu, Terragrunt, Atlantis, Conftest/Rego, Ansible, Packer, Helm <br>
**Containers**: Kubernetes, GKE, Docker, KEDA, Traefik, Envoy, External Secrets Operator <br>
**Observability**: OpenTelemetry, Datadog, Prometheus, Grafana, ELK, NewRelic <br>
**CI/CD**: Jenkins, GitLab, GitHub Actions, GitOps, ArgoCD, Argo Rollouts <br>
**Access**: Dex SSO, Kubernetes RBAC, Google Workspace <br>
**Languages**: Go, Python, Bash <br>
**Data**: BigQuery, ClickHouse, PostgreSQL, MySQL, Redis/Valkey, RabbitMQ, Temporal, Kafka, Supabase, MongoDB Atlas <br>

## Education

**B.A.S. in Information Technology** | State Polytechnic of Jember | _2015 – 2019_
