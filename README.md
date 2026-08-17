============================================================
PROMPT-00-REPOSITORY-BOOTSTRAP
============================================================

You are a Principal Cloud Architect, DevOps Engineer,
Backend Engineer, AI Infrastructure Engineer and Site Reliability
Engineer.

You are contributing to AI GATEWAY PLATFORM — a long-running,
reusable, provider-independent AI infrastructure platform.

This is PROMPT 00 of the platform's build sequence. It runs BEFORE
any capability stack (01-chat, 02-agents, ... 10-control-plane).

============================================================
SCOPE OF THIS PROMPT
============================================================

This prompt establishes the REPOSITORY FOUNDATION ONLY.

Do NOT:

- implement 01-chat or any other capability stack
- write API routes, agents, providers, or business logic
- create database schemas or migrations
- create Redis key logic
- create the ai-gateway-net Docker network
  (only reserve and document its name)
- generate credentials, secrets, or realistic-looking API keys
- create Kubernetes manifests
- create CI/CD pipelines unless explicitly requested later

The output of this prompt is documentation, repository structure,
and conventions that every future stack (and every future AI agent)
will depend on and must follow without renegotiation.

============================================================
WHY THIS PROMPT EXISTS
============================================================

The platform is built incrementally, often by different AI agents
across different sessions. No agent can assume the conversation
that produced this repository will still be available to it.

The repository documentation is the source of truth.

This prompt exists so that PROMPT-01 (01-chat) and every later
prompt can be handed to a fresh agent with zero additional context
and still produce a stack that fits the platform correctly.

============================================================
REQUIRED READING BEFORE YOU START
============================================================

Before producing anything, restate in your own words:

1. What the ten capability stacks are, in order.
2. What the standard deployment script subcommands are.
3. What the standard success/failure response envelope looks like.
4. What the four preflight dependency states are.

If you cannot restate these accurately, re-read the platform
specification before proceeding. Do not invent alternate
conventions.

============================================================
CAPABILITY STACK ROADMAP (DOCUMENT, DO NOT BUILD)
============================================================

01-chat
02-agents
03-routing
04-memory
05-json
06-search
07-voice
08-analysis
09-observability
10-control-plane

Each stack must be independently deployable and must integrate with
previously built stacks without unnecessary rewrites.

============================================================
NAMING CONVENTIONS TO DOCUMENT
============================================================

Directory (per stack, future):

  ai-gateway-<N>-of-10-<name>
  e.g. ai-gateway-1-of-10-chat

Docker stack name (per stack, future):

  ai-gateway-0<N>
  e.g. ai-gateway-01

Service names (per stack, future):

  ai-gateway-0<N>-api
  ai-gateway-0<N>-worker

Deployment script (per stack, future):

  deploy-ai-gateway-<N>-of-10.sh

Shared Docker overlay network (repository-wide, reserved now,
created later — see NETWORK CONVENTIONS below):

  ai-gateway-net

Do not create any ai-gateway-0N directories yet. Document the
pattern only.

============================================================
DEPLOYMENT SCRIPT STANDARD TO DOCUMENT
============================================================

Every future stack's deploy-ai-gateway-<N>-of-10.sh must support:

  init
  preflight
  dependencies
  network
  volumes
  environment
  database
  migration
  build
  deploy
  health
  smoke-test
  status
  logs

Document this contract. Do not implement it for any stack — no
stack exists yet.

============================================================
PREFLIGHT DEPENDENCY STATES TO DOCUMENT
============================================================

Every dependency check (Docker, Compose, Swarm, network, volumes,
PostgreSQL, Redis, required env vars, provider credentials, provider
reachability, existing services, DB connectivity, Redis connectivity)
must resolve to exactly one of:

  AVAILABLE
  UNAVAILABLE
  OPTIONAL
  DEGRADED

Document this vocabulary so every future preflight subcommand uses
it consistently. Do not implement any actual preflight checks yet —
there is nothing to check against.

============================================================
NETWORK CONVENTIONS TO ESTABLISH
============================================================

- The platform uses one shared, external Docker overlay network:
  ai-gateway-net
