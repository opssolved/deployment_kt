# Configuration and Secrets (Category-Only)

This file lists classes of configuration needed for a deployment pipeline.
No concrete values are included.

## Block A - Platform access

| Name pattern | Purpose | Example format |
| --- | --- | --- |
| `<CLOUD_DEPLOY_CREDENTIALS>` | CI authentication to cloud provider | JSON or OIDC binding |
| `<SUBSCRIPTION_OR_ACCOUNT_ID>` | Scope for cloud API operations | UUID or account string |
| `<RESOURCE_GROUP_OR_NAMESPACE>` | Logical grouping for deployed resources | string |

## Block B - Container registry

| Name pattern | Purpose | Example format |
| --- | --- | --- |
| `<CONTAINER_REGISTRY_HOST>` | Registry endpoint for image push/pull | `registry.example.com` |
| `<REGISTRY_USERNAME>` | Registry login principal | string |
| `<REGISTRY_PASSWORD>` | Registry secret | masked secret |

## Block C - Infrastructure state and IaC

| Name pattern | Purpose | Example format |
| --- | --- | --- |
| `<TF_STATE_BACKEND_NAME>` | Remote backend location for state | storage account/bucket |
| `<TF_STATE_KEY>` | Environment-specific state path/key | `service-env.tfstate` |
| `<DEPLOY_ENVIRONMENT>` | Deployment mode selector | `dev`, `stage`, `prod` |

## Block D - Runtime application dependencies

| Name pattern | Purpose | Example format |
| --- | --- | --- |
| `<DATABASE_URL>` | Primary relational datastore connection | DSN string |
| `<CACHE_URL_OR_REDIS>` | Queue/cache endpoint | URL or host:port |
| `<MESSAGE_BROKER_URL>` | Worker broker endpoint | URL |
| `<AUTH_TOKEN_OR_SERVICE_TOKEN>` | Service-to-service authentication | random secret |

## Block E - AI, integrations, and notifications

| Name pattern | Purpose | Example format |
| --- | --- | --- |
| `<LLM_ENDPOINT>` | Model provider endpoint | HTTPS URL |
| `<LLM_API_KEY>` | Model provider key | masked secret |
| `<WEBHOOK_TOKEN>` | Inbound webhook verification | random secret |
| `<EMAIL_PROVIDER_KEY>` | Transactional email provider | API key |
| `<SMS_PROVIDER_KEY>` | SMS gateway integration | API key |
| `<OBS_PUBLIC_KEY>` / `<OBS_SECRET_KEY>` | Observability/tracing | key pair |

## Block F - Frontend and domain routing

| Name pattern | Purpose | Example format |
| --- | --- | --- |
| `<PUBLIC_API_BASE_URL>` | Browser-facing backend base URL | HTTPS URL |
| `<FRONTEND_CUSTOM_DOMAIN>` | Public frontend hostname | `app.example.com` |
| `<BACKEND_CUSTOM_DOMAIN>` | Public API hostname | `api.example.com` |

## Guardrails

- Never place concrete values in shared transfer documents.
- Keep production tuning values environment-owned by the recipient.
- Rotate all credentials before any external handover.
