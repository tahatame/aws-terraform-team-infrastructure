# Secure AWS Infrastructure & Enterprise Data Protection

**DEPI Graduation Project — Team 4 (`depi-team-4`)**  
**Supervisor:** Eng. Ahmed Samy  
**Region:** `us-east-1` (N. Virginia) | **IaC:** Terraform (`>= 1.10`, `hashicorp/aws ~> 6.0`)  
**Interactive Architecture Workspace:** [View Full Blueprint on Eraser.io](https://app.eraser.io/workspace/6FESNs1pbPWmrV3ElELH?origin=share)

---

## Overview

This repository contains the complete, modular **Infrastructure as Code (IaC)** implementation for a defense-in-depth AWS cloud environment built over a 4-week capstone roadmap. Every resource is version-controlled through a protected **GitOps Pull Request workflow** backed by an encrypted **Amazon S3 Remote State (`depi-team-4-tfstate-0481`)** with native state locking.

### Core Security Principles
- **Zero-SSH Compute Access:** Private EC2 instances have no public IPs and no open port `22`; administration runs exclusively over **AWS Systems Manager (SSM) Session Manager**.
- **Strict Least Privilege & IAM Separation:** The AWS Root account is locked with MFA and zero access keys. Engineers operate with Read-Only IAM permissions (`terraform plan` only), while the Team Leader reviews PRs and executes `terraform apply` / `terraform destroy`.
- **End-to-End Encryption:** Separate **AWS KMS Customer Managed Keys (CMKs)** with automatic annual rotation encrypt EBS, RDS, S3, and Secrets Manager; **ACM TLS 1.3** and S3 `DenyInsecureTransport` protect data in transit.
- **Zero-Internet AWS API Routing:** **AWS PrivateLink** (Interface Endpoints for KMS and Secrets Manager) and an **S3 Gateway Endpoint** keep internal traffic off the public internet.
- **Continuous Audit & Automated Recovery:** **VPC Flow Logs** feed **Amazon Athena** for serverless SQL forensics, while a zero-traffic **IR Quarantine Security Group** enables instant host isolation and 5-second Terraform drift recovery.

---

## Architecture Blueprints (6 Diagrams)

> All 6 diagrams below are stored in `docs/diagrams/` and can also be explored interactively in our [Eraser.io Workspace](https://app.eraser.io/workspace/6FESNs1pbPWmrV3ElELH?origin=share).

### 1. Project Overview, IAM Governance & GitOps Workflow
End-to-end team governance: MFA-locked Root & Leader Admin accounts, 4 Read-Only IAM engineers, AWS Budgets, protected `main` branch with 15 reviewed PRs, and S3 remote state locking.



### 2. Week 1 — Network Foundation, Private Compute & Isolated RDS
2-AZ VPC (`10.0.0.0/16`) with Public/Private subnets, IGW, Single NAT Gateway, Private NACL, Private EC2 (`t3.micro`, SSM-only, no SSH), and RDS MySQL 8.0 accepting port `3306` exclusively from `ec2-app-sg`.



### 3. Week 2 — End-to-End Encryption (KMS CMKs, ACM TLS) & Secrets Rotation
Dual rotating KMS CMKs (`data-cmk` & `ebs-cmk`), KMS-encrypted EBS/RDS/S3 (`depi-team-4-app-data-0481`), Secrets Manager auto-rotation, S3 `DenyInsecureTransport`, and ACM TLS 1.3 certificate (`app.depi-team-4.internal`).



### 4. Week 3 — Edge Protection (ALB + Regional AWS WAF) & PrivateLink Endpoints
Internet-facing ALB (`HTTP 80` + `HTTPS 443` TLS 1.3) protected by Regional AWS WAF (`depi-team-4-waf-acl`: Rate Limit 100/5m, Common/XSS, SQLi), plus S3 Gateway and KMS/Secrets Interface Endpoints.



### 5. Week 4 — Network Monitoring (Flow Logs + Athena), DLP (Macie) & Incident Response
VPC Flow Logs (`ALL`) -> Encrypted S3 -> Glue Catalog -> Amazon Athena serverless SQL (`2,615` events audited), Amazon Macie DLP guarded by `enable_macie` flag, and 0-rule IR Quarantine SG with 5-second Terraform recovery.



### 6. Final Unified Defense-in-Depth Architecture
Complete integrated production blueprint combining all four weeks into one reproducible Terraform stack.



---

## 4-Week Implementation & Live Verification

| Phase | Scope & AWS Services | Terraform Files | Live Verification Highlights |
| :--- | :--- | :--- | :--- |
| **Init** | Root & Admin MFA, 4 Read-Only IAM Users, S3 Remote State + Lockfile, GitHub Branch Protection, AWS Budgets | `depi-team-4-init` (Private) + `backend.tf` | 18 bootstrap resources live; Zero-Spend & Monthly Budgets active |
| **Week 1** | 2-AZ VPC (`10.0.0.0/16`), Public/Private Subnets, IGW, Single NAT GW, Private NACL, Least-Privilege SGs, Private EC2 (SSM), Isolated RDS MySQL 8.0 | `network.tf`, `security.tf`, `compute.tf`, `data.tf` | Verified SSM-to-MySQL query showing `appdb` in `0.005s` (no SSH) |
| **Week 2** | 2 Rotating KMS CMKs (`data-cmk`, `ebs-cmk`), Encrypted EBS/RDS/S3 (`depi-team-4-app-data-0481`), Secrets Manager Auto-Rotation, ACM TLS 1.3 Cert | `kms.tf`, `compute.tf`, `data.tf`, `acm.tf` | All 5 live encryption, KMS rotation, ACM `ISSUED`, and Secrets rotation tests passed |
| **Week 3** | Public Application Load Balancer (HTTP 80 + HTTPS 443 TLS 1.3), Regional AWS WAF (SQLi, XSS, Rate Limit 100/5m), S3 Gateway & KMS/Secrets PrivateLink | `waf.tf`, `endpoints.tf`, `alb.tf` | Verified `403 Forbidden` blocks on SQLi, XSS, and 120-req flood; 3 Endpoints `available` |
| **Week 4** | VPC Flow Logs (`ALL`) -> S3 -> Glue -> Amazon Athena, Amazon Macie DLP IaC (`enable_macie` flag), IR Quarantine SG, GDPR & PCI-DSS Compliance | `monitoring.tf`, `macie.tf`, `ir_isolation.tf` | Queried `2,615` Flow Log events (`1,132 ACCEPT` / `800 NODATA` / `683 REJECT` in `662 ms`); `5s` Terraform IR drift recovery |

---

## Team Contributions (`depi-team-4`)

| Member | GitHub / IAM | Role | Owned Files |
| :--- | :--- | :--- | :--- |
| **Taha Tamer Salah Fathi** | `tahatame` / `leader-admin` | Team Leader & DevOps Lead | `depi-team-4-init`, `backend.tf`, `data.tf`, `acm.tf` |
| **Ahmed Mohamed Ali** | `ahmed-mowafy` | Network & Monitoring Engineer | `network.tf`, `endpoints.tf`, `monitoring.tf` |
| **Mohamed Wahid** | `mohammed-waheed` | Compute, ALB & IR Engineer | `compute.tf`, `alb.tf`, `ir_isolation.tf` |
| **Mohamed Atef Shendy** | `shendy` | Security & Compliance Engineer | `security.tf`, `kms.tf`, `waf.tf`, `macie.tf` |

### Detailed Role Breakdown

#### 1. Taha Tamer Salah Fathi (`tahatame`) — Team Leader & DevOps Lead
- **Account & IAM Governance (`depi-team-4-init` — 18 Bootstrap Resources):** Locked the AWS Root account with MFA and zero access keys, provisioned `leader-admin` (MFA) and 4 Read-Only IAM Users, and configured AWS Budgets (Zero-Spend + Monthly alerts).
- **Remote State & GitOps Leadership:** Provisioned the encrypted S3 Terraform state backend (`depi-team-4-tfstate-0481` with AES256, versioning, and state locking), enforced `main` branch protection on GitHub, reviewed and merged all **15 Pull Requests**, and acted as the sole runner of `terraform apply` and `terraform destroy`.
- **Data & TLS Module Coverage (`data.tf`, `acm.tf`):** Built and maintained the isolated RDS MySQL 8.0 (`appdb`) with KMS encryption and Secrets Manager auto-rotation, the KMS-encrypted S3 App Data bucket (`depi-team-4-app-data-0481`) with `DenyInsecureTransport`, and the ACM TLS 1.3 RSA-2048 certificate (`app.depi-team-4.internal`).
- **Live AWS Verification & Troubleshooting:** Executed all live end-to-end tests across Weeks 1–4 (SSM-to-MySQL, KMS/Secrets verification, WAF `403` attack tests, Athena SQL queries, IR containment & 5s recovery) and engineered the `enable_macie = false` feature flag to handle the AWS Free Plan restriction cleanly.

#### 2. Ahmed Mohamed Ali (`ahmed-mowafy`) — Network & Monitoring Engineer
- **Core VPC Topology (`network.tf`):** Designed the 2-AZ VPC (`10.0.0.0/16`) across `us-east-1a` and `us-east-1b`, 2 Public and 2 Private Subnets, Internet Gateway, Single NAT Gateway, Route Tables, and custom Private NACL.
- **Zero-Internet AWS Backbone (`endpoints.tf`):** Implemented the free S3 Gateway Endpoint and PrivateLink Interface Endpoints (KMS & Secrets Manager with Private DNS enabled on HTTPS `443`).
- **Network Visibility & Forensics (`monitoring.tf`):** Built the encrypted S3 Flow Logs bucket (`depi-team-4-flow-logs-0481`), VPC Flow Logs (`ALL`), AWS Glue Catalog database (`depi_team_4_flow_logs_db`), and Amazon Athena workgroup (`depi-team-4-workgroup`).

#### 3. Mohamed Wahid (`mohammed-waheed`) — Compute, Load Balancing & IR Engineer
- **Hardened Private Compute (`compute.tf`):** Provisioned the private EC2 `t3.micro` (Amazon Linux 2023 + Nginx) with IMDSv2 enforced, SSM IAM Instance Profile (zero SSH), and a `20GB gp3` root EBS volume encrypted with `ebs-cmk`.
- **Edge Load Balancing (`alb.tf`):** Configured the internet-facing Application Load Balancer (`depi-team-4-alb`) with HTTP `80` + HTTPS `443` (TLS 1.3), Target Group health checks, and Regional WAF association.
- **Incident Response Containment (`ir_isolation.tf`):** Created the zero-ingress, zero-egress Quarantine Security Group (`depi-team-4-ir-quarantine-sg`) enabling instant host isolation while preserving forensic evidence.

#### 4. Mohamed Atef Shendy (`shendy`) — Security & Compliance Engineer
- **Least-Privilege Security Groups (`security.tf`):** Implemented strict Security Group chaining (`ec2-app-sg` and `rds-sg` allowing MySQL `3306` exclusively from `ec2-app-sg`) with zero SSH exposure.
- **Customer Managed Encryption (`kms.tf`):** Created two dedicated KMS CMKs (`alias/depi-team-4-data-cmk` and `alias/depi-team-4-ebs-cmk`) with annual key rotation and scoped `ViaService` policies.
- **Edge WAF & DLP (`waf.tf`, `macie.tf`):** Configured the Regional AWS WAF Web ACL (`depi-team-4-waf-acl` with Rate Limit 100/5m, Common/XSS, and SQLi managed rules) and authored the Amazon Macie DLP IaC configuration (`macie.tf`).

> **Note:** Moustafa Abdelhakim Ismail Serya (`moustafa-serya`) had his Read-Only IAM user provisioned during the Init phase; Weeks 1–4 data-tier deliverables (`data.tf`, `acm.tf`) were covered by the Team Leader (`tahatame`).

---

## Repository Structure

```text
aws-terraform-team-infrastructure/
├── .gitignore          # Excludes .terraform/, *.tfstate, *.tfplan, and credentials
├── README.md           # Project documentation, 6 architecture diagrams & team breakdown
├── docs/
│   └── diagrams/       # 6 Eraser.io / PNG architecture blueprints (01 through 06)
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

## Quick Start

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
# Commit, push your branch, and open a Pull Request to `main` with the plan output
```

### Team Leader Deployment (`apply` & Cost Hygiene)
```bash
git checkout main && git pull
terraform init
terraform plan
terraform apply

# On Paid AWS Accounts (enables Amazon Macie DLP scanning):
terraform apply -var="enable_macie=true"

# Tear down all resources after testing to prevent ongoing NAT/ALB/RDS/Endpoint charges:
terraform destroy
```

---

## AWS Free Plan Governance Note (Amazon Macie)

During live testing on an AWS Free Account Plan, `Macie2:EnableMacie` returned `403 SubscriptionRequiredException` due to Free Plan service restrictions. To keep the codebase 100% reproducible without forcing paid account upgrades, `macie.tf` implements a feature flag (`variable "enable_macie" { default = false }`). Paid or production AWS accounts can enable Macie in one command using `-var="enable_macie=true"`.