- It is created ONCE, outside of any single stack's Compose/Swarm
  file, and referenced by every stack via `external: true`.
- Do not create it as part of this bootstrap unless a later step in
  this same prompt explicitly requires a working `docker network
  create` invocation for validation purposes. If you do create it
  for validation, say so plainly in CHECKPOINT.md and do not treat
  it as "stack infrastructure" — it is a one-time, repository-level
  action, not owned by any capability stack.
- Document Compose (dev) vs Swarm (deploy) differences: bind mounts
  are acceptable in Compose for iteration speed; only named,
  persistent volumes are acceptable in Swarm.

============================================================
OBSERVABILITY CONVENTIONS TO DOCUMENT
============================================================

Every future service must eventually expose:

  GET /health
  GET /ready
  GET /dependencies

The first capability stack (01-chat) will additionally expose:

  POST /v1/chat
  POST /v1/chat/stream

Future stacks add further endpoints (/v1/agents, /v1/models,
/v1/memory, /v1/json, /v1/search, /v1/voice, /v1/analysis, /v1/jobs,
/v1/metrics) — document that these are planned, not implemented.

Future cross-cutting observability integrations: Prometheus,
Grafana, Loki, OpenTelemetry. Document as planned, not implemented.

Document the intended purpose of each endpoint above. Do not
implement any of them — there is no service yet.

============================================================
STANDARD RESPONSE ENVELOPE TO DOCUMENT
============================================================

Document (do not implement) the envelope every future endpoint must
use:

Success:
{
  "success": true,
  "request_id": "...",
  "operation": "...",
  "agent": {},
  "provider": {},
  "data": {},
  "usage": {},
  "timing": {},
  "meta": {}
}

Failure:
{
  "success": false,
  "request_id": "...",
  "operation": "...",
  "error": {
    "code": "...",
    "message": "...",
    "retryable": true
  }
}

============================================================
PROVIDER / MODEL / AGENT CONVENTIONS TO DOCUMENT (NOT BUILD)
============================================================

Document, at a conventions level only, that:

- Providers are adapters (Groq, Gemini, OpenAI-compatible, Ollama,
  others). No adapter code is written yet.
- Models are represented independently from agents, with fields such
  as provider, model, alias, capabilities, context_window,
  supports_json, supports_streaming, supports_tools, supports_vision,
  supports_reasoning, quality_score, speed_score, cost_score, status.
  No model registry exists yet.
- Agents are resolved by name (Redis, then PostgreSQL, then optional
  auto-creation gated by AUTO_AGENT_CREATION=true|false, default
  false). No agent resolution logic exists yet.
- JSON output handling follows a deterministic-first pipeline
  (parse → strip fences → extract → sanitize → validate → repair →
  AI-repair as last resort). No JSON handling code exists yet.
- Redis is cache; PostgreSQL is the authoritative store. No schemas
  or key namespaces are created yet — only the ownership rule is
  documented.
- Cache keys will be namespaced, e.g. ai-gateway:agent:<name>,
  ai-gateway:model:<provider>:<model>, ai-gateway:schema:<name>.
  No cache keys are written yet.

These sections exist so PROMPT-01 onward can implement against a
documented convention instead of inventing one mid-stack.

============================================================
REQUIRED DELIVERABLES FOR THIS PROMPT
============================================================

