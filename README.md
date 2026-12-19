# Azure AI Platform Launchpad

> [!IMPORTANT]
> This is a community project, not an official Microsoft product, and it isn't supported by
> Microsoft. It's provided as is, without warranty. Review and test it before you use it in your
> own environment.

AI teams want to move from idea to working agent in days, not months. Security, platform and
finance teams need every model call governed, every network path private and every cost
attributable. Azure AI Platform Launchpad gives organisations both: a deployable reference
for an enterprise-ready AI platform on Azure, with one-click environments for AI teams.

The platform team deploys a private, governed foundation and one central AI gateway. AI teams
then request an environment, either a shared sandbox to prototype in minutes or a dedicated
project for production-bound work, and build apps and agents with Microsoft Foundry, without
handling keys, networks or infrastructure.

## What it covers

| Area | What it provides | Main Azure services |
|---|---|---|
| **Platform foundation** | Hub-and-spoke network, firewall egress, private DNS, VPN access, shared monitoring, container registry and CI runners | Virtual Network, Azure Firewall, VPN Gateway, DNS Private Resolver, Private DNS, Log Analytics, Container Registry |
| **AI gateway** | One governed front door for models, APIs and MCP servers: identity, token limits, content safety and usage per team | API Management, Microsoft Foundry (models), Azure AI Content Safety, Application Insights |
| **AI apps: shared sandbox** | A Foundry project per team in a shared environment, with scoped data access and time-limited access | Microsoft Foundry, Container Apps, Cosmos DB, Azure AI Search, Storage, Entra ID access packages |
| **AI apps: dedicated project** | A full, isolated environment per project, with its own network, data and compute | Microsoft Foundry, Container Apps, Cosmos DB, Azure AI Search, Storage, App Configuration, Key Vault |
| **Vending** | Request, approve, provision, onboard and expire environments, callable from any pipeline or the command line | Deployment stacks, Entra ID, API Management workspaces |
| **Toolchain integration** | Plug in your own CI/CD (GitHub, Azure DevOps or other): a keyless deploy identity per environment and a private network path for your build agents. The toolchain itself isn't part of the accelerator. | Managed identities with workload identity federation, Container Registry |

## Design principles

- **Private and keyless by default.** Public network access off, private endpoints, Entra ID
  only, managed identities. No keys or secrets in code, parameters or logs.
- **One gateway for models.** Apps and agents reach models through the AI gateway, so limits,
  safety and usage apply consistently.
- **Least privilege.** Role assignments are scoped to the resource they need. Developers deploy
  app and agent code, never infrastructure.
- **Tenant-neutral.** No tenant, subscription, resource or principal IDs, emails, domains or
  region literals in committed files. Values come from parameters or `config/`.
- **Reviewed deployments only.** Deployment runs through reviewed workflows with OIDC and no
  stored credentials.

## Architecture

[![Azure AI Platform Launchpad target solution design](docs/architecture/target-solution-design.png)](docs/architecture/target-solution-design.png)

The reference uses three subscriptions: **platform** (shared foundation), **AI gateway**
(models, APIs and MCP) and **AI apps** (the shared sandbox and dedicated projects). The
vending workflow on the right turns an approved request into a ready environment.

## Repository layout

| Path | Contents |
|---|---|
| `docs/` | Architecture, decisions and handover material. See [`docs/README.md`](docs/README.md). |
| `.github/` | Workflows and issue templates. |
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

## Documentation

- [`docs/README.md`](docs/README.md): how the documentation is organised.

## License

To be decided before the first public release.
