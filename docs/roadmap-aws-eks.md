# Roadmap — AWS & Kubernetes (next steps)

Stated openly so reviewers can see the learning trajectory, not just results.

## Already validate-tested (not applied)

- AWS VPC baseline in [cloud-infra-kit/aws](https://github.com/helmipradita/cloud-infra-kit/tree/main/aws) — VPC, IGW, public subnet,
  route table, SSH-restricted security group. CI runs `terraform validate`.
- AWS EC2 workspaces (dev/qa/prod) with Ansible bootstrap and monitoring stack
  in [`infra-lab`](https://github.com/helmipradita/infra-lab).

## Next milestones

1. **EKS cluster lab**: Terraform-managed EKS (or kind/k3d locally first),
   deploy the modular Docker stack's stateless services, compare operational
   effort vs. Compose.
2. **GitOps-style delivery**: GitHub Actions OIDC to AWS (no long-lived keys),
   image build → scan → deploy pipeline with rollback.
3. **Kubernetes operations basics**: probes, resource requests/limits,
   HorizontalPodAutoscaler, ingress, secrets handling, `kubectl` debugging.
4. **SRE additions**: OpenTelemetry tracing, SLOs and error budgets, alert
   routing rehearsal (game-day style).

Each milestone will be added as a public repository with CI validation before
being claimed in this portfolio.
