# Pipeline Overview

This document describes the deployment flow in generic blocks only.

```
┌─────────────────────────────────────────────────────┐
│ HERE: <A> Source and trigger                        │
│ - Trigger on selected branches or manual dispatch   │
│ - Map branch family to target environment class     │
└─────────────────────────────────────────────────────┘
```

```
┌─────────────────────────────────────────────────────┐
│ HERE: <B> Cloud authentication and context setup    │
│ - Authenticate with <CLOUD_IDENTITY_METHOD>        │
│ - Resolve runtime variables from <CONFIG_SOURCE>    │
└─────────────────────────────────────────────────────┘
```

```
┌─────────────────────────────────────────────────────┐
│ HERE: <C> Container build and registry publish      │
│ - Build images for service_alpha/service_beta/...   │
│ - Tag images with commit identifier                 │
│ - Push to <CONTAINER_REGISTRY>                      │
└─────────────────────────────────────────────────────┘
```

```
┌─────────────────────────────────────────────────────┐
│ HERE: <D> Infrastructure as Code apply              │
│ - Init remote state at <STATE_BACKEND>              │
│ - Plan using environment-specific variables          │
│ - Apply to create or update runtime resources       │
└─────────────────────────────────────────────────────┘
```

```
┌─────────────────────────────────────────────────────┐
│ HERE: <E> Post-deploy wiring (optional)             │
│ - Bind custom domains                               │
│ - Configure function/webhook runtime settings       │
│ - Run smoke checks and output service URLs          │
└─────────────────────────────────────────────────────┘
```

## Generic execution flow

```mermaid
flowchart TD
    triggerEvent["Trigger (branch_or_manual)"] --> checkout["Checkout source"]
    checkout --> cloudAuth["Cloud auth and env resolve"]
    cloudAuth --> buildPush["Build_and_push images"]
    buildPush --> terraformPlan["Terraform plan"]
    terraformPlan --> terraformApply["Terraform apply"]
    terraformApply --> postDeploy["Optional post-deploy setup"]
    postDeploy --> verify["Smoke checks and outputs"]
```

## Notes for adopters

- Keep naming and topology generic in shared docs.
- Put destructive operations behind explicit approval gates.
- Treat this as a process template, not a literal copy target.
