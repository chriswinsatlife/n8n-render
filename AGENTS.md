# Render Operations Instructions

Read `FAILURE_LOG.md` and `docs/render_operations.md` before inspecting or changing this repository. The operations document contains the last verified live Render snapshot, its WITA timestamp, the authority order, and read-only inspection commands.

## Source of Truth

- Live Render API and Dashboard are authoritative for service type, plans, resource IDs, environment values, disks, commands, image references, and deployed image digests.
- GitHub `main` is authoritative for the web service Dockerfile and GitHub Actions workflows.
- Local documentation is explanatory and becomes stale after a live deployment, Render configuration change, GitHub workflow change, or image update.
- `render.yaml` is an empty, historical, non-authoritative Blueprint placeholder. Never apply it to the existing grandfathered project.
- `render_queue_mode.yaml` is a historical, non-authoritative queue-mode draft. Never apply it to the existing grandfathered project.
- `~/github/n8n-background-worker/render.yaml` is a historical export describing three Docker workers. The live project has one image-backed worker.

## Live Service Roles

Before changing n8n services or queue operation, read [Live Service Roles](docs/agent_operating_reference.md#live-service-roles).

## Update and Deploy Behavior

Before updating or deploying either n8n service, read [Update and Deploy Behavior](docs/agent_operating_reference.md#update-and-deploy-behavior).

## Required Inspection

Before treating repository documentation as current deployment state, read [Required Inspection](docs/agent_operating_reference.md#required-inspection).

## Deployment Safety

- Do not use n8n’s one-line installer or Docker Compose for this Render-hosted setup.
- Do not apply a historical Blueprint to the existing project.
- Do not recreate services, change plans, replace disks, or alter environment values merely to make a historical Blueprint validate.
- Do not trigger a Render deployment or restart without explicit authorization for that live operation.
- Before an approved update, inspect the live state and record a fresh timestamp.
- After every approved Render deployment or Render configuration change, update `FAILURE_LOG.md` with the deploy ID, trigger, result, image digest when applicable, and local WITA timestamp.
- After changing this repository’s deployment-related code or configuration, update `FAILURE_LOG.md`.

## Repository Map

Before locating deployment code or operational records, read [Repository Map](docs/agent_operating_reference.md#repository-map).

## Historical Incident Notes

Before using historical incident notes, read [Historical Incident Notes](docs/agent_operating_reference.md#historical-incident-notes).

## Official References

Before researching Render or n8n deployment behavior, read [Official References](docs/agent_operating_reference.md#official-references).

