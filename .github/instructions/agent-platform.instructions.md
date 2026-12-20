---
applyTo: "infra/**,samples/**,scripts/**,docs/architecture/**"
description: "Reference practices for platforms that host, connect and govern AI agents, mapped to this accelerator's Azure design"
---
# Agent platform practices

Use this when designing or building anything that hosts, connects, observes or evaluates
agents. Each section gives the practice, then how it maps to this accelerator. Don't cite
this file in `README.md` or `docs/`; apply it.

## 1. Choose the simplest agentic pattern

- Start with one model call plus retrieval and good tools. Add a workflow (fixed code path)
  or an agent (model-directed loop) only when evaluation shows the simpler option fails.
- Workflow patterns, from simplest: prompt chaining with programmatic gates between steps,
  routing to specialised prompts or cheaper models, parallel sectioning or voting,
  orchestrator-workers, evaluator-optimizer loops.
- Use frameworks, but understand what they send to the model. Hidden prompts and abstractions
  are a common source of errors.
- Multi-agent systems cost far more tokens (an order of magnitude more than a single chat).
  Use them only for broad, parallelisable, high-value tasks, never for tightly coupled work.

**Here:** sample agents start as a single agent with tools; multi-agent samples are optional
and must state why they need it.

## 2. Separate session, harness and sandbox

- Treat three parts as independent, replaceable components:
  - **Session**: an append-only, durable log of everything that happened. It lives outside
    the model's context window and outside the runtime.
  - **Harness**: the loop that calls the model and routes tool calls. Stateless; if it crashes,
    a new one resumes from the session log.
  - **Sandbox**: where generated code runs and files change. Disposable ("cattle, not pets");
    provisioned from a standard recipe and replaced on failure.
- Tools, sandboxes and the harness talk through narrow interfaces, so each can move to a
  different network or service without changing the others.

**Here:** conversation and session state go to Cosmos DB (or the Foundry project's thread
store), artifacts to Storage, never local disk. Container Apps and hosted agents must survive
restart and scale-in. Untrusted generated code runs in a disposable sandbox (hosted agent
microVM or Container Apps dynamic sessions), not in the app container.

## 3. Keep credentials unreachable from generated code

- Code that the model writes or runs must never be able to read a token. Put credentials in a
  vault or proxy outside the sandbox, and let the proxy inject them per call.
- Bundle auth with the resource at provisioning time where possible (for example, the
  sandbox is set up with access the agent never sees).
- Narrow token scope is not enough on its own; the structural fix is unreachability.
- Only allow-listed destinations are reachable, and every allowed destination is a possible
  exfiltration path. Keep the list minimal; credentials valid for an allowed domain must not
  let the agent trigger further requests.
- Hostname-based allow-lists without TLS inspection can be bypassed (for example, domain
  fronting). Use inspection or private endpoints where the threat model needs it.

**Here:** APIM injects model credentials with its managed identity; agents call APIM with
their own Entra identity, never a key. Tools behind MCP servers resolve secrets server-side
from Key Vault. Firewall egress is default-deny with explicit FQDN rules; private endpoints
are preferred over internet egress.

## 4. Isolate by trust level

- Pick isolation by threat model: process sandbox < container < gVisor-style userspace kernel
  < microVM. Multi-tenant or untrusted content needs the stronger end.
- Hardened containers: non-root, read-only root filesystem, no added capabilities, resource
  limits, writable temp only, no mounted host secrets.
- One sandbox per session; never share writable state, caches or memory between tenants.
  Shared runtimes need separate working directories, config and session storage per tenant.
- Treat every repository, document, web page and tool result as untrusted input that can
  carry prompt injection. Such content can't change permissions, configuration or endpoints.

**Here:** Lane A isolates teams by identity, project and data scope; Lane B adds network and
resource isolation. Container Apps run non-root with read-only filesystems where possible.
Per-team data partitions (Cosmos containers, search indexes, storage containers) are mandatory.

## 5. Design tools for agents

- Few, purpose-built tools that match how a person would split the task (for example
  `get_customer_context` instead of three low-level list calls).
