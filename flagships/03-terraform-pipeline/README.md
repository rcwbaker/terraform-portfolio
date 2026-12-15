# 🚀 Flagship 3 · Terraform delivery pipeline

> **Status:** 🟡 started: this repo already runs `fmt` + `validate` on every push ([workflow](../../.github/workflows/terraform-ci.yml))

How real teams ship Terraform: every change is checked, scanned, planned, reviewed and approved before it touches the cloud.

```mermaid
flowchart LR
    PR[Pull request] --> F[fmt + validate] --> L[tflint] --> C[checkov security scan] --> P[plan<br/>posted to the PR]
    P --> J[Jira change request<br/>plan attached]
    J -->|approved| A[apply via OIDC role]
    J -->|rejected| X[stop]
```

## Checklist
- [x] `terraform fmt -check` + `validate` on every push and PR
- [ ] `tflint` (AWS ruleset)
- [ ] `checkov` security scan, failing on high findings
- [ ] `plan` on PRs, output posted as a PR comment
- [ ] **OIDC**: GitHub assumes an AWS IAM role, no access keys stored anywhere
- [ ] Jira change request created from the saved plan; apply only when approved (from my SEIR BAM 9.4 / 9.5 scripts)
- [ ] Diagram, screenshots of a passing and a failing PR
- [ ] **What broke and how I fixed it**
