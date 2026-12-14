# 🧩 03 · Network module + `moved` blocks

The 18-resource network from [02](../02-remote-state-and-network) refactored into a reusable module, **without rebuilding anything**.

```mermaid
flowchart LR
    root[root: main.tf] --> mod[module.network]
    mod --> vpc[VPC] --> sn[6 subnets<br/>3 public · 3 private]
    mod --> igw[Internet gateway] & nat[NAT gateway + EIP] & rt[Route tables]
```

| File | What it does |
|---|---|
| [`main.tf`](main.tf) | Calls `module "network"` from `./modules/network` |
| [`moved.tf`](moved.tf) | Maps every old address (`aws_vpc.app1`) to its new one (`module.network.aws_vpc.app1`), so `terraform plan` shows **moves, not destroy + create** |
| [`modules/network/`](modules/network) | VPC, subnets, internet gateway, NAT, routes |

**Why it matters:** refactoring live infrastructure into modules is everyday work on a real team. `moved` blocks let you do it with zero downtime.

**Result:** without the `moved` blocks the plan was **18 to add, 18 to destroy** (a full rebuild). With 18 `moved` blocks generated from `terraform state list` it became **0 to add, 0 to change, 0 to destroy**, all 18 "has moved to module.network". Then destroyed cleanly.
