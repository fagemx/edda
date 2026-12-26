<h1 align="center">Edda</h1>

<p align="center">
  <strong>Your agents' work shouldn't vanish when the session dies.</strong><br/>
  Edda is a local, tamper-evident ledger for coding agents:<br/>
  decisions that survive sessions, and coordination that survives agents.<br/>
  Works with Claude Code, Cursor, Codex, OpenClaw, and any MCP client.
</p>

<p align="center">
  <a href="https://crates.io/crates/edda"><img src="https://img.shields.io/crates/v/edda?style=flat-square" alt="crates.io" /></a>
  <a href="https://github.com/fagemx/edda/releases"><img src="https://img.shields.io/github/v/release/fagemx/edda?style=flat-square&label=release" alt="Release" /></a>
  <a href="https://github.com/fagemx/edda/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/fagemx/edda/ci.yml?style=flat-square&label=CI" alt="CI" /></a>
  <a href="https://github.com/fagemx/edda/blob/main/LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%2FApache--2.0-blue?style=flat-square" alt="License" /></a>
  <a href="https://github.com/fagemx/edda/stargazers"><img src="https://img.shields.io/github/stars/fagemx/edda?style=flat-square" alt="Stars" /></a>
</p>

<p align="center">
  <a href="#why-edda">Why Edda?</a> ·
  <a href="#layer-1--memory-that-survives-sessions">Memory</a> ·
  <a href="#layer-2--coordination-that-survives-agents">Fleet</a> ·
  <a href="#layer-3--control-that-decides-what-runs-next">Control</a> ·
  <a href="#install">Install</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#how-it-works">How It Works</a> ·
  <a href="#how-edda-compares">Comparison</a> ·
  <a href="#integration">Integration</a> ·
  <a href="#architecture">Architecture</a>
</p>

<p align="center">
  English · <a href="./docs/README_zh-TW.md">繁體中文</a>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/03180d1f-5943-4a62-808b-0b8d159a94db" width="700" alt="Edda overview" />
</p>

---

## Why Edda?