- Clear names (namespaced by service), unambiguous parameters with strict schemas, and
  descriptions that state formats, relationships and examples. Description quality drives
  accuracy more than almost anything else.
- Return high-signal, human-readable fields; resolve opaque IDs to names. Offer a concise and
  a detailed response mode where useful.
- Paginate, filter or truncate large responses with sensible defaults, and say how to get
  more. Errors should tell the agent how to correct the call.
- With many tools, load the common ones up front and discover the rest on demand. Pin tool
  definitions for a session so schemas don't change mid-conversation.
- For data-heavy work, process bulk results in an execution environment and return only the
  relevant subset to the model.

**Here:** MCP servers are published centrally at the gateway with versioned definitions and
request limits; tool servers return compact payloads. Validate tokens for the intended
audience at the gateway; don't pass caller tokens through to downstream services.

## 6. Engineer the context, not just the prompt

- Context is a finite attention budget: aim for the smallest set of high-signal tokens.
- System prompts at the right altitude: concrete heuristics, not brittle if-else rules and
  not vague goals. Organise into clear sections. Start minimal; add instructions and examples
  only for observed failures.
- Retrieve just in time: keep lightweight references (IDs, paths, queries) and fetch details
  when needed, rather than preloading whole documents or histories.
- For long tasks: compaction that keeps decisions, open issues and next steps; clearing of
  stale tool results; structured notes or memory written outside the context; sub-agents that
  return condensed summaries.
- Keep full history recoverable in the session store even when the context is trimmed.

**Here:** sample agents use AI Search or tools for retrieval on demand, store memory and
notes in the team's data stores, and keep complete history in the session store.

## 7. Plan long-running work explicitly

- Split work into small, verifiable increments. One feature or step per iteration.
- Keep a machine-readable task list with pass/fail status, a short progress log and an init
  script, so a fresh session can get its bearings quickly.
- End each increment in a clean, working state with a descriptive commit or checkpoint.
- Verify end to end as a user would (for example, through the real API or UI), not only
  with unit tests, before marking anything done.
- Revisit harness workarounds when models improve; they go stale.

**Here:** also applies to how this repo is built: small PRs, each with an explicit check
that proves it works.

## 8. Evaluate continuously

- Define success before building: 20–50 realistic tasks drawn from real failures are enough
  to start. Each task has clear success criteria and a reference solution.
- Grade the outcome (the end state in the environment), not just the transcript.
- Prefer deterministic checks; use model-based graders with explicit rubrics, calibrated
  against human judgement; use human review for calibration and edge cases.
- Run every trial in a clean, isolated environment (fresh data, files and caches) so trials
  can't influence each other.
- Run multiple trials. Report both "succeeds at least once in k tries" (capability) and
  "succeeds every time in k tries" (reliability).
- Keep capability suites (hard, improving) separate from regression suites (should stay
  near 100%). Read failing transcripts, not just scores.
- Track latency, tokens, cost per task and error rate on the same task bank.

**Here:** samples ship an evaluation dataset and runner that teams can plug into any CI.
Evaluation environments use disposable resources or isolated data partitions.

## 9. Observe the whole path

- Trace each request across caller, gateway, agent, model calls and tool calls with one
  correlation ID. Record model, tokens, latency, errors, cost and tool names.
- Don't capture prompts, responses or tool payloads by default; enable content capture only
  temporarily and with approval.
- Keep both the gateway's request ID and the model provider's request ID for support cases.
- Watch agent-specific signals: tool error rates, loops, retries, context size and session
  failures.

**Here:** OpenTelemetry to Application Insights from APIM, agents and tool servers; Log
Analytics behind AMPLS; content logging off by default.

## 10. Deploy and operate safely

- Agents run for minutes or hours; deploy new versions side by side and shift new sessions
  gradually. Let in-flight sessions finish or resume.
- Make long steps resumable from checkpoints instead of restarting from scratch.
- Require human approval, enforced outside the model, for consequential actions: writes to
  systems of record, deletions, payments and external communication.
- Budget and rate-limit per team and per agent at the gateway, and alert on anomalies.

**Here:** Container Apps revisions with traffic splitting; hosted agent versions; APIM token
limits per caller; approval steps implemented in the app or workflow, not in the prompt.
