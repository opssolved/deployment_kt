# Scripts Reference

This document summarizes script responsibilities and safe ordering.
It is intentionally not a copy of internal scripts.

## Block A - Prerequisites

```
┌─────────────────────────────────────────────────────┐
│ HERE: <A> Required CLI tools                        │
│ - docker                                             │
│ - terraform                                          │
│ - cloud provider CLI                                 │
│ - firebase-tools (if function deployment is used)    │
└─────────────────────────────────────────────────────┘
```

## Block B - Script categories

| Category | Goal | Input placeholders |
| --- | --- | --- |
| `build_and_publish` | Build images and push to registry | `<REGISTRY_HOST>`, `<IMAGE_TAG>` |
| `infra_plan_apply` | Plan/apply infrastructure | `<DEPLOY_ENV>`, `<STATE_KEY>` |
| `functions_configure` | Configure function runtime variables | `<FUNCTION_PROJECT_ID>`, `<WEBHOOK_URL>` |
| `functions_deploy` | Deploy serverless functions | `<FUNCTION_PROJECT_ID>`, `<AUTH_TOKEN>` |
| `smoke_test` | Verify endpoint health and key paths | `<PUBLIC_BASE_URL>` |

## Block C - Safe execution sequence

```
┌─────────────────────────────────────────────────────┐
│ HERE: <C> Recommended order                         │
│ 1) Authenticate                                      │
│ 2) Build and publish images                          │
│ 3) IaC plan/apply                                    │
│ 4) Configure function/webhook values                 │
│ 5) Deploy functions                                  │
│ 6) Run smoke tests                                   │
└─────────────────────────────────────────────────────┘
```

## Block D - Validation checks

- Confirm auth is valid before any deploy command.
- Confirm target environment class (`non_prod` vs `prod`).
- Confirm webhook and public URLs point to the expected domain set.
- Confirm no script prints secrets in logs.

## Block E - Redaction policy for shared scripts

- Keep only command categories and placeholder flags.
- Remove concrete URLs, account IDs, and default project names.
- Remove any token examples that resemble production format.
