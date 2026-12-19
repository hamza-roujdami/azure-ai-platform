# Status

Recorded per the rules in `docs/README.md`. Update this file when the stage changes.

## Current stage

**Early design.** The repository has its foundation: documentation rules, Copilot instructions,
scoped instructions, the coding-agent setup workflow and the task issue template.

## Approval scope

Discussion and documentation only. No infrastructure or application code has been approved
for build, and nothing has been deployed.

## Checks

- Copilot setup workflow runs on Python 3.15 with `uv`. *Not yet verified by a GitHub Actions
  run; verify on the first run after the change is pushed.*
- Azure MCP server pinned to `@azure/mcp@4.0.0-beta.14`, the only published version. Re-check
  for a stable release before each release.
- No Bicep or Python code yet, so no build or lint results to record.

## Blockers

None.

## Next action

Agree the high-level design: landing zone scope, the AI gateway pattern, and which Foundry
capabilities the first agent template uses. Then write the HLD in `docs/architecture/`.
