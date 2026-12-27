# Architecture Overview

This platform connects an AWS `eu-central-1` compute node, a central Contabo VPS observability stack, and a local homelab control workstation (`kuber-lab`) over a private WireGuard mesh.

## Hybrid Topology Diagram

```mermaid
flowchart LR
    subgraph Homelab["On-Premises Homelab (VLAN 50)"]
        KL["kuber-lab\n192.168.50.121\n(Terraform, Ansible, Git)"]
    end

    subgraph GitHub["GitHub & CI/CD"]
        GH["Repository\nmain & Feature PRs"]
        GHA["GitHub Actions\n• terraform fmt/validate\n• Gitleaks secret scan\n• OIDC terraform plan"]
    end

    subgraph AWS["AWS Cloud (eu-central-1)"]
        VPC["VPC\n10.20.0.0/16"]
        SG["Security Group (host_sg)\n• SSH (22) & ICMP: Admin IP only\n• 9100: WireGuard (10.10.0.0/24) only"]
        EC2["EC2: hybrid-infra-dev-ec2\nWireGuard: 10.10.0.50\nDocker: node_exporter :9100"]
        S3["S3 Remote State\nuse_lockfile locking"]
        IAM["IAM OIDC Role\ngithub-actions-terraform-plan\n(ReadOnly + State Lock)"]
    end

    subgraph VPS["Contabo VPS (vmi3522540)"]
        WG["WireGuard Server\n10.10.0.1"]
        PROM["Prometheus\nobservability-prometheus-1\n(Private Docker Network)"]
        AM["Alertmanager\nHybridHostDown / HighCPU"]
        GRAF["Grafana\nShared Read-Only Dashboards"]
    end

    KL -->|"git push / PR"| GH
    GH --> GHA
    GHA -->|"STS AssumeRoleWithWebIdentity\n(No static keys)"| IAM
    IAM -->|"Read / Lock"| S3
    KL -->|"Terraform apply / state"| S3
    KL -->|"SSH / Ansible / ICMP"| SG
    SG --> EC2
    EC2 <-->|"Encrypted WireGuard Tunnel\n10.10.0.0/24"| WG
    PROM -->|"Scrape :9100 over WG"| EC2
    PROM --> AM
    GRAF --> PROM

    Key Design Boundaries
Control Plane (kuber-lab): Runs Terraform and Ansible locally. Generates ansible/inventory/hosts.yml dynamically from Terraform outputs (ignored by Git).

Monitoring Isolation: Prometheus runs strictly inside the private Docker observability network with no host port published to the internet. Only explicitly shared Grafana dashboards are reachable externally (anonymous org access disabled).

CI/CD Least Privilege: GitHub Actions uses AWS OIDC federation to run terraform plan on Pull Requests—no long-lived AWS access keys are stored in GitHub.

Encryption in Transit: Telemetry (node_exporter on port 9100) never traverses the public internet unencrypted; it is scraped exclusively over the 10.10.0.0/24 WireGuard tunnel.
