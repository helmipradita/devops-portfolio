# Helmi Pradita — DevOps Engineering Portfolio

Curated, public entry point to my DevOps / platform engineering work:
Infrastructure as Code (Terraform, Ansible), containers (Docker Compose,
Kubernetes labs), CI/CD quality gates, observability (Prometheus, Loki,
Grafana, Alloy), and production operations runbooks.

Selection for the **Apple Developer Institute for DevOps (Cohort 2027)** —
program: https://developerinstitute.io/id/devops/

> Honesty note: projects below link to public repositories that anyone can
> clone and validate. The production case study is sanitized (no hostnames,
> IPs, accounts, or secrets). Items labelled "lab" were validate-tested in CI
> but not applied to a paid cloud account.

## Portfolio map (5 projects)

| # | Project | What it proves | Link |
|---|---|---|---|
| 1 | **Multi-cloud IaC starter kit** | Terraform + Ansible: OCI always-free VM provisioning, Linux hardening (SSH, Fail2ban, swap, Docker), AWS VPC baseline lab | [cloud-infra-kit](https://github.com/helmipradita/cloud-infra-kit) |
| 2 | **AWS provisioning & automation lab** | Terraform workspaces (dev/qa/prod EC2), Ansible baseline + monitoring stack deployment (Grafana, Prometheus, Loki, Alloy) | [infra-lab](https://github.com/helmipradita/infra-lab) |
| 3 | **Modular Docker observability stack** | Docker Compose v2 modular services: PostgreSQL, MySQL, Redis, Kafka, MinIO, Traefik, Prometheus, Grafana, exporters | [docker](https://github.com/helmipradita/docker) |
| 4 | **Production operations case study** | Running a real single-host production platform: reverse proxy, observability, encrypted off-site backups, operational runbooks, CI gates | [oci-production.md](case-studies/oci-production.md) |
| 5 | **Open-source observability contributions** | Merged upstream fixes in Grafana, Prometheus, and OpenTelemetry ecosystems | [oss-contributions.md](oss-contributions.md) |

## Skill matrix vs. DevOps curriculum

| Area | Evidence in this portfolio | Status |
|---|---|---|
| Linux & networking fundamentals | Ansible system/security roles, VPC/subnet/security-group design, reverse-proxy routing | Strong |
| CI/CD & Git workflows | GitHub Actions: `terraform fmt/validate`, Ansible syntax-check, TypeScript checks, shell audits | Strong |
| Infrastructure as Code | Terraform (OCI, AWS VPC baseline, AWS EC2 workspaces) + Ansible roles (system, security, docker, services, backup) | Strong |
| Containers & orchestration | Modular Docker Compose stacks; Kubernetes used in a local sandbox lab | Compose strong; production Kubernetes is next |
| Cloud architecture (AWS) | EC2 workspaces lab + VPC baseline (validate-tested, not applied); EKS not yet deployed | Intermediate — main growth area |
| Observability & SRE | Prometheus, Loki, Alloy, Grafana dashboards, node/cAdvisor/postgres exporters, Uptime Kuma, alert rules | Strong |
| DevSecOps basics | SSH hardening, Fail2ban, least-privilege security groups, encrypted backups (GPG/AES), parameterized secrets via `.env`, CI checks | Strong basics |
| Programming | Go (upstream OSS), TypeScript/Node.js (services & tooling), Python (tooling), Bash | Strong |

## Current gaps (stated openly)

- **AWS EKS / managed Kubernetes in production** — planned next; current
  Kubernetes experience is a local sandbox. See
  [roadmap-aws-eks.md](docs/roadmap-aws-eks.md).
- **Multi-host / multi-AZ architecture** — current production is a
  well-run single host; the case study discusses the trade-off and next steps.

## Quick validation

Each linked repository is self-contained. Typical checks:

```bash
# cloud-infra-kit
terraform fmt -check -recursive && terraform validate   # per-module, after init -backend=false

# docker
make help   # modular Compose stacks; see its README service catalog

# infra-lab
make help   # Terraform workspaces + Ansible workflows; see its README
```

## Contact

- GitHub: https://github.com/helmipradita
- Email: contact@developerinstitute.io is the Institute's address;
  reach me via GitHub for collaboration.
