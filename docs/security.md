# Security Architecture & Credential Management

## 1. CI/CD Authentication (Zero Static AWS Keys)
- GitHub Actions authenticates to AWS via **OpenID Connect (OIDC)** using short-lived STS tokens (`sts:AssumeRoleWithWebIdentity`).
- The IAM trust policy is scoped to the immutable GitHub owner and repository IDs (`repo:mizkevich@<owner-id>/Hybrid-Cloud-On-Premises-Observability-Platform@<repo-id>:*`).
- The CI role (`github-actions-terraform-plan`) follows **least privilege**: `ReadOnlyAccess` for infrastructure refresh plus scoped S3 permissions on the remote state bucket strictly for state reads and `.tflock` lockfiles. CI cannot create, modify, or destroy AWS compute/network resources.

## 2. Secrets & State Management
- **Terraform State:** Stored remotely in an encrypted AWS S3 bucket with native `use_lockfile` locking; local `.tfstate` and `.tfvars` files are excluded via `.gitignore`.
- **Ansible Secrets:** WireGuard private keys and sensitive variables are encrypted at rest using **Ansible Vault** and never committed in plaintext.
- **Automated Scanning:** Every push and pull request is scanned across full Git history by **Gitleaks** (`.github/workflows/secret-scan.yml`).

## 3. Network & Observability Boundaries
- **Private Telemetry:** `node_exporter` (TCP `9100`) on AWS EC2 is restricted by both AWS Security Groups and host UFW rules exclusively to the encrypted WireGuard overlay (`10.10.0.0/24`).
- **Admin Access:** SSH (TCP `22`) and test HTTP (TCP `8080`) are restricted to a single `/32` administrator IP (`admin_ip_cidr`), with SSH key-only authentication and `fail2ban` enforced via Ansible.
- **Hidden Monitoring Core:** Prometheus (`9090`) and Alertmanager (`9093`) are not exposed publicly behind Caddy. Public visibility uses Grafana **externally shared dashboards** with anonymous organization access disabled, preventing unauthenticated PromQL exploration.
