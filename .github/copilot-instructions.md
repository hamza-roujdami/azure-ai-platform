# Copilot instructions

This repo is an open accelerator that deploys a private, governed AI platform on Azure
and gives AI teams self-service environments to build apps and agents. Read `README.md`
and `docs/` before changing anything. If a request conflicts with these rules or with an
accepted decision in `docs/`, stop and say so instead of improvising.

## Rules

- **Tenant-neutral.** Never commit tenant, subscription, resource or principal IDs, emails,
  domain names or region literals. Values come from parameters or `config/`; commit only
  schemas and `*.example.json` files.
- **Private and keyless by default.** Public network access disabled, private endpoints,
  Entra ID auth only (local auth off), managed identities. No keys or secrets in code,
  parameters, outputs or logs.
- **Least privilege.** Scope role assignments to the resource. Don't weaken network rules,
  RBAC or gateway policies to make something work; report the blocker.
- **Verify, don't recall.** Check resource types, API versions, properties, SKUs, role names
  and regional availability with Microsoft Learn and the Bicep schema tools before use.
  Foundry roles are Foundry User, Foundry Project Manager, Foundry Account Owner, Foundry Owner.
- **Check UAE North first.** Before proposing any service, SKU, model or feature, confirm it is
  available in UAE North (`uaenorth`) and whether it is GA or preview there. If it isn't, say so
  and offer the nearest alternative. Keep this check in agent work only: committed code stays
  region-neutral, and `README.md` and `docs/` don't mention it.
- **No side effects.** Never deploy, delete or change Azure resources, assign roles or
  register providers. Deployment happens only through reviewed workflows.
- **Small PRs.** One issue per PR, under about 400 changed lines. Keep `README.md` and
  `docs/` in sync with the change; record design decisions as ADRs in `docs/architecture/`.
- `README.md` and `docs/` describe the accelerator only. Copilot setup stays in `.github/`.

## Agent infrastructure

Apply these to every design and module that hosts, connects or governs agents. Don't cite
them in `README.md` or `docs/`; just build to them.
The detailed reference, with Azure mappings, is
`.github/instructions/agent-platform.instructions.md`; read it when planning or designing.

- **Credentials outside the agent.** Agents never hold keys or tokens for models, tools or
  data. A gateway or proxy outside the agent boundary injects credentials, using managed
  identities. Tools that need secrets resolve them server-side.
- **Least privilege per agent.** Each agent or app gets its own identity with only the roles
  it needs on the resources it uses. Network access is default-deny, with egress only to the
  endpoints it needs.
- **Defense in depth.** Layer isolation (sandboxed or VM-isolated compute for untrusted code),
  network controls (private endpoints, firewall allow-lists) and request validation at the
  gateway (authentication, content safety, token and rate limits).
- **Isolate tenants and sessions.** Separate teams by identity, data scope and, where needed,
  network. Don't share writable state or credentials across sessions or teams.
- **Treat content as untrusted.** Tool results, documents and web content can carry prompt
  injection. Never let them grant permissions, change configuration or reach new endpoints.
- **Audit everything at the boundary.** Log model and tool calls at the gateway and egress
  at the firewall, with trace IDs back to the agent and caller.
- **Human approval for consequential actions.** Writes, deletions and external sends that
  matter need an approval step the agent can't bypass.
- **Start simple.** Prefer the simplest pattern that works: a single agent with good tools
  before multi-agent orchestration. Add components only when evaluation shows a need.
- **Tools built for agents.** Few, purpose-built tools with clear names and descriptions,
  concise high-signal responses, and pagination or truncation for large results.
- **Measure before changing.** Pair agent changes with an evaluation dataset and run it
  before and after. Use realistic tasks with deterministic checks where possible, run each
  task in a clean, isolated environment, grade the end state, and repeat trials to measure
  consistency, not one lucky run.
- **Trace without content.** Correlate caller, agent, session, model and tool calls, tokens,
  latency and errors across gateway and app (keep gateway and provider request IDs). Don't
  log prompts, responses or tool payloads by default.
- **State outside the runtime.** Agents persist conversation state, artifacts and memory in
  durable stores, not on local disk, so sessions survive restarts and scale-in.
- **Roll out without breaking sessions.** Run old and new agent revisions side by side and
  shift new sessions gradually; let running sessions finish.
- **Keep context lean.** Retrieve data just in time instead of loading everything, and load
  large tool catalogs on demand.

## Stack

- Bicep with pinned Azure Verified Modules (AVM); deployment stacks per layer; azd for the
  platform team. Microsoft Graph and Entra changes are scripts, not Bicep.
- GitHub Actions with OIDC, no stored credentials.
- Python 3.15 with `uv` and Ruff for scripts and agent templates.

## Validate

- `az bicep build --file <file>` and `az bicep lint --file <file>` must pass for touched Bicep.
- `uvx ruff check .` and `uvx ruff format --check .` must pass for touched Python.
- Say which checks ran and what was not verified (for example, no what-if or deployment).