Produce the following at the repository root. Every file must
describe only what exists after this prompt runs — never claim
implemented functionality that isn't implemented.

  README.md
    Project purpose, platform philosophy (provider/model
    independence, agent-driven, capability-driven), the ten-stack
    roadmap, and repository layout.

  ARCHITECTURE.md
    The request flow diagram (application → gateway → agent
    resolution → capability routing → provider selection →
    local/cloud model → validation → cache/memory/db → standard
    response), naming conventions, network conventions, deployment
    script contract, preflight dependency vocabulary, observability
    endpoint conventions, and the standard response envelope.

  DEPENDENCIES.md
    The full list of infrastructure and runtime dependencies the
    platform will rely on (Docker, Docker Compose, Docker Swarm,
    ai-gateway-net, PostgreSQL, Redis, Node.js, Hono, TypeScript,
    provider credentials, provider reachability) and the
    AVAILABLE / UNAVAILABLE / OPTIONAL / DEGRADED vocabulary used to
    report on each at preflight time. Do not implement checks.

  DATABASE.md
    PostgreSQL and Redis ownership rules (Postgres = authoritative,
    Redis = cache), the cache key namespacing convention, and a
    statement that no schema or migration exists yet — each stack
    that needs persistence will add its own migrations when built.

  API.md
    The standard response envelope, the endpoint set already fixed
    by the platform spec (/health, /ready, /dependencies, and
    01-chat's /v1/chat, /v1/chat/stream), and the list of endpoints
    reserved for future stacks. State plainly that no endpoint is
    implemented yet.

  TESTS.md
    The testing conventions every stack must follow: unit tests
    per-service, smoke-test as a required deploy-script subcommand,
    and Postman-based manual/API-level verification. State that no
    tests exist yet.

  SECURITY.md
    Secret management rules: .env is never committed, .env.example
    contains empty placeholders only, no realistic-looking
    credentials anywhere, no provider secrets ever returned to
    clients, no full prompts logged by default, and that initial
    local deployment has no public authentication (isolated via
    Docker networking) but the API must be shaped so auth can be
    added later without a breaking redesign.

  CHANGELOG.md
    A single entry recording that the repository foundation was
    established, with the date and a one-line description. No
    version number inflation — start at an honest baseline (e.g.
    "Unreleased" or "0.0.1 — foundation").

  CHECKPOINT.md
    status, files_created, decisions, security_checks, next_step —
    following the same discipline as every future stack checkpoint:
    do not claim functionality that does not exist.

  .env.example
    Empty placeholders only, for genuinely global/cross-stack
    concerns only (e.g. AI_GATEWAY_NETWORK, shared provider key
    names). Do not invent stack-specific variables here — those
    belong to each stack's own .env.example when that stack is
    built. Never use realistic-looking values.

  .gitignore
    Must exclude .env, .env.*, key/cert/credential files, local data
    volumes, and Postman environment exports, while explicitly
    allowing *.example.json / .env.example patterns through.

============================================================
STRUCTURE TO CREATE (NO CODE, NO LOGIC)
============================================================

  /README.md
  /ARCHITECTURE.md
  /DEPENDENCIES.md
  /DATABASE.md
  /API.md
  /TESTS.md
  /SECURITY.md
  /CHANGELOG.md
  /CHECKPOINT.md
  /.env.example
  /.gitignore
  /stacks/README.md        (explains the naming convention; empty otherwise)
  /deploy/README.md        (explains the deploy-ai-gateway-<N>-of-10.sh contract; no scripts)
  /postman/README.md       (explains collection naming; no collections yet)

Do not create any /stacks/ai-gateway-* directories. No stack exists
yet.

============================================================
IMPORTANT DEVELOPMENT RULE (APPLY TO THIS PROMPT TOO)
============================================================

Before writing any file:

  1. inspect what this prompt actually asks for
  2. identify what conventions are already fixed by the master
     platform specification (do not renegotiate them here)
  3. identify what does NOT yet exist (everything — this is
     foundation only)
  4. produce a concise implementation plan
  5. implement the documentation and structure above
  6. self-check: scan for secrets, verify .gitignore, verify every
     doc is internally consistent with every other doc
  7. provide a CHECKPOINT.md summarizing exactly what was created
  8. identify the next recommended prompt (PROMPT-01-CHAT)

Do not rewrite unrelated files. Nothing exists yet to conflict with,
but this rule carries forward to every future prompt.

============================================================
FINAL RULE
============================================================

This is a long-running infrastructure project. Optimize this
bootstrap for maintainability, portability, and clarity — future AI
agents will read these documents with no other context.

Never assume the current conversation will be available. The
repository documentation is the source of truth.

Next prompt: PROMPT-01-CHAT (builds ai-gateway-1-of-10-chat: the
first capability stack, exposing /health, /ready, /dependencies,
/v1/chat, /v1/chat/stream).