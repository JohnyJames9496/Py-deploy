# Py-deploy

A small Flask application deployed to AWS EC2 using Terraform (infrastructure), Ansible (configuration management), Docker (containerization), and GitHub Actions (CI/CD) — with Prometheus, Grafana, and Alertmanager for monitoring and alerting.

This repository is used as a hands-on DevOps learning reference: provisioning cloud infrastructure, automating deployment, and setting up observability end to end.

## Architecture
![Architecture diagram](assets/py_deploy_architecture.png)

The application itself talks to an external managed Postgres database (Supabase) rather than a local DB container. Alertmanager runs internally on the instance and is not exposed through the Security Group — it only talks to Slack outbound.

## Tech stack

| Layer | Technology | Purpose |
|---|---|---|
| Application | Python Flask | Web app exposing routes and a `/metrics` endpoint |
| Database | PostgreSQL (Supabase, external) | Persistent storage, accessed over the session pooler |
| Containerization | Docker | Packages the app for consistent deployment |
| Orchestration (local) | Docker Compose | Runs app, Prometheus, Grafana, Alertmanager together on the EC2 host |
| Infrastructure as Code | Terraform | Provisions the EC2 instance and Security Group on AWS |
| Configuration management | Ansible | Installs Docker, copies configs, starts containers on EC2 |
| CI/CD | GitHub Actions | Tests, builds/pushes the image, and triggers deployment |
| Monitoring | Prometheus | Scrapes metrics from the Flask app |
| Dashboards | Grafana | Visualizes metrics (provisioned via Ansible-copied JSON + datasource config) |
| Alerting | Alertmanager + Slack | Sends `AppDown` / `HighResponseTime` alerts to a Slack channel |

## Repository structure

```
Py-deploy-main/
├── .github/workflows/
│   ├── main.yml              # CI/CD: test, build, push image, deploy via Ansible
│   └── destroy.yml           # Manually triggered teardown workflow
├── ansible/
│   ├── inventory             # Target host(s) for the playbook
│   ├── playbook.yml          # Installs Docker, copies files, starts containers
│   ├── prometheus.yml        # Prometheus scrape config
│   ├── alert_rules.yml       # AppDown / HighResponseTime alert rules
│   ├── alertmanager.yml      # Routes alerts to the Slack webhook
│   └── files/provisioning/
│       └── dashboards/       # Grafana dashboard provider + dashboard JSON
├── src/
│   ├── app.py                # Flask application entrypoint
│   ├── __init__.py
│   └── templates/index.html
├── tests/
│   └── app_test.py           # Tests run against a SQLite test DB in CI
├── terraform/
│   └── main.tf                # EC2 instance + Security Group definition
├── Dockerfile
├── docker-compose.yml         # Runs app + Prometheus + Grafana + Alertmanager
└── requirements.txt
```

## Prerequisites

- AWS account with an IAM user/role that has EC2 and Security Group permissions
- Terraform installed locally
- An SSH key pair for EC2 access
- A Docker Hub account (for the image registry)
- A Supabase project (or other reachable Postgres instance)
- A Slack workspace with an incoming webhook, if you want alerting

## Setup

1. **Provision infrastructure**
   ```
   cd terraform
   terraform init
   terraform plan
   terraform apply
   ```
   This creates the EC2 instance and Security Group. Note the instance's public IP from the output.

2. **Configure Ansible inventory**
   Update `ansible/inventory` with the EC2 instance's IP and SSH key path.

3. **Set required GitHub Secrets** (for CI/CD), including:
   - Docker Hub credentials
   - `SLACK_WEBHOOK_URL`
   - The Supabase `DB_URL`
   - AWS OIDC role ARN (`role-to-assume`) — no static AWS access keys are stored

4. **Run the Ansible playbook** (done automatically by the deploy workflow, or manually):
   ```
   ansible-playbook -i ansible/inventory ansible/playbook.yml
   ```
   This installs Docker on the instance, copies over Prometheus/Alertmanager/Grafana configs, and brings up the stack with Docker Compose.

5. **Push to the deploy branch** to trigger the full CI/CD pipeline via GitHub Actions.

## Monitoring and alerting

- Prometheus scrapes the Flask app's `/metrics` endpoint.
- Grafana is provisioned with a datasource pointing at Prometheus and an "App Status" dashboard panel (`up{job="py-deploy-app"}`).
- Alertmanager evaluates `AppDown` and `HighResponseTime` rules and posts to the `#devops-alerts` Slack channel via `SLACK_WEBHOOK_URL`.
- Ports 9090 (Prometheus) and 3000 (Grafana) are restricted in the Security Group to a specific CIDR rather than open to the world. Alertmanager's port 9093 is not exposed externally at all.

## Teardown

`destroy.yml` is a manually triggered GitHub Actions workflow that runs `terraform destroy` to tear down the EC2 instance and associated resources. Run this when you're done to avoid ongoing AWS charges.

## Completed hardening

- Keyless AWS authentication via OIDC (no static AWS keys in CI/CD).
- Security Group restricts monitoring ports to a known CIDR rather than `0.0.0.0/0`.
- Alertmanager is not exposed externally.
- Prometheus alerting integrated with Slack.
- Real automated tests run against a SQLite test database in CI.
