# Secure AWS Infrastructure & Enterprise Data Protection

**DEPI Graduation Project — Team 4 (`depi-team-4`)**  
**Supervisor:** Eng. Ahmed Samy  
**Region:** `us-east-1` (N. Virginia) | **IaC:** Terraform (`>= 1.10`, `hashicorp/aws ~> 6.0`)

---

## 1. Project Overview & GitOps Governance

This repository contains the complete, modular **Infrastructure as Code (IaC)** implementation for a defense-in-depth AWS cloud environment built over a 4-week capstone roadmap. Every resource is version-controlled through a protected **GitOps Pull Request workflow** backed by an encrypted **Amazon S3 Remote State (`depi-team-4-tfstate-0481`)** with native state locking.

- **Zero-SSH Compute Access:** Private EC2 instances have no public IPs and no open port `22`; administration runs exclusively over **AWS Systems Manager (SSM) Session Manager**.
- **Strict Least Privilege & IAM Separation:** The AWS Root account is locked with MFA and zero access keys. Engineers operate with Read-Only IAM permissions (`terraform plan` only), while the Team Leader reviews PRs and executes `terraform apply` / `terraform destroy`.
- **Cost & State Guardrails:** AWS Budgets (Zero-Spend + Monthly alerts) and S3 remote state locking (`AES256` + Versioning) protect the environment.

![Architecture Diagram](docs/diagrams/01-project-overview-gitops.png)



---

## 2. Week-by-Week Architecture & Implementation

### Week 1 — Network Foundation, Private Compute & Isolated RDS
- **2-AZ VPC (`10.0.0.0/16`):** Public and Private Subnets across `us-east-1a` & `us-east-1b`, Internet Gateway, Single NAT Gateway, Route Tables, and custom Private NACL (`network.tf`).
- **Hardened Compute:** Private EC2 (`t3.micro`, Amazon Linux 2023 + Nginx) with IMDSv2 enforced and SSM Instance Profile (`compute.tf`).
- **Isolated Database:** RDS MySQL 8.0 (`appdb`) in Private Subnets accepting port `3306` exclusively from `ec2-app-sg` (`security.tf`, `data.tf`).
- **Live Verification:** SSM-to-MySQL query confirmed `appdb` connectivity in `0.005s` with zero SSH.

![Architecture Diagram](docs/diagrams/02-week1-core-foundation.png)



### Week 2 — End-to-End Encryption (KMS CMKs, ACM TLS) & Secrets Rotation
- **Dual Rotating KMS CMKs:** Separate Customer Managed Keys (`alias/depi-team-4-data-cmk` and `alias/depi-team-4-ebs-cmk`) with annual key rotation and scoped `ViaService` policies (`kms.tf`).
- **Encryption at Rest:** KMS encryption across EC2 EBS (`20GB gp3`), RDS MySQL 8.0, and S3 App Data Bucket (`depi-team-4-app-data-0481`).
- **Encryption in Transit & Secrets:** ACM TLS 1.3 RSA-2048 certificate (`acm.tf`), S3 `DenyInsecureTransport` HTTPS-only bucket policy, and AWS Secrets Manager auto-rotation (`data.tf`).
- **Live Verification:** All 5 live encryption, KMS rotation, ACM `ISSUED`, and Secrets rotation checks passed.

![Architecture Diagram](docs/diagrams/03-week2-encryption-secrets.png)



### Week 3 — Edge Protection (ALB + Regional AWS WAF) & PrivateLink Endpoints
- **Application Load Balancer (`alb.tf`):** Internet-facing ALB handling `HTTP 80` and `HTTPS 443` (TLS 1.3) with Target Group health checks.
- **Regional AWS WAF (`waf.tf`):** `depi-team-4-waf-acl` enforcing Rate Limiting (`100 req / 5 min`), AWS Managed Common/XSS rules, and SQL Injection (SQLi) protection.
- **AWS PrivateLink (`endpoints.tf`):** Free S3 Gateway Endpoint plus KMS and Secrets Manager Interface Endpoints (Private DNS enabled on HTTPS `443`), keeping internal API traffic off the public internet.
- **Live Verification:** Simulated SQLi, XSS, and 120-request flood tests returned `403 Forbidden` directly at the edge; all 3 VPC Endpoints verified `available`.

![Architecture Diagram](docs/diagrams/04-week3-edge-waf-privatelink.png)



