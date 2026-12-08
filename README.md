# David Sugianto

Jakarta, Indonesia | davidsugianto23@gmail.com | [github.com/davidsugianto](https://github.com/davidsugianto) | [linkedin.com/in/davidsugianto8](https://www.linkedin.com/in/davidsugianto8) | [Download PDF](David_Sugianto_Resume.pdf)

## Summary

> Site reliability and platform engineer with 5+ years in cloud infrastructure, observability and FinOps automation for high-traffic e-commerce platforms. Now building Cekat's GCP/GKE developer platform: service scaffolding, GitOps delivery with Argo CD, and infrastructure as code.

## Experience

**Senior Platform Engineer** | Cekat.AI | _Sep 2026 - Present_

> Senior Platform Engineer on Cekat's GCP/GKE developer platform, which runs 31 Systems in production.

- Onboarded 16+ services through self-service scaffolding that turns a service request into reviewed PRs for the repo, cloud resources, deployment values and namespace.
- Shipped a GitHub Actions/Argo CD release pipeline that builds each image once and promotes it to production after approval; rollback is one step and waits for Synced/Healthy.
- Brought six GKE clusters under one Argo CD hub with Google SSO (Dex, Workload Identity). Per-team RBAC is generated as PRs from team-ownership data and never grants delete.
- Set up four isolated self-hosted Temporal services, a platform RabbitMQ cluster and Redis/Valkey; their Temporal, RabbitMQ and RedisInsight UIs use Google SSO and per-team access.
- Wrote Terraform modules for Memorystore Valkey and for Datadog monitors, dashboards and metric tags, applied via Atlantis (Terragrunt/OpenTofu). Added KEDA autoscaling and its scaffolder.
- Expanded Datadog/OpenTelemetry metrics to GCP, Cloudflare, Kafka and MongoDB Atlas, cut metric volume with allowlists, and built an in-cluster HTTP/gRPC synthetic runner with monitors.

**Site Reliability Engineer** | ByteDance | _Mar 2025 - Aug 2026_

> Took L0/L1 service monitoring coverage to 100% while building SRE tools for Tokopedia teams.

- Created a capacity planning system on Facebook Prophet that turns GMV/QPS forecasts into TCE machine specs for Tokopedia peak campaigns, replacing assumption-based provisioning. SRE teams have used it since March 2026 for 8+ major promotional events (PayDay, Double Date, Ramadan): peak days of up to $25.9M GMV and 58,000 cores, with peak utilization held to 20-45%.
- Developed an SDLC analytics platform that tracks 27 quality metrics for 36 engineering teams (Overall Tokopedia, C-End, Developer Platform). Manual reporting went from 5 engineers to 0, and leadership sees live bug resolved rates of 94.44% (online) and 100% (P0).
- Consolidated 10+ systems into one service metadata store for 1,502 resources (761 TCE + 741 Non-TCE PSMs) and 22 teams, fed live from TCE/Redis/RDS. P0/P1 services reached 96.6% HA coverage and 100% multi-VDC resilience, and Tokopedia RD teams got 50 HA and 20 cost-optimization recommendations.
- Automated cloud migrations for 200+ services, cutting manual effort by 90% and planning from 15 days to 1 hour, and gave SRE teams a live view of infrastructure health, migration progress and cutover readiness.
- Onboarded 38 critical services to GEC observability standards (Success Rate, QPS, Latency) with 99.9% uptime monitoring. Built a GMV/P0 business-scenario dashboard for 6 P0 scenarios; 50 monthly active users across SRE and engineering teams use it.
- Validated readiness and watched post-migration health as 50+ online applications moved to ByteCloud, with zero critical incidents and <15 minutes downtime per service.
- Authored the SRE Observability Operation Handbook, which cut new SRE onboarding time by 40% and incident escalations by 25%.

**System Engineer** | Tokopedia | _Mar 2021 - Mar 2025_

> Four years on infrastructure automation and cloud cost (FinOps) for Tokopedia's e-commerce platform.

- Built a cloud cost platform on Looker Studio and BigQuery for cost reporting, budgeting and resource planning.
- Developed a service inventory that lists each service's configuration, dependencies and infrastructure.
- Implemented a Pub/Sub and Go event system that tracks cloud infrastructure lifecycle changes and triggers automation workflows.
- Managed infrastructure with Terraform and Ansible to stop drift from manual configuration.
- Ran on-call and incidents solo, keeping production infrastructure and platform services at 99.9%+ uptime, and joined post-mortems and RCAs.

**DevOps Engineer** | Halalnode | _Jul 2019 - Feb 2021_

> Set up Halalnode's cloud operations.

- Containerized infrastructure with Docker/Nginx and wrote GitLab CI/CD pipelines to standardize delivery.
- Automated infrastructure provisioning with Ansible, cutting manual effort by 90%.
- Deployed Prometheus/Grafana stacks to monitor systems and applications.
- Provisioned and maintained self-hosted PostgreSQL/MySQL databases via Docker for internal applications.

## Skills

**Cloud**: AWS, GCP, Alibaba Cloud, ByteCloud, DigitalOcean, Cloudflare <br>
**IaC**: Terraform, OpenTofu, Terragrunt, Atlantis, Conftest/Rego, Ansible, Packer, Helm <br>
**Containers**: Kubernetes, GKE, Docker, KEDA, Traefik, Envoy, External Secrets Operator <br>
**Observability**: OpenTelemetry, Datadog, Prometheus, Grafana, ELK, New Relic <br>
**CI/CD**: Jenkins, GitLab, GitHub Actions, GitOps, Argo CD, Argo Rollouts <br>
**Access**: Dex SSO, Kubernetes RBAC, Google Workspace <br>
**Languages**: Go, Python, Bash <br>
**Data**: BigQuery, ClickHouse, PostgreSQL, MySQL, Redis/Valkey, RabbitMQ, Temporal, Kafka, Supabase, MongoDB Atlas

## Education

**Bachelor of Applied Science (B.A.S.) in Information Technology** | State Polytechnic of Jember | _2015 - 2019_
