# CLAUDE.md

Project-specific conventions for working in the Training Insights codebase.

This file provides guidance to Claude Code when working on this repository. Read it at the start of each session.

## Project overview

Training Insights is an MCP server for Garmin training data with a single-runner Rails web frontend. See `README.md` for the public description, `TECHNICAL_SPEC.md` for architecture details, and `V1_SCOPE.md` for what's in v1 versus what's deferred.

Activity data arrives via an authenticated webhook from the companion `fit-pipeline` project, which parses Garmin FIT files and computes the analytical metrics. Health metrics arrive via a second webhook fed by Garmin CSV exports through n8n. The integration contract is [fit-pipeline's `docs/payload_schema.md`](https://github.com/sgomori/fit-pipeline/blob/main/docs/payload_schema.md), available locally at `../fit-pipeline/docs/payload_schema.md` — that document, not the example in `TECHNICAL_SPEC.md`, is authoritative on payload shape.

## Core architectural principles

When making design decisions, preserve these principles:

- **The MCP server is the primary artifact.** The website is one client among potentially several. External MCP clients (Claude Desktop, etc.) are first-class peers, not afterthoughts.
- **Single-runner by design.** No multi-tenancy. Configuration is per-deployment, not per-user.
- **Opinionated data shaping in MCP tools.** Tools return curated aggregations, not raw data and not verdicts. They encode domain expertise through their choice of fields and computations.
- **No AI in MCP tool execution.** Tools are deterministic. AI happens at the client layer.
- **Garmin FIT via webhook is the only ingestion path in v1.** The Rails app integrates with no third-party fitness API — no OAuth, no platform credentials, no rate limits. Design the data layer to be source-agnostic, but don't build other sources. Source-specific knowledge lives in `app/services/ingestion/` and stops there; nothing under `app/models/` or `app/mcp/` may reference Garmin or FIT.

If a proposed change conflicts with any of these, surface the conflict rather than working around it silently.

## Branching and commit workflow

All work happens on feature branches. Main branch history is maintained via squash and merge — each merged branch becomes one clean commit on main.

**Branch commits:** Commit whenever a logical unit of work is complete. Messages should be clear enough to review but don't need to be perfect. These are ephemeral.

**Squash commits:** When instructed to squash a branch, review the branch commits, synthesize what collectively changed, and write one clean commit message following the style guidelines below. Execute via `git rebase -i` or `git reset` + recommit.

## Commit conventions

Commit messages are written in Rails community style:

- Imperative mood subject line, approximately 50 characters
- Optional body separated by a blank line, used when the change benefits from context
- No prefix conventions (no `feat:`, `fix:`, etc.)
- No AI co-author trailers
- No "Generated with Claude Code" or similar markers
- Style should match what an experienced human developer would write

Good examples:

```
Add activity webhook receiver

Validates the pipeline payload, writes activities idempotently
on source and started_at, and records every delivery attempt
in webhook_logs.
```

```
Fix activity sync timing on initial backfill
```

```
Extract pace progression logic into PaceAnalyzer
```

```
Update MCP server to return shaped race readiness data
```

When in doubt, prefer shorter and more concrete over longer and more explanatory.

## Code style

### Ruby and Rails

- Follow standard Rails conventions
- Use Rails idioms (Active Record, Action Controller, etc.) idiomatically
- Prefer service objects or POROs for complex business logic over fat models or fat controllers
- Use Rails 8 features where appropriate (Solid Queue, Solid Cache, etc.)
- Standard Ruby style: 2-space indent, `snake_case` for methods and variables, `CamelCase` for classes

### Frontend

- Hotwire (Turbo + Stimulus) for all client-side interactivity
- Tailwind CSS for styling, using utility classes directly in templates
- No React, Vue, or any other JS framework
- No bespoke build tooling beyond what comes with modern Rails
- Stimulus controllers should be small and focused

### Database

- Migrations should be backward-compatible where possible
- Avoid destructive changes in single migrations (no rename-and-remove in one step)
- Use indexes appropriately, especially on columns used in MCP tool queries
- PostgreSQL-specific features (JSONB, array columns, etc.) are fine to use
- Computed metrics are nullable by design — the pipeline sends `null` when a required stream is missing, and omits null fields from the payload entirely. Aggregations exclude nils; they never coerce them to zero.

## MCP tool design

When implementing or modifying MCP tools, hold these principles:

- **Medium-grained.** Each tool represents a meaningful analytical unit, not a raw query primitive.
- **Opinionated shaping.** Return rich, structured data with aggregations and comparisons. Don't return raw activity lists from analytical tools.
- **Self-contained context.** Include enough information in the response that the AI client can reason without needing follow-up tool calls for basic context.
- **Surface notable signals.** Don't make the AI client compute basic insights; surface them in the response.
- **No AI calls inside tool execution.** Tools are deterministic Ruby code that reads from the database and returns structured data.

Test for a well-designed tool: could a different reasonable question be answered from this tool's output? If yes, the abstraction is right.

## Privacy

Some data is captured but never exposed:

- **GPS coordinates and route data: not stored at all.** The pipeline strips GPS before delivery and the schema has no column to hold it. Never add one — not for a feature, not defensively, not "just in case". The absence of the column is the guarantee; a nullable GPS column would make the promise procedural instead of structural.
- Heart rate data: may be included in MCP responses (it's analytically useful) but should not be displayed in raw form on the website

When in doubt about exposing a field, err toward not exposing.

## Testing

- RSpec for tests, FactoryBot for fixtures
- Test coverage focused on:
  - MCP tool implementations (they're the central engineering work)
  - Ingestion logic (webhook handling, payload validation, idempotency)
  - Data model invariants
  - Background job behavior
- View and integration tests where reasonable but not exhaustive

## Dependency updates

Dependabot opens PRs weekly, grouped by `.github/dependabot.yml`. CI runs the
full suite on every one, so the test result rather than the changelog is the
default gate.

| Tier | What | Handling |
|---|---|---|
| `dev-and-test` group | RSpec, RuboCop, Brakeman, bundler-audit, FactoryBot, Faker | Merge on green |
| `runtime` group | Production gems carrying no recorded decision | Confirm the lockfile diff matches the title, then merge on green |
| Individual PRs | `rails`, `pg`, `puma`, `solid_queue`, `mcp`, `anthropic` | Read the changelog against this file before merging |
| Any Gemfile edit | A PR changing a version constraint, not just the lock | A ceiling is being widened — that is a decision, not an upgrade |

Grouping applies to version updates only, so a security advisory still arrives
as its own PR.

Two gems carry deliberate ceilings:

- `mcp` at `~> 1.14.0`. Every widening is confirmed by diffing `initialize`,
  `tools/list` and `tools/call` over the mounted endpoint against the version
  being left behind. The check is manual because no test covers that wire: the
  connector reaches the tools over the public `/mcp` URL. Run it under a
  scratch `BUNDLE_GEMFILE` carrying only the gem bump, so the gem is the sole
  variable. 1.4.0 came back byte-identical to 1.2.0, as 1.2.0 had to 1.1.0.
  1.8.2 matched 1.4.0 on `tools/list` and every tool call, but `initialize`
  now advertises tools, prompts and resources as `{}` rather than
  `{"listChanged": true}` — a correction, since a stateless server cannot send
  list-changed notifications. Its other differences are spec-conformant error
  handling that normal client traffic never reaches: `completion/complete`
  returns -32601 instead of -32603, `id: null` is rejected as an invalid
  request, and an error with an unreadable request id omits `"id": null`.
  1.10.0 came back byte-identical to 1.8.2 on `initialize` under every
  protocol version, on `tools/list`, every tool call, and the error paths.
  1.12.0 matched 1.10.0 on all of those, on `Mcp-Name` headers that match
  and mismatch the tool called, and on a call carrying a progress token.
  Two error paths changed: an integer id wider than 128 bits is refused with
  400 rather than echoed, and `resources/read` without a `uri` returns
  invalid params rather than empty contents. 1.13.1 matched 1.12.0 on all
  of those, on every protocol version, and on tool calls whose `arguments`
  are absent or null. Only `tools/list` with `cursor: false` changed: it is
  refused as invalid params rather than answered with the full list. No
  client sends a cursor the server did not issue. 1.14.0 matched 1.13.1 on
  all of those. Only a 2026-07-28 request carrying an `Mcp-Session-Id`
  changed: the header is ignored and the request served, rather than refused
  with 400, since a stateless server has no session for it to name. The new
  tasks extension is off unless configured.
- `anthropic` at `~> 2.22.0`, so a change to refusal or fallback behaviour on
  the visitor-facing path arrives as a reviewable PR. Read the gem diff on the
  beta messages resource and the stop-reason and fallback models; the rest of
  the SDK is surface this app never calls. The move to 2.x changed no app code:
  `Ai::Client` builds its requests as hashes, which none of the SDK's breaking
  changes touch, and its request bodies came back byte-identical across every
  stop reason, refusal, `pause_turn` continuation and rate-limit case. On the
  wire, `anthropic-version` is now 2026-10-21, the key travels as
  `Authorization: Bearer`, the `?beta=true` query is gone, and the client
  timeout is honoured — 1.67.0 silently replaced it with 600s on
  `beta.messages.create`. 2.8.0 left the beta messages resource and the
  fallback models unchanged and sends byte-identical request bodies. Its new
  status- and code-specific error classes all descend from `RateLimitError`
  or `InternalServerError`, so `RegenerateContentJob` retries the same
  failures it did. 2.10.0 changed how hashes in undiscriminated unions are
  serialised, which is the shape `Ai::Client` sends, yet its request bodies
  came back byte-identical to 2.8.0. Its new 402 class is not retried, as no
  402 was before. 2.14.0 left the beta messages resource, the stop-reason and
  fallback models and `errors.rb` unchanged, and its request bodies came back
  byte-identical to 2.10.0 across every stop reason, `pause_turn`, 429, 529,
  500 and 402. Its new image-dimensions error is a 400, so nothing new is
  retried. It brought `standardwebhooks` 1.4.1, used only by the SDK's
  webhook verification, which this app never calls.
  2.20.0 adds a `cryptanalysis` category to the refusal stop details and the
  fallback triggers; `Ai::Client` raises `Refused` on it as on any other
  category. Its request bodies came back byte-identical to 2.14.0 across
  every stop reason, `pause_turn`, 429, 529, 500, 402 and 400. A 503 with
  `storage_not_ready` now raises `StorageNotReadyError`, which descends from
  `InternalServerError`, so it is retried as before. Streaming stopped
  substituting 600s for an unset timeout; the app does not stream.
  2.22.0 changed only documentation in the refusal stop details, and its
  request bodies came back byte-identical to 2.20.0 across every stop reason,
  `pause_turn`, 429, 529, 500, 503, 402, 401, 404 and 400. A 400 with
  `mcp_server_name_invalid` now raises its own class, which descends from
  `BadRequestError`, so it is not retried, as before.

Mechanics that repay the keystrokes:

- Judge a branch by `git diff $(git merge-base main <branch>)..<branch>`. A
  tip-to-tip diff against main renders every commit the branch lacks as a
  reversion, which reads as catastrophic and is not.
- Read the lockfile diff, not the PR title. A bump titled for one gem routinely
  moves several.
- Run `bundle exec bundler-audit update` before trusting a local audit. CI
  clones the advisory database fresh; a stale local copy reports clean against
  advisories CI can already see.
- Check for an open Dependabot PR before bumping a gem by hand, or the manual
  commit and the PR duplicate each other.

## Resolved implementation decisions

`TECHNICAL_SPEC.md` left several decisions open. These are now settled — don't re-litigate them without a reason:

| Decision | Choice |
|---|---|
| MCP transport | Streamable HTTP, mounted **stateless**. The HTTP/SSE transport named in the original spec is deprecated. Stateless mode avoids the official SDK's in-memory session state, which would otherwise force a single process. |
| MCP implementation | The official `mcp` Ruby gem, not hand-rolled |
| Background jobs | Solid Queue, embedded in Puma via the plugin, in **async** mode. Fork mode ran a supervisor, dispatcher, worker and scheduler as separate processes, which cost more than a 512MB instance had to give. Async runs them as threads in the web process. The `processes` key in `config/queue.yml` is ignored as a result — scale with threads. |
| ActivityStream storage | PostgreSQL array columns, one row per activity — not timestamped rows. No tool queries *into* a stream; they aggregate whole streams. Laps are a separate normalised table and are not covered by this: `describe_run` reads them. |
| Website chat turns | Independent. Each question goes to the API on its own, with no history, which is what makes an answer cacheable on the question text. The transcript on the page is visual only. A follow-up that depends on an earlier question cannot resolve, and the prompt tells the model to say so. |
| Chat answer cache key | Data version plus the runner's calendar day plus the normalised question. The day is in the key because the prompt states today's date and the cacheable questions are relative to it; an answer that outlived its day would describe an earlier one as current. The version is captured when the question is asked and travels with the job, so an answer computed before a mid-turn ingestion is filed under the corpus it saw. Decided 2026-09-06. |
| Cache warming | The standing summary regenerates on ingestion, because it is on every page load. Individual answers cache lazily on first ask — most run-days have no visitor, so warming them eagerly would spend a model call per suggested question per run to save one visitor a wait. |
| Activity idempotency key | `[source, started_at]`. The payload carries no stable source ID and `file` can be reused. |
| Deployment | Render — Starter web service plus Basic-1gb managed PostgreSQL. Fly.io was the original preference; its managed Postgres now starts at $38/mo, roughly double the alternative. |
| Website chat → tools | The Anthropic MCP connector pointed at the public `/mcp` URL. Note this means chat cannot run against localhost without a tunnel. |

## Open decisions

Deliberately unresolved. Surface them rather than choosing silently.

| Decision | State |
|---|---|
| Activity type scoping | Every aggregating tool counts all activity types; only `get_activities` filters on one. Invisible on a running-only corpus and silently wrong the first time a ride or a swim is ingested — it will enter volume, load and zone aggregates, `get_personal_records` will offer a 10km ride as a 10k record, and `get_race_projections` will project from it. `describe_run` is unaffected: it describes one named activity and reports the type it found. Decide before the first non-run arrives. |
| MCP Resources and Prompts | Both capabilities are advertised and unused. A Resource carrying the methodology behind the metrics, and Prompts for the common questions, would strengthen the demo. Neither is in `V1_SCOPE.md`, so both need a scope decision rather than a quiet addition. |
| `races:sync` on deploy | Not wired into `bin/render-build.sh`, deliberately. Revisit once the race calendar stabilises. |

Two gaps in the source data shape what the tools can currently return. Both
degrade explicitly, and neither is a statement about the runner:

- `pace_zone_distribution` and `rtss_score` are null until the pipeline
  environment carries `THRESHOLD_PACE` and `PACE_ZONE_*`. Until then
  `get_pace_progression`'s intensity mode returns an unavailable block.
- No health metrics exist until the n8n workflow lands, so `suggest_next_run`'s
  recovery block names the metric types it is missing.

## Working with this codebase

- Before adding a feature, check `V1_SCOPE.md` to confirm it's in scope. If it's explicitly out of scope, flag rather than build.
- When in doubt about a design decision, check `TECHNICAL_SPEC.md`. If the spec doesn't address it, surface the decision rather than choosing silently.
- Prefer clarity over cleverness. This is a portfolio project that will be read by hiring managers.
- The codebase should look like work an experienced senior engineer is proud of.

## What not to add

These conventions should be enforced when generating code:

- No AI co-author trailers in commits
- No "Generated with Claude Code" comments in code
- No emoji in code, comments, or commit messages unless specifically requested
- No marketing-style language in docstrings or comments
- No "TODO: improve this" or other vague placeholders — either do it or open an issue
- No leaving debugging output (puts, console.log, byebug) in committed code

## Format preferences

- Markdown files use consistent heading levels and minimal flourishes
- Code comments are sparse and explain "why" rather than "what"
- Method signatures should be self-documenting where possible