### Week 4 — Monitoring (Flow Logs + Athena), DLP (Macie) & Incident Response
- **Network Visibility & Serverless Forensics (`monitoring.tf`):** VPC Flow Logs (`ALL`) -> Encrypted S3 (`depi-team-4-flow-logs-0481`) -> AWS Glue Catalog (`depi_team_4_flow_logs_db`) -> Amazon Athena (`depi-team-4-workgroup`).
- **Live Athena Audit:** Analyzed `2,615` real Flow Log events in `662 ms` (`34.52 KB` scanned): `1,132 ACCEPT` (43.3%), `800 NODATA/SKIPDATA` (30.6%), and `683 REJECT` (26.1%).
- **Incident Response Containment (`ir_isolation.tf`):** Isolated EC2 (`i-04f1cc3ff8ccd7fe2`) with a 0-Ingress / 0-Egress Quarantine SG (`sg-010fc23faf5c183cb`) while preserving forensic evidence, then restored `ec2-app-sg` via `terraform apply` in `5s`.
- **Amazon Macie DLP (`macie.tf`):** Guarded by `variable "enable_macie" { default = false }` to respect AWS Free Plan limits (`403 SubscriptionRequiredException`) while staying ready for paid accounts (`-var="enable_macie=true"`).

![Architecture Diagram](docs/diagrams/05-week4-monitoring-dlp-ir.png)



---

## 3. Final Unified Defense-in-Depth Architecture

Complete integrated production blueprint combining all four weeks (Edge WAF, TLS 1.3 ALB, 2-AZ Private Compute & RDS, PrivateLink Endpoints, Dual KMS CMKs, Athena Forensics, Macie IaC, and 5-second IR Recovery) into one reproducible Terraform stack aligned with **GDPR** and **PCI-DSS v4.0**.

![Architecture Diagram](docs/diagrams/06-final-complete-architecture.png)



---

## 4. Team Contributions (`depi-team-4`)

| Member | GitHub / IAM | Role | Owned Files |
| :--- | :--- | :--- | :--- |
| **Taha Tamer Salah Fathi** | `tahatame` / `leader-admin` | Team Leader & DevOps Lead | `depi-team-4-init`, `backend.tf`, `data.tf`, `acm.tf` |
| **Ahmed Mohamed Ali** | `ahmed-mowafy` | Network & Monitoring Engineer | `network.tf`, `endpoints.tf`, `monitoring.tf` |
| **Mohamed Wahid** | `mohammed-waheed` | Compute, ALB & IR Engineer | `compute.tf`, `alb.tf`, `ir_isolation.tf` |
| **Mohamed Atef Shendy** | `shendy` | Security & Compliance Engineer | `security.tf`, `kms.tf`, `waf.tf`, `macie.tf` |

### Detailed Role Breakdown

#### Taha Tamer Salah Fathi (`tahatame`) — Team Leader & DevOps Lead
- **Account & IAM Governance (`depi-team-4-init` — 18 Bootstrap Resources):** Locked the AWS Root account with MFA and zero access keys, provisioned `leader-admin` (MFA) and 4 Read-Only IAM Users, and configured AWS Budgets (Zero-Spend + Monthly alerts).
- **Remote State & GitOps Leadership:** Provisioned the encrypted S3 Terraform state backend (`depi-team-4-tfstate-0481` with AES256, versioning, and state locking), enforced `main` branch protection on GitHub, reviewed and merged all **15 Pull Requests**, and acted as the sole runner of `terraform apply` and `terraform destroy`.
- **Data & TLS Module Coverage (`data.tf`, `acm.tf`):** Built and maintained the isolated RDS MySQL 8.0 (`appdb`) with KMS encryption and Secrets Manager auto-rotation, the KMS-encrypted S3 App Data bucket (`depi-team-4-app-data-0481`) with `DenyInsecureTransport`, and the ACM TLS 1.3 RSA-2048 certificate (`app.depi-team-4.internal`).
- **Live AWS Verification & Troubleshooting:** Executed all live end-to-end tests across Weeks 1–4 (SSM-to-MySQL, KMS/Secrets verification, WAF `403` attack tests, Athena SQL queries, IR containment & 5s recovery) and engineered the `enable_macie = false` feature flag for the AWS Free Plan.

#### Ahmed Mohamed Ali (`ahmed-mowafy`) — Network & Monitoring Engineer
- **Core VPC Topology (`network.tf`):** Designed the 2-AZ VPC (`10.0.0.0/16`) across `us-east-1a` and `us-east-1b`, 2 Public and 2 Private Subnets, Internet Gateway, Single NAT Gateway, Route Tables, and custom Private NACL.
- **Zero-Internet AWS Backbone (`endpoints.tf`):** Implemented the free S3 Gateway Endpoint and PrivateLink Interface Endpoints (KMS & Secrets Manager with Private DNS enabled on HTTPS `443`).
- **Network Visibility & Forensics (`monitoring.tf`):** Built the encrypted S3 Flow Logs bucket (`depi-team-4-flow-logs-0481`), VPC Flow Logs (`ALL`), AWS Glue Catalog database (`depi_team_4_flow_logs_db`), and Amazon Athena workgroup (`depi-team-4-workgroup`).

