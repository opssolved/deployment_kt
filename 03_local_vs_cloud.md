# Local vs Cloud Deployment Model

This section compares operating modes without exposing concrete platform IDs.

## Block A - Local development profile

```
┌─────────────────────────────────────────────────────┐
│ HERE: <A> Local orchestration                       │
│ - Run compose stack on a workstation                │
│ - Mount source directories for fast iteration       │
│ - Use local or shared non-production credentials    │
└─────────────────────────────────────────────────────┘
```

Typical local roles:

- `service_alpha` - API runtime.
- `service_beta` - AI/runtime processing.
- `service_gamma` - chat or interaction service.
- `worker_alpha` and `worker_beta` - background processing.
- `frontend_alpha` - web client.

## Block B - Cloud delivery profile

```
┌─────────────────────────────────────────────────────┐
│ HERE: <B> Managed runtime deployment                │
│ - CI builds immutable images                        │
│ - Images promoted to <CONTAINER_REGISTRY>           │
│ - IaC applies desired state in managed environment  │
└─────────────────────────────────────────────────────┘
```

Typical cloud characteristics:

- Separate environment classes (`non_prod`, `prod`).
- Horizontal scaling and worker concurrency tuning.
- Secret injection via managed secret store.
- Domain and TLS binding as post-deployment step.

## Block C - Responsibility matrix

| Topic | Local mode | Cloud mode |
| --- | --- | --- |
| Build source | Developer machine | CI pipeline |
| Runtime config | `.env`/local vars | secret manager + pipeline vars |
| Scaling | Manual/static | autoscaling policies |
| Service discovery | compose network | managed ingress/service endpoints |
| Observability | local logs | centralized logs/metrics/tracing |
| Rollback | rebuild/restart | image version rollback + IaC state |

## Migration guidance

- Validate service contract compatibility in local mode first.
- Promote immutable images and deploy through IaC only.
- Keep a clear split between documentation placeholders and real values.
