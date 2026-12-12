# Case Study — Personal Production Platform on OCI (sanitized)

A single always-free-tier ARM64 cloud VM operated as a small production
platform for personal services and automation agents. All identifiers
(hostnames, IPs, accounts, secrets) are intentionally omitted; the public
counterparts of the patterns used here are
[cloud-infra-kit](https://github.com/helmipradita/cloud-infra-kit) and
[infra-lab](https://github.com/helmipradita/infra-lab).

## Architecture (logical)

```mermaid
flowchart TB
    Internet -->|HTTPS| Proxy["Reverse proxy (Traefik v3, TLS)"]
    Proxy --> Apps["Business apps (API + MySQL)"]
    Proxy --> Admin["Admin UIs (containers, portainer)"]
    subgraph Host["Single OCI ARM64 VM (Terraform-managed)"]
        Proxy
        Apps
        Obs["Observability: Prometheus, Loki, Alloy, Grafana, node/cAdvisor exporters"]
        Jobs["Scheduled jobs: backups, health checks, cost guards, notifiers"]
    end
    Jobs -->|Encrypted nightly backup| ObjStore["S3-compatible object storage (off-site, zero-egress tier)"]
    Obs --> Dash["Grafana dashboards + uptime monitoring"]
```

## How it is managed

- **Terraform**: VCN, public subnet, security list (SSH/HTTP(S) + admin ports),
  compute instance, reserved IP — declarative, reviewable `plan` before apply.
- **Ansible roles**: `system` (swap, base packages, unattended upgrades),
  `security` (SSH hardening, Fail2ban, firewall), `docker` (Docker CE + Compose v2),
  `services` (sync and launch Compose stacks), `backup`.
- **Containers**: ~19 services on one host — reverse proxy, app + database,
  Prometheus/Loki/Alloy/Grafana (6 dashboards), Uptime Kuma, admin UI,
  and several small notification/automation daemons. Databases bind only to
  the internal container network.
- **CI gates** (GitHub Actions): Terraform fmt/validate, Ansible
  syntax-check, TypeScript check, shell/markdown audits on every push.
- **Backups**: nightly cron produces an encrypted archive (GPG AES-256) copied
  to off-site S3-compatible object storage.
- **Runbooks**: numbered operational documents (provision → harden → deploy →
  backup/restore → incident checklist) instead of tribal knowledge.

## Decisions and trade-offs

| Decision | Why | Trade-off / next step |
|---|---|---|
| Single large ARM VM instead of Kubernetes | Always-free tier economics; one host is enough for the workload and simpler to operate | Single point of failure; migration path is the AWS/EKS roadmap |
| Traefik as edge proxy | Declarative routing, automatic TLS, fits container labels | Dashboard must stay off the public route or authenticated |
| Terraform + Ansible split | Terraform owns cloud resources; Ansible owns host configuration — clean ownership boundary | Two tools to learn; state/backend hygiene required |
| Loki + Prometheus + Alloy | Logs/metrics with low cost; Alloy as unified collector | No distributed tracing yet |
| Encrypted backups to object storage | Off-site copy survives host loss; encryption protects data at rest | Restore is a runbook procedure, rehearsed manually |

## Lessons learned

1. **Idempotence pays**: every host change is an Ansible task that can be
   re-run safely; swap persistence is a fstab line, not a one-off command.
2. **Observability before incidents**: dashboards and uptime checks caught
   disk/log growth and dead containers before users did.
3. **CI for infrastructure repos** catches syntax/config drift exactly like
   application code — including Ansible module deprecations.
4. **Free tier ≠ free design**: least-privilege security lists, fail2ban, and
   cost-guard alerts keep an always-on host safe and predictable.

## What I would do next

- Move stateless services to managed Kubernetes (EKS) with the VPC baseline in
  `cloud-infra-kit/aws/` as the network foundation.
- Add tracing (OpenTelemetry) and SLO/error-budget alerting on top of the
  existing metrics/logs.
- Automate restore drills into CI on an ephemeral sandbox host.