#### Mohamed Wahid (`mohammed-waheed`) — Compute, Load Balancing & IR Engineer
- **Hardened Private Compute (`compute.tf`):** Provisioned the private EC2 `t3.micro` (Amazon Linux 2023 + Nginx) with IMDSv2 enforced, SSM IAM Instance Profile (zero SSH), and a `20GB gp3` root EBS volume encrypted with `ebs-cmk`.
- **Edge Load Balancing (`alb.tf`):** Configured the internet-facing Application Load Balancer (`depi-team-4-alb`) with HTTP `80` + HTTPS `443` (TLS 1.3), Target Group health checks, and Regional WAF association.
- **Incident Response Containment (`ir_isolation.tf`):** Created the zero-ingress, zero-egress Quarantine Security Group (`depi-team-4-ir-quarantine-sg`) enabling instant host isolation while preserving forensic evidence.

#### Mohamed Atef Shendy (`shendy`) — Security & Compliance Engineer
- **Least-Privilege Security Groups (`security.tf`):** Implemented strict Security Group chaining (`ec2-app-sg` and `rds-sg` allowing MySQL `3306` exclusively from `ec2-app-sg`) with zero SSH exposure.
- **Customer Managed Encryption (`kms.tf`):** Created two dedicated KMS CMKs (`alias/depi-team-4-data-cmk` and `alias/depi-team-4-ebs-cmk`) with annual key rotation and scoped `ViaService` policies.
- **Edge WAF & DLP (`waf.tf`, `macie.tf`):** Configured the Regional AWS WAF Web ACL (`depi-team-4-waf-acl` with Rate Limit 100/5m, Common/XSS, and SQLi managed rules) and authored the Amazon Macie DLP IaC configuration (`macie.tf`).

> **Note:** Moustafa Abdelhakim Ismail Serya (`moustafa-serya`) had his Read-Only IAM user provisioned during the Init phase; Weeks 1–4 data-tier deliverables (`data.tf`, `acm.tf`) were covered by the Team Leader (`tahatame`).

---

## 5. Repository Structure

```text
aws-terraform-team-infrastructure/
├── .gitignore          # Excludes .terraform/, *.tfstate, *.tfplan, and credentials
├── README.md           # Project documentation with inline architecture diagrams & team breakdown
├── docs/
│   └── diagrams/       # 6 architecture diagrams (01 through 06) rendered inline above
├── backend.tf          # S3 remote backend (depi-team-4-tfstate-0481), AWS provider & default tags
├── network.tf          # 2-AZ VPC (10.0.0.0/16), 4 Subnets, IGW, Single NAT GW, Route Tables, Private NACL
├── security.tf         # Least-privilege Security Groups (ec2-app-sg & rds-sg with SG chaining)
├── compute.tf          # Private EC2 (t3.micro, Amazon Linux 2023, Nginx, IMDSv2, SSM Role, KMS EBS)
├── data.tf             # Isolated RDS MySQL 8.0 (KMS + Secrets Manager) & KMS-encrypted S3 App Data bucket
├── kms.tf              # Two Customer Managed Keys (data-cmk, ebs-cmk) with annual rotation & ViaService policies
├── acm.tf              # RSA 2048 TLS certificate imported into AWS Certificate Manager
├── waf.tf              # Regional AWS WAF Web ACL (Rate Limit 100/5m, Common/XSS, SQLi managed rules)
├── endpoints.tf        # S3 Gateway Endpoint + KMS & Secrets Manager PrivateLink Interface Endpoints
├── alb.tf              # Internet-facing ALB (HTTP 80 + HTTPS 443 TLS 1.3), Target Group & WAF association
├── monitoring.tf       # Encrypted S3 Flow Logs bucket, VPC Flow Logs (ALL), Glue DB & Athena Workgroup
├── macie.tf            # Amazon Macie account & S3 DLP scan job guarded by `enable_macie` feature flag
└── ir_isolation.tf     # Zero-ingress, zero-egress Incident Response Quarantine Security Group
```

---

## 6. Quick Start

### Prerequisites
- **Terraform** `>= 1.10`
- **AWS CLI v2** configured with named profile `depi-team-4` in `us-east-1`:
  ```bash
  aws configure --profile depi-team-4
  aws sts get-caller-identity --profile depi-team-4
  ```

### Engineer Workflow (Read-Only `plan` & Pull Request)
```bash
git checkout main && git pull
git checkout -b feature/<your-task>
terraform init
terraform fmt && terraform validate
terraform plan -no-color
```

### Team Leader Deployment (`apply` & Cost Hygiene)
```bash
git checkout main && git pull
terraform init
terraform plan
terraform apply

# On Paid AWS Accounts (enables Amazon Macie DLP scanning):
terraform apply -var="enable_macie=true"

# Tear down all resources after testing to prevent ongoing charges:
terraform destroy
```