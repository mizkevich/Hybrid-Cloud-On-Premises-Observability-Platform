# Troubleshooting Notes

## 1. `curl http://localhost:9090` Failed on Both Hosts
* **Cause:** Prometheus is intentionally not bound to host port `9090` on either the AWS EC2 instance or the Contabo VPS.
* **Fix:** Query Prometheus inside its isolated Docker network on the Contabo VPS:
  ```bash
  docker exec observability-prometheus-1 wget -qO- 'http://localhost:9090/api/v1/alerts'
2. terraform destroy → apply Changed the EC2 Public IP
Cause: Ephemeral public IP on the default EC2 deployment.

Fix: Terraform's local_file.ansible_inventory automatically regenerates ansible/inventory/hosts.yml with the new IP, allowing the three Ansible playbooks (configure-host.yml, setup-wireguard.yml, deploy-workload.yml) to rebuild the node cleanly with zero manual edits.