Keep your existing coding harness and ask a second provider to review the
committed branch. For example, after authoring with Claude Code, use pi with
an OpenAI reviewer: `edda review --agent pi --model openai-codex/gpt-5.6-sol`.
The result records the reviewed SHA, reviewer session and observed model,
findings, and measured or unmeasured cost. Add `--spec <path>` and declared
`--gate <command>` evidence to qualify the verdict; `edda run -- <command>`
records a clean-SHA local receipt. `--pr <number> --resume` continues the
recorded reviewer conversation. See the [review CLI contract](docs/reference/cli.md#edda-review)
for qualification and exit codes.

Agent work disappears in two ways.

**The session dies, and the decisions die with it.** Yesterday you and your agent argued through the tradeoffs and settled on SQLite. Today's session opens — and it proposes Postgres. Again. The reasoning died with the transcript, and compaction can't bring it back.

**The agent dies, and the work state dies with it.** You run two or three agents in parallel and one session crashes mid-task. What was it doing? What did it finish? Was anything half-done? If the answer lives in a process that no longer exists, you get to reconstruct it by hand — or worse, redo work that was already done.

Edda fixes both with the same primitive: **local, append-only state in `.edda/`, on your machine, that outlives any session, any agent, and any tool.** One workspace, three layers of application:

| Layer | Question it answers | Primitives |
|---|---|---|
| **Memory** | *What was decided, and why?* | decisions, notes, session digests, automatic injection |
| **Fleet** | *Who is doing what, and what actually happened?* | claims, tasks + receipts, plans, gates, verdicts |
| **Control** | *What should run, is it worth it, is it alive?* | signals (heartbeat, freshness, cost, verdict, queue depth, surface intersection); verbs watch / report / promote / intake — in flight, [#560](https://github.com/fagemx/edda/issues/560) |

Use layer 1 alone from day one. Layer 2 is simply there — same workspace, same CLI — when you start running more than one agent. Layer 3 — the control layer — is taking shape on the same foundation.

**Separate persistence planes, deliberately.** Decisions, notes, session digests, tasks, and verdicts are events in the hash-chained SQLite ledger — tamper-evident and replayable. Live coordination state sits outside that chain, in the per-user store: claims append to a coordination log, while each session's heartbeat is a small snapshot file, rewritten as the session works and removed when it exits cleanly — a session that dies without that exit leaves its snapshot behind, which `edda peers` reports as stale and `edda gc` can later reclaim. Each `edda conduct` plan keeps its own state file and event log again separately. All of it is local and inspectable; the hash chain covers the ledger.

## Layer 1 — Memory that survives sessions

Hooks watch your sessions, capture each decision with its rationale into the ledger, and hand it to the next session before it starts. The agent stops forgetting.

```
Without edda                          With edda
────────────                          ─────────
Session 2 opens:                      Session 2 opens:
  "I suggest Postgres for this —        "Continuing with SQLite
   it gives us JSONB and…"               (decided yesterday: single
You: "We settled this. YESTERDAY."       writer, JSONB not needed)…"
```

**You don't need to do anything.** After `edda init`, hooks handle everything:

| When | What Edda does | You do |
|------|---------------|--------|
| Session starts | Digests previous session, injects prior decisions into context | Nothing |
| Agent makes decisions | Hooks detect and extract them from the transcript | Nothing |
| Session ends | Writes session digest to the ledger | Nothing |
| Next session starts | Agent sees relevant decisions from all prior sessions | Nothing |

**Data stays local** — the ledger lives in `.edda/` (SQLite + local files), with no cloud and no accounts. The core loop (record, retrieve, inject) is deterministic and never calls out. **Optional LLM assist** for session digests, decision extraction, and pattern correlation is opt-in via `EDDA_LLM_API_KEY` and budget-capped — leave the key unset and edda runs zero-egress.

**Did `edda ask` find the decision?** Several notes might mention SQLite. Only one records why you chose it. The [recall evaluation](evals/recall/) looks for that decision's `event_id`. If it appears in both the decision list and the timeline, the [ranking code](evals/recall/run.mjs#L79-L93) counts it once so it can't push another result out of the top five.

[Scoring tests](evals/recall/scoring.test.mjs) · [Worked example in Traditional Chinese](https://fagemx.github.io/cases/edda/#evaluation)

### One memory, every agent

More and more developers alternate between agents — Claude Code for one task, Codex for a second opinion on the next. Both models are strong; what breaks is the memory. Each tool keeps its own silo, so every switch means re-explaining the project from zero.

Edda's ledger is tool-neutral and local. Bridges on each side read and write the same `.edda/`, so a decision made in one agent is simply there when the other starts:

```
Claude Code (morning)                Codex (afternoon)
  edda decide "auth=JWT"        →      session opens knowing auth=JWT
          └───────────── one local ledger (.edda/) ─────────────┘
```

The same wiring covers produce-and-verify workflows: one model writes, the other reviews, and both argue from the same decision history instead of two private ones.

<details>
<summary><strong>Do I need this if I only use Claude Code?</strong></summary>

Honest answer: **maybe not.** If you're one person, one tool, running one
session at a time on a light project, Claude Code's built-in memory is enough.

Edda starts paying for itself when any of these is true:

| Situation | What edda adds |
|---|---|
| Decisions need to survive with their *reasoning* | A structured ledger entry beats prose notes — rationale, date, and scope, injected automatically next session |
| More than one session runs at once | Peers/claims coordination: sessions see who is working where and stop trampling each other |
| More than one tool (Claude Code + Codex, …) | One local ledger both sides read and write |
| You switch models *inside* Claude Code (router tools) | Orthogonal, not competing: edda sits at the hook layer and keeps recording whichever model is driving — and the new model is exactly the one that needs the old model's decisions |
| Sessions run in containers | Each container is an island; the shared state you'd mount *is* `.edda/` |

</details>

## Layer 2 — Coordination that survives agents

The moment you run a second agent, memory stops being the hard problem. The hard problems become: *who is working where, who decided what under which authority, and what actually happened while you weren't looking.* Edda answers all three from the same local workspace — the ledger holds the durable record, the coordination plane holds who is live right now.

**Claims — who is working where.** Sessions declare their scope, and every peer sees it in the context injected at session start, so parallel agents know who owns what before they touch it. Claims are **advisory by default**: edda records and surfaces them, but nothing blocks a write until you opt in with `EDDA_ENFORCE_OFFLIMITS=1` (or `bridge.enforce_offlimits=true`), which makes the Claude Code hook refuse `Edit`/`Write` on a peer-claimed path.

```bash
edda claim "auth-refactor" --paths "src/auth/*"
```

**Tasks with receipts — what actually happened.** Work is handed off on a task rail, and a task is only done when it carries evidence. A `done` without a receipt does not exist, and start/done pairs are what make the rail replayable.

```bash
edda task new "run integration tests" --assignee tester
edda task start 13
edda task done 13 --receipt "110/601 green, artifact in dist/"
```

**Plans with gates — multi-phase work that pauses for judgment.** `edda conduct` runs a YAML plan phase by phase: each phase dispatches an agent, verifies its output with checks, and can hold at a **verdict gate** before anything irreversible or expensive. The gate pins the exact git SHA it approves — a new push invalidates the old verdict by construction.

```bash
edda conduct run plan.yaml         # run a multi-phase plan
edda conduct status                # where is every plan right now
edda verdict approve my-plan/impl --sha <full-40-hex-sha>
edda verdict reject  my-plan/impl --sha <sha> --comment "tests missing"
```

**Single-turn lanes — work a controller can detach.** `edda dispatch` runs exactly one agent turn (Claude, Codex, or pi) in the foreground and exits with a typed outcome — done, crash, timeout, max turns, or budget exceeded, each with its own exit code — and `--json` for machine consumption. It carries no plan, DAG, or loop state; loop control stays with the caller. That statelessness is what makes it safe for a controller to launch as a detached OS process instead of a child of its own session — which is how work survives a dead controller. When our controller session died mid-flight, three times in one day, the detached lanes kept running and their results were recovered from branches, PRs, and the ledger rather than from anyone's memory.

```bash
edda dispatch --agent codex --prompt-file task.md
```

**Two-tier authority — recorded is not binding.** Agents record decisions freely, but a recorded decision stays *unratified* until an operator confers authority with `edda ratify` — a separate append-only event, never a mutation of the decision, so the authority trail is auditable. The split lives in the data model and in what agents are taught (`decide` only, never `ratify`); today it is a workflow convention rather than an access-control boundary, since identity is not yet cryptographically enforced. Combined with the hash chain over the ledger, this is the property the whole layer is built for: **agents run on your machine, and you can always check what they did — in order, with the authority trail attached.**

> **Maturity note:** layer 1 is stable daily-driver territory. Layer 2 ships today (claims, tasks, conduct, dispatch, verdict gates, ratify) and is where edda is growing fastest. Layer 3 — the control layer — is in flight: [epic #560](https://github.com/fagemx/edda/issues/560) tracks the work that turns its signals and verbs (liveness heartbeats, freshness, cost, a unified status plane, watch / report / promote / intake) into product. It is developed by being used: edda's own multi-agent fleet builds edda with it.

## Layer 3 — Control that decides what runs next

Memory holds the record and Fleet holds the workers. Once several lanes are in flight, the hard question moves up a level: *what should run next, is it worth running, and is anything actually alive?* Answering it takes its own objects and verbs: **signals** measured from the ledger and the fleet — heartbeat, freshness, cost, verdicts, queue depth, surface intersections — and the verbs that act on them: **watch**, **report**, **promote**, **intake**.

The boundary that keeps this layer honest: the **mechanical half** becomes product — surface-intersection checks, heartbeat and freshness detection, cost aggregation — so a controller reads the fleet's state from edda instead of reconstructing it by hand. The **judgment half** stays with the operator: direction, promoting pending work to ready, ratification. The operator is not inside the three layers — the operator sits above all of them.

Layer 3 is named and scoped, not shipped: these verbs are design concepts, not subcommands (today's `edda watch` TUI and `edda intake github` cover narrower ground), and productizing them — a unified status plane, liveness heartbeats, cost reporting — is the Layer 3 epic, tracked in [#560](https://github.com/fagemx/edda/issues/560).

## Install

```bash
# One-line install (Linux / macOS)
curl -sSf https://raw.githubusercontent.com/fagemx/edda/main/install.sh | sh

# macOS / Linux (Homebrew)
brew install fagemx/tap/edda

# crates.io
cargo install edda

# Or download a prebuilt binary
# → https://github.com/fagemx/edda/releases
```

## Quick Start

```bash
edda init    # auto-detects Claude Code, installs hooks
# Done. Start coding. Edda works in the background.
```

`edda init` does three things:

1. Creates `.edda/` with an empty ledger
2. Installs lifecycle hooks into `.claude/settings.local.json`
3. Adds decision-tracking instructions to `.claude/CLAUDE.md`

The CLAUDE.md section teaches your agent when and how to record decisions:

```markdown
## Decision Tracking (edda)

When you make an architectural decision, record it:
  edda decide "domain.aspect=value" --reason "why"

Before ending a session, summarize what you did:
  edda note "completed X; decided Y; next: Z" --tag session
```

This is the key to Edda's automation — the agent learns to call `edda decide` naturally during conversation, and hooks capture everything else.

## How It Works

```
Claude Code session
        │
   Bridge hooks (deterministic, always on)
        │  ├── record decisions / notes / tasks
        │  ├── publish claims + peer heartbeats
        │  ├── inject prior context on session start
        │  └── optional: doctrine pack from havamal
        ▼
   ┌──────────────────────────────┐
   │  .edda/ledger.db             │  ← decisions, notes, tasks,
   │    append-only, hash-chained │     verdicts, digests
   ├──────────────────────────────┤
   │  coordination log (per-user) │  ← claims (appended)
   │  session heartbeat files     │  ← one per session, stale if
   │                              │     it died without exiting
   │  conduct plan state + events │  ← one set per plan
   └──────────────────────────────┘
        │
   Session end
        │  ├── deterministic digest (always)
        │  └── LLM digest + pattern detection (opt-in, budget-capped)
        ▼
   Next session sees everything
```

Edda stores every ledger event as a hash-chained JSON record in a local SQLite database. Ledger events include decisions, notes, session digests, tasks, verdicts, and command outputs. The hash chain makes that history tamper-evident and the retrieval deterministic — same query, same answer, no LLM in the loop. Coordination state is deliberately kept out of the chain, because it is live rather than historical: claims are appended to their own log, and a session's heartbeat is a snapshot file refreshed as it works and cleared on a clean exit, going stale rather than vanishing if the session dies. Both are read on every session start.

At the start of each session, edda assembles a context snapshot from the ledger and injects it — the agent sees recent decisions, active tasks, peer coordination, and (if configured) a doctrine pack from [havamal](https://github.com/fagemx/havamal), without reading through old transcripts.

**Where LLM shows up (opt-in only):** long-transcript decision extraction, richer session-end digests, and cross-session pattern correlation live in `bg_extract` / `bg_digest` / `bg_detect`. All three are gated on `EDDA_LLM_API_KEY` plus a daily budget; without the key, edda falls back to deterministic heuristics.

## How Edda Compares

|  | MEMORY.md | RAG / Vector DB | LLM Summary | **Edda** |
|--|-----------|----------------|-------------|----------|
| **Storage** | Markdown file | Vector embeddings | LLM-generated text | Append-only SQLite |
| **Retrieval** | Agent reads whole file | Semantic similarity | LLM re-summarizes | Tantivy full-text + structured query |
| **Needs LLM?** | No | Yes (embeddings) | Yes (every read/write) | **No for core; opt-in for digests** ¹ |
| **Needs vector DB?** | No | Yes | No | **No** |
| **Tamper-evident?** | No | No | No | **Yes** (hash chain) |
| **Tracks "why"?** | Sometimes | No | Lossy | **Yes** (rationale + rejected alternatives) |
| **Cross-session?** | Manual copy | Yes | Session-scoped | **Yes** (automatic) |
| **Cross-agent?** | No — one tool's file | Per-app integration | No — vendor silo | **Yes** (Claude Code, Codex, OpenClaw, MCP) |
| **Multi-agent coordination?** | No | No | No | **Yes** (claims, tasks + receipts, gates) |
| **Cost per query** | Free | Embedding API call | LLM API call | **Free** (local SQLite); optional digests budget-capped |

| **Examples** | Claude Code built-in, OpenClaw | mem0, Zep, Chroma | ChatGPT Memory, Copilot | — |

Every ledger query runs locally against SQLite — same answer every time, in milliseconds, at zero cost.

¹ *LLM assist is off by default. Set `EDDA_LLM_API_KEY` to enable session-end digests, decision extraction from long transcripts, and cross-session pattern correlation; each caller has a daily budget cap. The core loop — recording decisions, hash chaining, retrieval, hook-based injection — never calls an LLM.*

## Integration

**Pi managed sessions** — install the optional Node client to launch, inspect and
explicitly resume owned Pi sessions from any shell or new controller session:

```text
npm pack ./integrations/pi --ignore-scripts
npm install --global --ignore-scripts ./edda-pi-session-channel-0.8.0.tgz
edda-pi runtime-info
edda-pi runs
```

Run the first two commands from an Edda checkout; the installed `edda-pi` command
needs no checkout. Requires Node 24+ and an installed Pi. Follow the
[activation and fresh-session guide](integrations/pi/getting-started.md) for
launch, result inspection, explicit continuation, upgrade and removal. Installation
is not automatic task recovery; the guide lists exact lifecycle boundaries.
When a merged revision must become the running revision, the
[activation and revision receipt guide](docs/guides/activation-receipt.md) covers
one supported route and the read-only receipt that distinguishes the repository
merge, installed `edda`, installed Pi package identity and the agent-manager
configured/running revision.
This client is distinct from Rust `edda dispatch --agent pi` and does not require
a workbench or a second supervisor model.

**Claude Code** — fully supported via bridge hooks. Auto-captures decisions, digests sessions, injects context.

```bash
edda init    # detects Claude Code, installs hooks automatically
```

**Cursor** — supported via native Cursor hooks. Session start pushes the existing hot pack, doctrine, and workspace context into the Agent model.

```bash
edda bridge cursor install      # installs ~/.cursor/hooks.json entries
edda doctor cursor              # verifies PATH, hooks, and writable store
```

Cursor v1 uses the same read path as the Codex bridge. Cursor can send `transcript_path: null` at `sessionStart`, so the bridge reads the existing hot pack and does not claim to rebuild the Cursor transcript at that point.

**Codex** — supported via native hooks with the same shared Edda context machinery.

```bash
edda bridge codex install
```

**OpenClaw** — supported via bridge plugin.

```bash
edda bridge openclaw install    # installs global plugin
```

**Havamal** (judgment layer) — drop a `.havamal-pack.md` in your repo and edda auto-injects it as the doctrine section at session start. See [havamal](https://github.com/fagemx/havamal) — facts flow through edda, judgment enters curated.

<details>
<summary><strong>Do I need havamal too?</strong></summary>

Short answer: **no — edda is useful on its own**. They compose when both are present, but neither depends on the other.

| Your pain | Use |
|---|---|
| "Decisions I made last session vanish when a new session starts." | **edda only** |
| "The agent doesn't know what my project values, refuses, or has already tried." | **havamal only** (write doctrine, reference it from `CLAUDE.md` / `AGENTS.md`) |
| Both of the above, especially on a long project with many sessions | **both** — edda auto-injects the havamal pack, so you skip the manual "read the doctrine first" step |

Havamal works standalone with any harness (Claude Code, Codex, Cursor, Gemini CLI) because its contract is a plain markdown file. Edda works standalone because decisions and injection don't need doctrine to function.
</details>

**Any MCP client** (Cursor, Windsurf, etc.) — 7 tools via MCP server:

```bash
edda mcp serve    # stdio JSON-RPC 2.0
# Tools: edda_status, edda_note, edda_decide, edda_ask, edda_log, edda_context, edda_draft_inbox
```

## Manual Tools

Most of the time, hooks handle everything automatically. These commands are available when you want to record something manually or look something up:

```bash
edda ask "cache"           # query past decisions
edda search query "auth"   # full-text search across transcripts
edda context               # see what the agent sees at session start
edda log --type decision   # filter the event log
edda watch                 # real-time TUI: peers, events, decisions
```

<details>
<summary>All commands</summary>

**Memory & retrieval**

| Command | Description |
|---------|-------------|
| `edda init` | Initialize `.edda/` (auto-installs hooks if `.claude/` detected) |
| `edda decide` | Record a decision (agent-authored; `edda ratify` to make binding) |
| `edda note` | Record a note |
| `edda ask` | Query decisions, history, and conversations |
| `edda search` | Full-text search across transcripts (Tantivy) |
| `edda log` | Query events with filters (type, date, tag, branch) |
| `edda context` | Output context snapshot (what the agent sees) |
| `edda status` | Show workspace status |
| `edda run` | Run a command and record output |
| `edda commit` | Create a commit event |

**Fleet & orchestration**

| Command | Description |
|---------|-------------|
| `edda claim` | Declare working scope so peers don't collide |
| `edda task` | Task rail: create, hand off, and track tasks (`new/start/done/fail/list/show`) |
| `edda ratify` | Bind a decision by rule — citation + `--by-rule cited-authority` (recorded ≠ ratified) |
| `edda conduct` | Multi-phase plan orchestration with checks and gates |
| `edda dispatch` | Single-turn agent dispatch (claude / codex / pi) |
| `edda verdict` | Approve / reject a gated subject, pinned to a git SHA |
| `edda watch` | Real-time TUI: peers, events, decisions |
| `edda draft` | Propose / list / approve / reject drafts |

**Workspace & plumbing**

| Command | Description |
|---------|-------------|
| `edda bridge` | Install/uninstall tool hooks |
| `edda doctor` | Health check |
| `edda config` | Read/write workspace config |
| `edda pattern` | Manage classification patterns |
| `edda mcp` | Start MCP server (stdio JSON-RPC 2.0) |
| `edda plan` | Plan scaffolding and templates |
| `edda branch` / `edda switch` / `edda merge` | Ledger branch operations |
| `edda blob` | Manage blob metadata |
| `edda gc` | Garbage collect expired content |

</details>

## Architecture

The Cargo workspace, one crate per organ:

| Crate | What it does |
|-------|-------------|
| `edda-core` | Event model, hash chain, schema, provenance |
| `edda-ledger` | Append-only ledger (SQLite), blob store, locking |
| `edda-cli` | All commands + TUI (`tui` feature, default on) |
| `edda-bridge-claude` | Claude Code hooks, transcript ingest, context injection |
| `edda-bridge-cursor` | Cursor native hooks, context injection, lifecycle tracking |
| `edda-bridge-codex` | Codex hooks and context injection |
| `edda-bridge-openclaw` | OpenClaw hooks and plugin |
| `edda-bridge-hermes` | Hermes agent shell hooks and context injection |
| `edda-mcp` | MCP server (7 tools) |
| `edda-serve` | HTTP API server for the workspace |
| `edda-ask` | Cross-source decision query engine |
| `edda-aggregate` | Cross-repo aggregation queries and rollup statistics |
| `edda-derive` | View rebuilding, tiered history |
| `edda-chronicle` | Chronicle synthesis — recap and cognitive zoom |
| `edda-pack` | Context generation, budget controls |
| `edda-transcript` | Transcript delta ingest, classification |
| `edda-ingestion` | Ingestion trigger evaluation engine |
| `edda-store` | Per-user store, atomic writes |
| `edda-search-fts` | Full-text search (Tantivy) |
| `edda-index` | Transcript index |
| `edda-postmortem` | L3 post-mortem analysis, learned rules with TTL decay |
| `edda-notify` | Push notification dispatch for workspace events |
| `edda-conductor` | Multi-phase plan orchestration — self-domain phase pipelines only; mission dispatch belongs to [bryti](https://github.com/fagemx/bryti), and conductor never touches external work queues |

<details>
<summary>What's inside .edda/</summary>

```
.edda/
├── ledger.db             # SQLite: events, HEAD, branches (append-only, hash-chained)
├── ledger/
│   └── blobs/            # large payloads
├── branches/             # branch metadata
├── drafts/               # pending proposals
├── patterns/             # classification patterns
├── actors.yaml           # roles (lead, reviewer)
├── policy.yaml           # approval rules
└── config.json           # workspace config
```

Every event follows a hash-chained JSON schema (stored in the local SQLite ledger):

```json
{
  "event_id": "evt_01khj03c1bteqm3ffrv57adtmt",
  "ts": "2026-02-16T01:12:38.187Z",
  "type": "note",
  "branch": "main",
  "parent_hash": "217456ef...",
  "hash": "2dfe06e7...",
  "payload": {
    "role": "user",
    "tags": [],
    "text": "Phase 0 complete: edda in PATH, hooks installed"
  },
  "refs": {}
}
```

</details>

## Roadmap

Shipped:

- [x] Distribution — prebuilt binaries (macOS, Linux, Windows), one-line installer, Homebrew tap
- [x] v0.2.0 — `edda watch` TUI, `edda ask`, peers/coordination commands, sub-agent visibility, model/token/cost capture in session hooks, user-level store (`~/.edda/`), post-mortem learned rules
- [x] Decision deepening — `--paths`-scoped decisions, PreToolUse guard warnings, session-start decision pack, decision status lifecycle
- [x] Fleet primitives — `edda conduct` multi-phase plans, `edda dispatch` single-turn lanes, verdict gates with SHA pinning, task rail with receipts, `edda ratify` two-tier authority

Next — folding the fleet intelligence layer into the product ([#560](https://github.com/fagemx/edda/issues/560)):

- [ ] Surface-aware scheduling — phases declare the paths they own; claims carry them; overlapping dispatch is refused structurally
- [ ] Event-driven delivery — phase terminal states and gate entries pushed through `edda-notify` instead of polled from stdout
- [ ] Fleet observability — in-flight heartbeats and a single status plane covering both `conduct` plans and `dispatch` lanes
- [ ] Cross-repo decision query surface — the user-level store already aggregates across projects; a first-class search/ask across repos is the remaining gap
- [ ] Decision recall metrics — measure how often injected decisions actually change behavior

## Contributing

Contributions welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for development setup.

**Compatibility contract:** [COMPATIBILITY.md](COMPATIBILITY.md) — the `schema_version` upgrade policy and the enumerated stable `--json` surfaces. If you change a contracted output shape, this is the page (and the golden fixtures) you answer to.

## Community

- [GitHub Issues](https://github.com/fagemx/edda/issues) — bugs & feature requests
- [Releases](https://github.com/fagemx/edda/releases) — changelog & binaries

## License

MIT OR Apache-2.0

---

*Stop re-teaching your agent what you already decided — and stop taking your fleet's word for what it did.*
