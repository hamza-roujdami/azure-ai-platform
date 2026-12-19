---
applyTo: "**/*.bicep,**/*.bicepparam"
description: "Bicep conventions: AVM modules, identity, networking, parameters and validation"
---
# Bicep

- Prefer Azure Verified Modules (`br/public:avm/...`) with a pinned version. Use a raw
  resource only when no suitable module exists, and say why in the module README.
- Look up properties and API versions with the Bicep schema tools or Microsoft Learn; schemas
  change between API versions.
- Every parameter has `@description`. No region, ID, name or CIDR literals in modules; take
  them as parameters. `location` defaults to `resourceGroup().location` or is required.
- Managed identity, local auth disabled, public network access disabled, private endpoint
  with DNS zone group, diagnostic settings to the provided Log Analytics workspace.
- No secrets in outputs. Use `@secure()` for any unavoidable secret parameter.
- Each module folder has `README.md`, `main.bicep` and an example `.bicepparam`.
- Validate with `az bicep build` and `az bicep lint`. `what-if` and `validate` don't prove
  regional capacity or quota.
