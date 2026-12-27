# Hi, I'm Vivek

I'm a DevSecOps engineer at [Aspora](https://www.aspora.com), a cross-border fintech. I work across the platform: Kubernetes, cloud networking, disaster recovery, scaling, CI/CD, observability, and AI agents that help with on-call.

My biggest project so far has been moving us off Datadog and CloudWatch to a stack we run ourselves. It took the bill from around $35K a month to around $13K, which saves over $250K a year.

## Experience

**DevSecOps Engineer, [Aspora](https://www.aspora.com)** · Apr 2026 to now
- **Kubernetes:** run the production EKS clusters, and helped move around 60 services from ECS to EKS
- **Networking:** standardised central networking on AWS Transit Gateway and Network Firewall
- **Reliability:** set up pilot-light disaster recovery for the banking arm, and scaling that gets ahead of traffic spikes of up to 10×
- **AI agents:** built an SRE agent system that investigates on-call alerts and finds the root cause
- **Observability:** built the self-hosted stack for metrics, logs, traces and alerting, with more than 20 TB of production logs a month and around 70 services traced

**Infrastructure & AI Engineer, [FinalRound AI](https://finalroundai.com) / [Hellyeah AI](https://www.hellyeahai.com)** · Sept 2025 to Apr 2026
- Built a multi-agent system that runs Google and Meta ad campaigns from WhatsApp
- Moved deployments to GitOps with Argo CD

**DevOps Engineer, Aspora (then Vance)** · Apr to Sept 2025
- Built Airflow pipelines into Redshift, and change data capture with Debezium for real-time order processing
- Worked on zero-downtime service migrations with Terraform and Terragrunt

**Full Stack, then Backend & DevOps Engineer, [Soundverse AI](https://soundverse.ai)** · Mar 2024 to Mar 2025
- Rewrote the backend from Next.js and MongoDB to FastAPI and PostgreSQL, for a platform with 500,000+ users
- Built the queue for long-running AI audio jobs, so a dropped connection no longer lost the result

**Consulting**
- **[Twintro](https://twintro.com)** (2026): lead engineer on an AI profile and matching platform, built with one other engineer and run on self-hosted Kubernetes
- **[Sigma Cranes](https://sigmacranes.com/)** (2024): a 3D spare-parts catalogue and an internal ERP

## Things I've built

- **[Lookout](https://github.com/agarwalvivek29/grafana-lookout)**: an AI assistant for self-hosted Grafana. Ask about your metrics, logs, traces and dashboards, and get answers with links you can check.
- **[quickwit-cli](https://github.com/agarwalvivek29/quickwit-cli)**: search Quickwit logs from the terminal, with a proxy that adds the login and audit trail Quickwit doesn't have.
- **[Baton](https://github.com/agarwalvivek29/baton)**: a small Go library that passes the request ID to every hop, so your logs can find your eBPF traces.
- **[ArtifactA](https://github.com/agarwalvivek29/artifacta)**: a self-hosted home for AI-generated pages and reports, with access control and an audit trail.
- **[Afterbeep](https://github.com/agarwalvivek29/afterbeep)**: on-device voicemail for Android. No carrier, no cloud, no root.

## Writing and talks

- **Series:** [The Aspora Observability Stack](https://www.agarwalvivek.com/blog/series/aspora-observability-stack/). Nine parts on how we chose, tested and run it, and what we got wrong.
- **Post:** [Your Prod Has DR. Your Pipeline Doesn't.](https://www.agarwalvivek.com/blog/your-prod-has-dr-your-pipeline-doesnt/) Shipping a hotfix when GitHub Actions is down.
- **Talk:** [The dormant connector that took down our database](https://www.youtube.com/watch?v=Ze7PquO4-xA), at the Debezium Community Showcase.

## What I work with

| | |
|---|---|
| **Infrastructure** | Kubernetes, AWS, Terraform, Terragrunt, Argo CD, Helm |
| **Observability** | OpenTelemetry, eBPF, VictoriaMetrics, Quickwit, Tempo, Grafana, Vector |
| **Data** | PostgreSQL, Kafka, Redis, RabbitMQ, Debezium, Airflow |
| **Languages** | Go, Python, TypeScript, Bash, and learning more Rust |

## Certifications and wins

- **Kubernetes:** CKA, CKAD, KCSA and KCNA ([verify on Credly](https://www.credly.com/users/agarwalvivek29)). CKS is next, and the last one for Kubestronaut.
- **Hackathons:** won Smart India Hackathon 2024, Innerve 9.0, Hack Karnataka, and the SheCodes 2024 blockchain track
- **Rashtrapati Bhavan:** invited by the President of India to the Independence Day reception

[Website](https://www.agarwalvivek.com) · [LinkedIn](https://linkedin.com/in/agarwalvivek29) · [X](https://x.com/agarwalvivek29) · [Email](mailto:agarwalvivek2902@gmail.com)
