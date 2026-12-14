# 🗄️ 03 · Remote state + network

The Class 8 "class 5" lab (Weeks 8–9).

1. [`bootstrap_state/`](bootstrap_state): creates the S3 bucket that will hold the state (eu-west-1).
2. [`A-backend.tf`](A-backend.tf): points Terraform at that bucket; `terraform init -migrate-state` moves the local state into S3.
3. `0-Auth.tf` → `5-Route.tf`: VPC, 6 subnets (3 public + 3 private), internet gateway, one NAT gateway, route tables: **18 resources**.
4. Reviewed destroy: `plan -destroy` checked before applying, state list empty afterwards.

📝 Full write-up, mistakes and commands I now know by heart: [NOTES.md](NOTES.md) · 📸 [screenshots](../evidence)
