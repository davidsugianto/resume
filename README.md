# David Sugianto

Jakarta, ID | davidsugianto23@gmail.com | [GitHub](https://github.com/davidsugianto) | [Linkedin](https://www.linkedin.com/in/davidsugianto8) | [Download PDF](David_Sugianto_Resume.pdf)

> Engineer with 5+ years of experience building scalable cloud infrastructure, internal developer platforms, observability systems, and FinOps automation for high-traffic e-commerce platforms. Currently building Cekat's GCP/GKE platform: self-service scaffolding, GitOps delivery with Argo CD, and infrastructure as code.

## Experience

**Platform Engineer** | Cekat.AI | _Aug 2026 – Present_

> Build Cekat's internal developer platform on GCP/GKE across dev, staging and production; the platform now serves 31 Systems in production. Own self-service scaffolding, GitOps delivery, infrastructure as code, stateful platform services and observability.

- Built bootstrap and scaffold automation that turns a service request into reviewed PRs (service repo, cloud manifests, deployment values, namespaces), and onboarded 16+ services including ai-data, backoffice, crm-core, cdp, bizops and Activepieces to the platform.
- Shipped an SDLC release pipeline on GitHub Actions and Argo CD that builds one image and promotes the same immutable image to production, with protected approval, one-step rollback, emergency bypass, a QA post-deploy window and an Argo CD health wait. Extended it to target destinations by System and physical GKE identity, which enabled dedicated clusters.
- Brought six GKE workload clusters (dev, staging and production, plus dedicated Activepieces clusters) under an Argo CD hub. Implemented Google SSO (Dex, Workload Identity, no static keys) and a generated per-team RBAC reconcile workflow that never grants delete, covering Argo CD, RedisInsight, the Temporal UI and the RabbitMQ management UI.
- Delivered infrastructure as code with Terragrunt/OpenTofu and Atlantis, including new Terraform modules for Memorystore Valkey and Datadog monitors, dashboards and metric tags, plus IAM, GCS and team-ownership changes. Added platform-owned KEDA autoscaling with a scaffolder.
- Provisioned and scaffolded stateful services: self-hosted Temporal for four Systems (cdp, chat, bizops, social-monitor-temporal), a platform RabbitMQ cluster, and Redis/Valkey, each with per-team access and SSO.
- Expanded Datadog and OpenTelemetry observability (GCP, Managed Kafka, Cloudflare, Argo CD/Rollouts, MongoDB Atlas, RabbitMQ, Redis, Supabase) with metric allowlists to cut volume. Built an in-cluster HTTP/gRPC synthetic runner with Datadog monitors and a dashboard.
- Wrote the platform handbooks for the SDLC, Temporal, External Secrets Operator, Redis/RabbitMQ operators and migration tracking.

**Site Reliability Engineer** | ByteDance | _Mar 2025 – Jul 2026_

> Engineer site reliability solutions focusing on platform engineering to deliver predictive capacity planning, SDLC analytics, and unified service metadata. Achieve 100% L0/L1 service monitoring coverage and enable cost-optimized, outage-free scaling during peak campaigns through predictive capacity planning and data-driven automation. Implement large-scale cloud migration automation, ensuring high availability and multi-VDC resilience for critical services.

- Designed and built a predictive capacity planning system using the Facebook Prophet framework to convert GMV/QPS forecasts into TCE infrastructure machine specs for Tokopedia peak campaigns, adopted by SRE teams since March 2026 across 8+ major promotional events (PayDay, Double Date, Ramadan), supporting up to $25.9M GMV per peak day and 58,000 cores while holding peak utilization to 20–45% and eliminating assumption-based provisioning.
- Built an SDLC analytics platform tracking 27 quality metrics across 36 engineering teams (segmented by Overall Tokopedia, C-End, and Developer Platform), eliminating manual reporting (5 engineers → 0) and enabling real-time quality insights for bug resolved rates of 94.44% (online) and 100% (P0) for leadership decision-making.
- Architected a unified service metadata platform consolidating 10+ systems into a single source of truth across 1,502 resources (761 TCE + 741 Non-TCE PSMs) and 22 teams, with real-time resource data ingestion (TCE/Redis/RDS) achieving 96.6% HA coverage and 100% multi-VDC resilience for P0/P1 services surfacing 50 HA and 20 cost-optimization recommendations for Tokopedia RD teams.
- Engineered automation and observability platforms for large-scale cloud migrations—reducing manual effort by 90%, cutting migration planning from 15 days to 1 hour for 200+ services, and providing real-time visibility into infrastructure health, migration progress, and cutover readiness for SRE teams.
- Onboarded 38 critical services to GEC observability standards (Success Rate, QPS, Latency) with 99.9% uptime monitoring, and delivered a GMV/P0 business-scenario monitoring dashboard covering 6 P0 scenarios with 50 monthly active users across SRE and engineering teams.
- Supported cross-functional migration of 50+ online applications to ByteCloud with zero critical incidents and <15 minutes downtime per service, validating readiness and monitoring post-migration health.
- Authored the SRE Observability Operation Handbook, cutting new SRE onboarding time by 40% and reducing incident escalations by 25%.

**System Engineer** | Tokopedia | _Mar 2021 – Mar 2025_

> Engineered FinOps and infrastructure automation initiatives for a high-traffic e-commerce platform. Managed Infrastructure as Code (IaC), built distributed event systems, and maintained system reliability through rigorous incident response and continuous improvement processes.

- Engineered a cloud cost platform integrated with Looker Studio and BigQuery for unified cost reporting, budgeting, and resource planning.
- Developed a centralized service inventory platform through providing full visibility into service configurations, dependencies, and infrastructure details information.
- Built a distributed event platform using Pub/Sub and Go to track cloud infrastructure lifecycle changes and drive automation workflows.
- Managed infrastructure as code with Terraform and Ansible, improving reproducibility, reducing provisioning time, and eliminating manual configuration drift.
- Independently handled on-call support and incident response, maintaining 99.9%+ system uptime across production infrastructure and platform services.
- Collaborated on post-mortems and RCA processes, driving continuous improvement in system reliability and MTTR.

**DevOps Engineer** | Halalnode | _Jul 2019 – Feb 2021_

> Architected and maintained foundational cloud operations, focusing on containerization, CI/CD pipeline standardization, and infrastructure automation. Deployed comprehensive monitoring stacks to ensure real-time observability and system health.

- Architected containerized infrastructure (Docker/Nginx) and engineered GitLab CI/CD pipelines, standardizing delivery and boosting deployment reliability.
- Automated infrastructure provisioning with Ansible, eliminating repetitive tasks and reducing manual effort by 90%.
- Deployed Prometheus/Grafana monitoring stacks for real-time system and application observability, accelerating incident response and improving uptime.
- Provisioned and maintained self-hosted PostgreSQL/MySQL databases via Docker, delivering secure, scalable data services for internal applications.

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
