# Deployment Knowledge Transfer

This directory is a deployment handover package for a child company.
It explains deployment process shape and operational stages without exposing
proprietary naming, environment identifiers, credential material, or internal
infrastructure fingerprints.

Use this package as a reference template and replace placeholders with your own
organization-specific values.

## Included files

- `01_pipeline_overview.md` - CI/CD stages in block format and generic flow.
- `02_configuration_and_secrets.md` - configuration categories and secret classes.
- `03_local_vs_cloud.md` - local vs cloud deployment model comparison.
- `04_scripts_reference.md` - script patterns and safe execution sequence.
- `workflow_skeleton.yml` - optional minimal CI skeleton with placeholders.

## Placeholder notation

- `<A>`, `<B>`, `<C>`: major architecture blocks.
- `<PLACEHOLDER_NAME>`: replace with your own values.
- `service_alpha`, `worker_beta`: generic service roles.

## Sharing boundary

- Safe to share: process stages, sequence, dependency categories.
- Not included: real resource names, tokens, project IDs, endpoint hosts, keys.
