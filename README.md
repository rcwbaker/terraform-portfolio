<p align="center"><img src="assets/banner.svg" alt="Terraform Portfolio: Ronnie Baker" width="100%"></p>

<p align="center">
  <a href="https://github.com/rcwbaker/terraform-portfolio/actions/workflows/terraform-ci.yml"><img alt="terraform-ci" src="https://github.com/rcwbaker/terraform-portfolio/actions/workflows/terraform-ci.yml/badge.svg"></a>
  <img alt="AWS SAA" src="https://img.shields.io/badge/AWS%20SAA--C03-certified-ff9900?style=for-the-badge&logo=amazonwebservices&logoColor=white&labelColor=0d1b2a">
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-%E2%89%A5%201.10-7b42bc?style=for-the-badge&logo=terraform&logoColor=white&labelColor=0d1b2a">
  <img alt="Terraform Associate" src="https://img.shields.io/badge/Terraform%20Associate-in%20progress-2fd5c5?style=for-the-badge&labelColor=0d1b2a">
</p>

# 🟩 Terraform Portfolio

Infrastructure as code I've built, applied to real AWS accounts, verified and torn down. Every folder runs through [CI](.github/workflows/terraform-ci.yml) (`terraform fmt` + `validate`) on every push.

> **About me:** Ronnie Baker · AWS Certified Solutions Architect – Associate (Nov 2026) · SEIR Foundations (cloud engineering) Class 8 · focused on AWS, GCP and Terraform.

## 🧱 Foundations: done

| # | Project | What it shows | Proof |
|---|---|---|---|
| 01 | [🔐 First VPC: the full lifecycle](foundations/01-first-vpc) | `init → validate → plan → apply → destroy`; tag change applied **in place** vs. CIDR change forcing **replacement** | 16 command logs |
| 02 | [🗄️ Remote state + production network](foundations/02-remote-state-and-network) | S3 state bucket bootstrap, `-migrate-state` to an encrypted S3 backend with native locking, then an **18-resource network** (VPC, 3 public + 3 private subnets, IGW, NAT, routes). Built and destroyed **21 times** with scripted plan checks | [Notes + mistakes](foundations/02-remote-state-and-network/NOTES.md) · [21 runs evidence](https://github.com/rcwbaker/seir-foundations-homework/tree/main/module1/lesson4a_terraform/runs) |
| 03 | [🧩 Network module + `moved` blocks](foundations/03-network-module) | Refactored the live network into a module with **zero rebuild**: 18 to add / 18 to destroy → **0 / 0 / 0** with 18 `moved` blocks | Plan before/after |

## 🚀 Flagship projects: in progress

| # | Project | Proves | Status |
|---|---|---|---|
| 1 | [🏗️ Production-style AWS platform](flagships/01-aws-platform) | Modules, multi-AZ, ALB + ASG, RDS + Secrets Manager, CloudFront + WAF, Transit Gateway across 2 regions | 🛠️ planned |
| 2 | [🔗 AWS ↔ GCP HA VPN](flagships/02-aws-gcp-ha-vpn) | Multi-cloud, BGP, redundant IPsec tunnels, failover test | 🛠️ planned |
| 3 | [🚀 Terraform delivery pipeline](flagships/03-terraform-pipeline) | fmt / validate / tflint / checkov / plan on PRs, OIDC, Jira-approved applies | 🟡 started (CI live) |

### ✅ Checklist every flagship must pass

- [ ] Architecture diagram
- [ ] Modules + remote state with locking
- [ ] README: what it builds, how to run it, **cost per hour**, `terraform destroy`
- [ ] Screenshots as proof (account numbers masked)
- [ ] **What broke and how I fixed it**
- [ ] No secrets, state files or hardcoded account IDs (see [`.gitignore`](.gitignore))

## 🛠️ Skills shown here

| Area | Where |
|---|---|
| Terraform workflow, plan review, in-place vs replace | [01](foundations/01-first-vpc) |
| Remote state (S3 + lockfile), state migration | [02](foundations/02-remote-state-and-network) |
| AWS networking: multi-AZ VPC, NAT, routing | [02](foundations/02-remote-state-and-network), [03](foundations/03-network-module) |
| Modules and zero-downtime refactors (`moved`) | [03](foundations/03-network-module) |
| CI for infrastructure code | [workflow](.github/workflows/terraform-ci.yml) |

## ▶️ Run a project

```bash
cd foundations/01-first-vpc
terraform init
terraform plan -out=tfplan     # read it before applying
terraform apply tfplan
terraform destroy              # NAT gateways are billed by the hour
```

Set your own AWS profile and region in `0-auth.tf` / `0-Auth.tf` first.

<p align="center"><sub>🟩 Built with Terraform on AWS · Ronnie Baker · 2026</sub></p>
