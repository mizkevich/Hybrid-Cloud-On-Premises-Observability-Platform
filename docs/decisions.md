# Design Decisions & Limitations

## Key Decisions
* **AWS OIDC over Static Access Keys:** GitHub Actions assumes `github-actions-terraform-plan` via short-lived OIDC tokens scoped to the immutable repo ID—eliminating long-lived AWS credentials in GitHub Secrets.
* **Private Monitoring Core:** Prometheus runs inside an isolated Docker network with no host port exposed. Only explicitly shared Grafana dashboards are reachable externally (anonymous org access disabled).
* **WireGuard Overlay for Telemetry:** `node_exporter` (port `9100`) is restricted via AWS Security Group strictly to `10.10.0.0/24`, so metrics never travel unencrypted over the public internet.
* **Remote S3 State with `use_lockfile`:** Prevents concurrent state corruption without needing a separate DynamoDB lock table.
* **AMI Drift Prevention (`ignore_changes = [ami]`):** Prevents unintended EC2 instance replacement when Canonical publishes newer Ubuntu AMIs.

## Known Limitations
* Single-AZ `dev` environment (`t3.micro`) without auto-scaling or load balancing.
* Grafana shared dashboards are read-only snapshots/views; alerting notifications rely on Alertmanager configuration on the VPS.
* `kuber-lab` runs Ansible/Terraform locally rather than from an automated CD apply pipeline (by design, to keep PR CI strictly read-only).
