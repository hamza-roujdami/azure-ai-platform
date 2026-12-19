# Azure Agent Launchpad

A ready-to-deploy accelerator that gives organisations a private, governed AI platform on
Azure, and gives AI teams self-service environments to build apps and agents on it.

> **Status: early design.** Nothing here is deployable yet. The current stage, open decisions
> and next steps are in [`docs/architecture/status.md`](docs/architecture/status.md).

## What it covers

The accelerator is planned as layers that can be adopted separately:

| Layer | Purpose | Main Azure services |
|---|---|---|
| **Landing zone** | Networking, identity, governance and shared monitoring for AI workloads | Virtual network, private endpoints, Entra ID, Azure Policy, Log Analytics |
| **AI platform** | Model and agent hosting for teams | Microsoft Foundry, Azure AI Search, Cosmos DB, Key Vault |
| **AI gateway** | One controlled entry point for models and agents: routing, quotas, auth and logging | Azure API Management |
| **Agent workloads** | Agent templates built with the Microsoft Agent Framework | Microsoft Agent Framework (Python), Foundry hosted agents, Container Apps |

Design principles, from the repo rules:

- **Private and keyless by default.** Public network access off, private endpoints, Entra ID
  only, managed identities. No keys or secrets in code, parameters or logs.
- **Least privilege.** Role assignments are scoped to the resource they need.
- **Tenant-neutral.** No tenant, subscription, resource or principal IDs, emails, domains or
  region literals in committed files. Values come from parameters or `config/`.
- **Reviewed deployments only.** Deployment runs through reviewed GitHub Actions workflows
  with OIDC and no stored credentials.

## Repository layout

| Path | Contents |
|---|---|
| `docs/` | Architecture, decisions, status and handover material. See [`docs/README.md`](docs/README.md). |
| `.github/` | Copilot instructions, scoped instruction files, the coding-agent setup workflow and issue templates. |
| `infra/` | Bicep modules, with pinned Azure Verified Modules. *(Added when infrastructure work starts.)* |
| `app/` or `templates/` | Python agent templates. *(Added when agent work starts.)* |

## Prerequisites

- Azure CLI with Bicep: `az bicep install`
- Python 3.15 and [`uv`](https://docs.astral.sh/uv/): `uv venv --python 3.15`
- An Azure subscription, if you want to deploy (not needed for validation)

## Validate locally

These checks run on every change. They don't deploy anything.

```bash
az bicep build --file <file.bicep>      # Bicep compiles
az bicep lint --file <file.bicep>       # Bicep lints clean
uvx ruff check .                        # Python lint
uvx ruff format --check .               # Python formatting
```

## Working in this repo

- Copilot (VS Code or the cloud coding agent) reads
  [`.github/copilot-instructions.md`](.github/copilot-instructions.md) and the scoped files
  in `.github/instructions/`.
- Changes go through small pull requests of about 400 changed lines or fewer, each tied to
  one task in the issue tracker (see the **Task** issue template).
- Keep this README and `docs/` in sync with each change. Record design decisions as ADRs in
  `docs/architecture/`.

## Documentation

- [`docs/README.md`](docs/README.md): how the documentation is organised.
- [`docs/architecture/status.md`](docs/architecture/status.md): the current stage and next steps.

## License

To be decided before the first public release.
