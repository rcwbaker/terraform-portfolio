# 🏗️ Flagship 1 · Production-style AWS platform

> **Status:** 🛠️ planned

A real multi-region AWS stack, written as **modules**, the way a platform team would ship it.

```mermaid
flowchart LR
    U((Users)) --> CF[CloudFront + WAF]
    CF --> ALB[ALB] --> ASG[Auto Scaling group<br/>private subnets]
    ASG --> RDS[(RDS Multi-AZ)]
    ASG -.-> SM[Secrets Manager]
    ASG -.-> CW[CloudWatch alarms → SNS]
    subgraph R1[us-east-1]
      ALB
      ASG
      RDS
    end
    R1 <-->|Transit Gateway peering| R2[second region VPC]
```

## Checklist
- [ ] Modules: `network`, `compute`, `database`, `edge` (CloudFront + WAF), `observability`
- [ ] Multi-AZ VPC: public + private + database subnets, NAT per AZ
- [ ] ALB + Auto Scaling (launch template, health checks, scaling policy)
- [ ] RDS Multi-AZ, password generated into **Secrets Manager** (never in code or state outputs)
- [ ] CloudFront in front of the ALB, **WAF** managed rules, origin only reachable from CloudFront
- [ ] Transit Gateway to a second region
- [ ] CloudWatch alarms → SNS email
- [ ] Remote state in S3 with locking
- [ ] Architecture diagram, cost per hour, `destroy` command, screenshots
- [ ] **What broke and how I fixed it**
