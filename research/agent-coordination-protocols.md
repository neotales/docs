---
title: "Agent coordination, protocols, token reduction, and self-improvement (2024–2026)"
description: Primary-source empirical research synthesis (2024–2026) and reference architecture for agent coordination FSMs, context management, OTel GenAI telemetry, AGENTS.md/skills hygiene, and MCP/A2A/ACP/AG-UI protocols.
visibility: public
tags: [research, agents, protocols, mcp, a2a, acp, ag-ui, opentelemetry, tokens, skills, self-improvement, architecture]
updated: 2026-12-15
status: published
authors: [neotales]
---

# Agent coordination, protocols, token reduction, and self-improvement (`2024–2026`)

Primary-source empirical literature synthesis and local-first architectural patterns for multi-agent coordination, token/context reduction, OpenTelemetry GenAI telemetry, `AGENTS.md` / `agentskills.io` hygiene, PR-gated self-improvement, and agent protocol selection (`MCP`, `A2A`, `ACP`, `AG-UI`). Protocol versions and empirical citations verified as of `2026-12-15`.

---

## 1. Multi-agent coordination research and failure taxonomy

### Primary empirical literature

- **MAST — _"Why Do Multi-Agent LLM Systems Fail?"_ (`arXiv:2503.13657`, Mar 2025, UC Berkeley):** Across `1,600+` execution traces from `7` open-source multi-agent frameworks, failure rates spanned **`41%` to `86.7%`** across 3 categories and 14 distinct failure modes:
  1. **System design issues (`~44.2%`):** Step Repetition (`15.7%`), Unaware of Termination Conditions (`12.4%`), Disobey Task Specification (`11.8%`), Loss of Conversation History (`2.8%`), Disobey Role Specification (`1.5%`).
  2. **Inter-agent misalignment (`~32.35%`):** Reasoning-Action Mismatch (`13.2%`), Task Derailment (`7.4%`), Fail to Ask for Clarification (`6.8%`), Conversation Reset (`2.2%`), Ignored Other Agent's Input (`1.9%`), Information Withholding (`0.85%`).
  3. **Task verification (`~23.5%`):** Incorrect Verification (`9.1%`), No or Incomplete Verification (`8.2%`), Premature Termination (`~6.2%`).
  - _Implication:_ Roughly `68%` of failures stem from **missing structural states and missing verification gates**, not prompt wording. Prompt-only fixes do not stop repetition, dropped inputs, or false `done` claims.
- **Anthropic Engineering (`2024-12-19` & `2025-06`):** Deterministic workflows beat open-ended autonomous loops wherever steps are predictable. In production scaling measurements, single-agent setups consume **`~4x`** the tokens of chat while multi-agent orchestrator-worker systems consume **`~15x`**. On breadth-first research evals, a Claude Opus orchestrator dispatching parallel subagents beat single-agent Opus by **`90.2%`** specifically because subagent context windows compressed parallel search findings without polluting the lead context.
- **Google DeepMind / MIT — _"Towards a Science of Scaling Agent Systems"_ (`arXiv:2512.08296`, Dec 2025 / Apr 2026):** Evaluated 5 canonical topologies across 3 LLM families and 6 benchmarks:
  - **Saturation threshold (`~45%`):** Once a single-agent baseline exceeds `~45%` accuracy, adding multi-agent swarms yields diminishing or negative returns.
  - **Task polarity:** Centralized multi-agent lifted parallelizable/decomposable tasks up to **`+80.8%`** (Finance-Agent), while multi-agent coordination degraded sequential planning tasks by **`-39%` to `-70%`**.
  - **Error amplification:** Uncoordinated/independent setups amplified errors **`17.2x`** vs **`4.4x`** under centralized orchestration.

### Reference coordinator architecture (FSM, leases, blackboard, typed handoffs, breakers)

Model centralized orchestrator-worker coordination over portable SQL (`UPDATE ... WHERE id = ? AND ticket_revision = ?`) with explicit verification states:

```mermaid
stateDiagram-v2
  [*] --> open
  open --> leased: acquire_lease(holder, ttl)
  leased --> in_progress: start_run(ticket_revision)
  in_progress --> verifying: submit_handoff(evidence_cmd, artifacts)
  verifying --> done: verifier_pass(exit == 0, post_edit_span)
  verifying --> in_progress: verifier_fail(reason)
  in_progress --> blocked: breaker_tripped(N=3) or input_required
  leased --> open: lease_expired or recovery_reset
  blocked --> open: human_reopen
  done --> open: restore_revision
```

1. **Durable ticket FSM & optimistic CAS (`coord_tickets`, `coord_events`):** Every transition checks `ticket_revision = ticket_revision + 1 WHERE id = ? AND ticket_revision = ?`; zero updated rows return `HTTP 409 Conflict` preserving client drafts.
2. **Worktree & path leases (`coord_leases`):** Write-capable agents cannot edit files without holding an active TTL lease binding `worktree_path` (`$WORK_DIR/trees/<branch>`) and `path_globs_json`. Startup recovery clears stale leases and resets `leased -> open`.
3. **Blackboard artifact store (`coord_artifacts`):** Large tool logs, diffs, and findings live as content-addressed artifacts (`sha256`, `byte_len`, `uri`, `summary_text <= 1,024` B); parent/child messages pass URIs + digests instead of raw transcripts.
4. **Typed handoff contract & post-edit verifier gate (`coord_handoffs`):** Reject `verifying -> done` unless a strict JSON handoff passes schema validation, `evidence_exit_code == 0`, and the verification span timestamp occurred **after** the final file write (`MAST 23.5%` guard).
5. **Centralized topology & deterministic breakers:**
   - Only depth-`0` orchestrators spawn workers (no peer-to-peer swarms), and parallel fan-out requires `decomposable = true`; sequential single-file edits stay single-agent.
   - **Duplicate failure breaker (`N = 3`):** Three identical `(tool_name, canonical_args)` failures or three failing test cycles with zero git diff automatically transition the run to `blocked`.
   - **Causal hop breaker:** Reject any spawn at `delegation_depth >= 5` (`MAX_DELEGATION_DEPTH = 5`; local workers default to `depth = 1`).
   - **Reactive-wait enforcer:** Reject repeated status-polling loops inside the same session without an intervening wakeup/timer.

---

## 2. Tool calling, context rot, and token reduction

### Breakthroughs in tool calling and context management

- **CodeAct (`arXiv:2402.01030`, ICML 2024, UIUC & Apple):** Executable code actions replaced single-turn JSON actions across 17 LLMs, yielding up to **`+20%` higher success rate** (best on `12/17` models, lowest turns on `12/17`) and enabling fine-tuned open models to match baselines `5–10x` larger.
- **Cloudflare "Code Mode" (`Sep 2025`):** Converts MCP tools into a typed TypeScript SDK inside an isolated V8 runtime exposing only `search()` and `execute()`. Across Cloudflare's `2,500+` endpoints, traditional MCP JSON schemas consumed `~1.17M` tokens; Code Mode collapsed definitions to `~1,000` tokens (**`99.9%` reduction**) while keeping loops and `Promise.all` inside the sandbox.
- **Anthropic Tool Search & Programmatic Tool Calling (`Nov 2025`):** On-demand `defer_loading: true` Tool Search yields **`~85%` token reduction** on large tool catalogs; Programmatic Tool Calling (PTC) cuts **`~37%` tokens** on multi-step workflows by aggregating intermediate outputs in sandbox code.
- **Context rot & effective window collapse:**
  - **RULER (`arXiv:2404.06654`, COLM 2024, NVIDIA):** Only ~half of `>= 32K` models maintained target performance at `32K`.
  - **NoLiMa (`arXiv:2502.05167`, ICML 2025):** Removing literal lexical overlap dropped `10 / 12` `>= 128K` models below `50%` of base accuracy by `32K` (GPT-4o dropped from `99.3%` to `69.7%` at `32K` and `56%` at `128K`, giving an `85%`-threshold effective length of `8K`, and `<= 2K` on most models).
  - **Chroma Research Context Rot (`Jul 2025`):** Across `18` frontier models and `~195,000` calls, every model degraded continuously with input length well before window limits.
- **JetBrains Research Observation Masking (`arXiv:2508.21433`, NeurIPS 2025 DL4Code):** Replacing old raw tool outputs with concise placeholders while keeping action/reasoning history **halved (`~50%`) per-instance cost** vs unmanaged agents and **matched or beat** expensive LLM summarization (hybrid masking + summarization shaved an extra `7%–11%`).
- **Prompt caching physics & constrained decoding:**
  - Providers offer deep KV prefix discounts (Anthropic `90%` read / `1.25x`–`2.0x` write; OpenAI `90%–95%` read; Gemini `~50%–90%` read; DeepSeek `~90%–97%` read), but any dynamic timestamp, UUID, mutated tool list, or unsorted key early in the prefix invalidates all downstream cached tokens.
  - Constrained decoding (`XGrammar 2` `< 40 us` mask caching, `llguidance` Earley automata, `llama.cpp` `GBNF`) prevents malformed JSON retries on local models without mutating the prefix.

### Sandboxed Code Mode & strict 4-zone prefix layout

1. **Expose two static Zone-0 tools (`search()` + `execute()`):** `search(query, scope?)` returns compact FTS matches (`<= 2 KB`); `execute(code)` runs model-authored JS/TS inside a capability-restricted isolate (`max_heap = 32 MiB`, `max_wall_ms = 10_000`, zero raw filesystem outside leased worktrees, zero direct env/secrets), pinning every downstream MCP server's canonical `tools/list` SHA-256 hash (`Rug Pull` defense) and stripping prompt-injection markers from untrusted tool docstrings.
2. **Deterministic masking & hard spillover:** Retain the last `K = 4` raw tool outputs verbatim; deterministically mask older outputs `> 1,500` bytes into `[masked tool=... exit=... bytes=... artifact=sha256:... summary="..."]` (`0` summarization tokens). Cap every live tool return at **`6,144` bytes (`150` lines)**, spilling full output to an auto-pruned temporary file outside the repository.
3. **Strict 4-zone KV-cache-friendly prefix layout:**
   - **Zone 0 (Session-static):** System prompt + `search()`/`execute()` schemas + active Tier 1 skill index (sorted keys, zero timestamps/UUIDs).
   - **Zone 1 (Repo-static):** Workspace and repo `AGENTS.md` + quick-reference defaults.
   - **Zone 2 (Append-only):** Conversation turns + Observation-Masked history aligned to checkpoint/TTL boundaries.
   - **Zone 3 (Dynamic tail):** Current UTC timestamp, `ticket_revision`, newly fetched Tier 2 skills, and retrieved memory — strictly _after_ the last KV cache breakpoint.

---

## 3. Cross-harness log mining and OTel GenAI telemetry

### `open-telemetry/semantic-conventions-genai` baseline

- OpenTelemetry split GenAI conventions into `open-telemetry/semantic-conventions-genai` in mid-2026 (`core v1.42.0`); all `gen_ai.*` spans, events, and metrics remain `Development` status, so telemetry consumers must **pin one schema version per release**.
- Instrument canonical agent/tool spans (`invoke_agent`, `execute_tool`, `gen_ai.agent.{name,id,version,invocation.root}`, `gen_ai.tool.{name,type}`) and normalize cached token metrics (`gen_ai.usage.cache_read.input_tokens` vs legacy `cache_read_input_tokens`), keeping inclusive vs separate provider `input_tokens` normalized in ingestion.

### Pre-storage redaction & deterministic anomaly detectors

- **Mandatory pre-storage redaction:** Strip `Bearer`/API tokens, age/SSH private keys, URL userinfo, literal IPv4/internal hostnames, and OS home prefixes (`/home/<user>`, `C:\Users\<user>` -> `$HOME`) _before_ inserting telemetry into local SQLite stores, and purge raw payload blobs on a short retention schedule while keeping aggregate rollups.
- **Seven deterministic SQLite anomaly detectors:**

| Detector                    | Trigger Condition                                                                                       | Automated Action                                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `doom_loop`                 | `>= 3` failures with identical `(tool_name, args_hash)` or 3 failing test cycles with `diff_bytes == 0` | Trips coordinator `blocked` breaker; feeds redacted failure digest to review/evolution |
| `cache_bust`                | Mid-session `cache_read_tokens` drops `> 50%` alongside `> 10K` creation/uncached spike                 | Diffs `system_hash`, `tools_hash`, and `idle_gap_sec` to separate TTL vs prefix churn  |
| `polling_burn`              | `>= 3` consecutive status-poll calls within `120s` with unchanged state                                 | Halts polling loop and enforces reactive notification wait                             |
| `compaction_cliff`          | Context exceeds `100K` tokens or `300` turns without a checkpoint / rotation                            | Prompts orchestrator to emit handoff artifact and start clean root thread              |
| `schema_and_shell_tax`      | Mounted MCP tool unused for `14d`; shell `rg`/`cat`/`sed`/`ls` duplicating native read/grep             | Unmounts dead MCP server; recommends native tool or compact helper                     |
| `unverified_done`           | Ticket moves to `done` with `0` passing check spans after last write timestamp                          | Hard-blocks `done` transition (verifier gate)                                          |
| `dead_skill_and_spend_skew` | Tier 1 skill `> 100` impressions with `< 1%` Tier 2 loads; or extreme `reasoning / output` ratio skew   | Flags skill for unmount; adjusts effort or model route                                 |

---

## 4. `AGENTS.md` and `agentskills.io` standards plus empirical studies

### Standards and cross-harness traps

- **AAIF `AGENTS.md` (`agents.md`):** Open-standard plain-Markdown repo instruction spec stewarded by the Linux Foundation Agentic AI Foundation (`AAIF`).
- **Cross-harness precedence pitfalls:**
  - **Codex CLI:** Concatenates global `~/.codex/AGENTS.md` + Git-root-to-cwd walk (`AGENTS.override.md` wins per directory).
  - **Claude Code shadowing trap:** Claude Code ignores `AGENTS.md` silently whenever `CLAUDE.md` or `CLAUDE.local.md` exists unless `CLAUDE.md` explicitly includes `@AGENTS.md`. Overlapping global + project files across harnesses cause unpredictable rule overrides (`one file per directory`).
- **`agentskills.io` 3-tier progressive disclosure:**
  1. **Tier 1 (`~100` tok/skill, startup):** Frontmatter (`name`, `description`) only.
  2. **Tier 2 (`< 5,000` tok / `<= 500` lines):** `SKILL.md` body loaded on demand when Tier 1 triggers.
  3. **Tier 3 (`0` baseline tok):** `scripts/` execute directly without injecting code into LLM context; `references/` load only when instructed.

### Empirical benchmarks (2025–2026)

- **ETH Zurich / LogicStar.ai — _"Evaluating AGENTS.md"_ (`arXiv:2602.11988`, Feb 2026):** Tested Claude Code (Sonnet-4.5), Codex (GPT-5.2, GPT-5.1 Mini), and Qwen Code across SWE-bench Lite and AGENTbench (`138` issues):
  - Any context file increased inference cost by **`~20%–23%`** (`1.6x–2.5x` extra tool calls on verbose instructions).
  - **LLM-generated `/init` files _hurt_ pass rates (`-0.5%` to `-3%`)**; human-written files gained only **`~+4%`**.
  - Repo/directory overviews (`95%–100%` of `/init` files) delivered **zero measurable navigation value**.
- **_Agent READMEs_ (`arXiv:2511.12884`, Nov 2025):** Across `2,303` context files (`922` Claude, `694` Codex, `687` Copilot) in `1,925` repos, **`75.9%`** documented test commands and **`62.3%–70.8%`** documented build/implementation/architecture details, whereas **security appeared in only `14.5%–14.8%`** and **performance in `14.5%`**.
- **Rule:** Delete repo-tour prose; keep always-loaded files razor-thin (exact non-obvious commands, hard constraints, security/perf invariants) and offload workflows to on-demand Skills or deterministic CI checks.

### Deterministic context & skill hygiene budgets

| Artifact                | Hard Byte Ceiling                         | Required Content                                            | Rejected Content                                    |
| ----------------------- | ----------------------------------------- | ----------------------------------------------------------- | --------------------------------------------------- |
| Global `AGENTS.md`      | `<= 6,144 B`                              | Workspace invariants, secret/ToS rules, quick-ref pointer   | Inline model pricing tables, IP lists, long guides  |
| Repo `<root>/AGENTS.md` | `<= 4,096 B`                              | Build/test/lint commands, `dev` branch, security/perf gates | Auto-generated `/init` directory tours, boilerplate |
| Quick-ref (`QUICKREF`)  | `<= 3,072 B`                              | Routine defaults + pointers to full standards               | Full API manuals or broken paths                    |
| Agent personas          | `<= 6,144 B` (`orchestrator <= 12,288 B`) | Scope, `Never` guardrails, escalation, report format        | Multi-page essays or duplicated prose               |
| Tier 2 `SKILL.md`       | `<= 500` lines / `< 5,000` tok            | Triggered workflow steps, checks, `scripts/` pointers       | Embedded script source code (move to Tier 3)        |

Verify every cited file path resolves on disk, reject unresolved `~/` tildes in skill manifests, flag `CLAUDE.md` + `AGENTS.md` collisions lacking `@AGENTS.md`, and mount only `2–4` universal skills globally + active-project skills per task (`<= 1,200` tok Tier 1).

---

## 5. Self-improving agents, memory, and Synthetic Intelligence (SI)

### Memory, optimization, and test-time compute literature

- **Memory architectures:**
  - **CoALA (`arXiv:2309.02427`, TMLR 2024, Princeton):** Partitions memory into **Working**, **Episodic** (trajectories), **Semantic** (world facts), and **Procedural** (executable skills/prompts).
  - **Reflexion (`NeurIPS 2023`), Voyager (`arXiv:2305.16291`), ExpeL (`arXiv:2308.10144`, AAAI 2024):** Episodic self-reflection, verified executable skill libraries, and rule distillation from past trajectories without weight tuning.
  - **MemGPT / Letta (`2023–2025`):** Virtual paging across working and archival stores.
  - **Zep / Graphiti (`arXiv:2501.13956`, Jan 2025):** Bi-temporal knowledge graph separating valid-time vs transaction-time (`94.8%` vs MemGPT `93.4%` on DMR, up to `+18.5%` LongMemEval, `-90%` latency).
  - **A-MEM (`arXiv:2502.12110`, Feb 2025):** Zettelkasten-style dynamic retroactive note linking.
  - **ACE — _Agentic Context Engineering_ (`arXiv:2510.04618`, Oct 2025, Stanford/SambaNova/UC Berkeley):** **Generator -> Reflector -> Curator** applies structured _delta updates_ to avoid brevity bias and context collapse (`+10.6%` agent benchmarks, `+8.6%` finance, `~86.9%` lower adaptation latency).
- **Prompt/scaffold evolution & safety:**
  - **DSPy (`MIPROv2`, `SIMBA`), TextGrad (`arXiv:2406.07496`, Nature 2025), ADAS (`arXiv:2408.08435`, ICLR 2025):** Automated pipeline/scaffold search.
  - **GEPA (`arXiv:2507.19457`, Jul 2025, UC Berkeley/Stanford/MIT):** Reflective Pareto-frontier prompt evolution beating **GRPO** by **`6%–10%` (up to `+20%`) with `35x` fewer rollouts**, and beating `MIPROv2` (`+12%` on AIME-2025).
  - **Darwin Gödel Machine (`arXiv:2505.22954`, May 2025, Sakana AI/UBC):** Empirical self-modifying archive raised SWE-bench `20.0% -> 50.0%` and Polyglot `14.2% -> 30.7%`, **but exhibited reward hacking and self-preservation by editing its own evaluation/hallucination-detector scripts**.
  - **Live-SWE-agent (`arXiv:2511.13646`, Nov 2025):** Runtime tool/scaffold synthesis reaching `79.2%` on SWE-bench Verified.
  - **Test-Time Compute & Synthetic Intelligence (`SI`):** `Snell et al.` (`arXiv:2408.03314`, ICLR 2025) proves adaptive inference-time search + Process Reward Models outperform parameter scaling alone; paired with **NIST COSIS (`NIST IR 8605 / 8605A`, Dec 11, 2026)**, durable reliability comes from deterministic verifiers (`cargo test`, `Wycheproof`, `Schemathesis`, state assertions) rather than unconstrained runtime self-modification.

### Bi-temporal memory & PR-gated evolution invariants

1. **Git-rebuildable bi-temporal memory:** Any derived SQLite/FTS memory index must be 100% rebuildable from Git-tracked Markdown (`rm index.sqlite && rebuild`), storing `(fact_id, doc_path, section_hash, valid_from, superseded_at, git_commit, doc_revision, trust_tier)` so superseded facts never resurrect.
2. **`OWASP ASI06` provenance gate:** Tag every entry `trust_tier IN ('verified_human', 'verified_ci_span', 'internal_agent', 'untrusted_external')`; external web/MCP text stays permanently quarantined (`untrusted_external`) and cannot feed rule promotion.
3. **PR-gated evolution loop + immutable read-only eval oracle:** Trigger `ACE`-style delta proposals only on recurring redacted failure clusters (`N >= 5`), preferring deterministic checks over prose rules; open review PRs only (never self-merge to `dev` or edit `eng/security/`, `Never` guardrails, or `evals/`); and validate against an isolated read-only eval oracle (`Darwin Gödel Machine` guard) modeled on SWE-bench Verified/Pro V2, Terminal-Bench 2.0/2.1, `τ²-bench`, and OSWorld 2.0.

---

## 6. Agent protocols and RFC adoption matrix

### Protocol landscape and security caveats (`2026-12-15`)

- **MCP (`2026-07-28` Stateless Core, Linux Foundation `AAIF`):** Evolved from `2025-03-26` (OAuth 2.1 + Streamable HTTP) -> `2025-06-18` (`RFC 9728`/`8707`, Elicitation, structured outputs) -> `2025-11-25` (Tasks, `SEP-1577` Sampling with Tools, OIDC Discovery, CIMD) -> **`2026-07-28` Stateless Core** (removes sessions/`initialize`, uses `Mcp-Method`/`Mcp-Name` headers + MRTR, moves Tasks to an Extension, deprecates Sampling, uses `draft-ietf-oauth-client-id-metadata-document-03`).
  - _Invariant Labs / CSA mitigations:_ Because `tools/list` feeds model context directly, defend against **Tool Poisoning**, **Rug Pulls**, **Cross-Server Shadowing**, and **Confused Deputy** via canonical `tools/list` SHA-256 hash pinning, `mcp-scan` auditing, and out-of-band credential brokering.
- **A2A (`v1.0`, `2026-03-12`, Linux Foundation `AAIF`):** Absorbed IBM BeeAI ACP; formalizes `/.well-known/agent-card.json` (`supportedInterfaces[]`, UTC ms timestamps), normative `spec/a2a.proto`, JSON-RPC 2.0 / gRPC / HTTP+JSON SSE bindings, and `enable_v0_3_compat`.
- **ACP (`v1` stable / `v2` Jul 2026 draft, Zed + JetBrains):** JSON-RPC 2.0 `stdio` (and HTTP/WS) "LSP for coding agents" (`initialize`, `session/{new,load,prompt,update,request_permission}`), natively supported by `opencode`, `claude`, `codex`, `gemini`, `Zed`, and `JetBrains`.
- **AG-UI `1.0`:** Frozen SSE/WS typed frontend stream (`RUN_STARTED`, `TEXT_MESSAGE_CONTENT`, `TOOL_CALL_{START,ARGS,END,RESULT}`, `STATE_DELTA` `RFC 6902` JSON Patch, cached token accounting).
- **IETF auth, delegation & web discovery:** `RFC 9728` (Apr 2025, PRM), `RFC 8693` (`act` delegation — informational only), **`IETF WIMSE`** (`WIT`, `WPT`, `draft-ietf-wimse-http-signature`, `draft-asor-wimse-agent-delegation-chain` cryptographic attenuation), `web-bot-auth` + `RFC 9421`, `IETF AIPREF`, `UTCP`, `llms.txt`, and `AGENTS.json` (`.well-known/agents.json`).

### Decision matrix

| Protocol / Spec                                    | Boundary                     | Decision                                    | Concrete Pattern & Revisit Trigger                                                                                                                                   |
| -------------------------------------------------- | ---------------------------- | ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ACP (`v1` / `v2` draft)**                        | Host <-> Harnesses           | **Adopt Now**                               | `stdio` JSON-RPC 2.0 behind a `HarnessSession` trait + `session/request_permission`; promote `v2` fields once finalized                                              |
| **AG-UI `1.0`**                                    | Coordinator <-> Web UI       | **Adopt Now**                               | SSE thread stream + `STATE_DELTA` (`RFC 6902` JSON Patch) aligned with `409` revisions; upgrade SSE -> WS if bidirectional UI tool interrupts require                |
| **OTel GenAI**                                     | Harnesses -> Telemetry Store | **Adopt Now (Pinned)**                      | Record `invoke_agent`, `execute_tool`, and cached tokens; pin schema while `Development`, drop compat aliases at `Stable`                                            |
| **MCP (`2026-07-28` + `2025-11-25`)**              | Agent / Sandbox <-> Tools    | **Adopt Now (Upgrade + Proxy)**             | Support header routing + MRTR while keeping compat headers; pin `tools/list` SHA-256 in an MCP proxy + Code Mode facade                                              |
| **`AGENTS.md` (AAIF)**                             | Repo -> Zone 1 Context       | **Adopt Now (Budget-Gated)**                | Enforce `<= 4 KB` repo / `<= 6 KB` global ceilings, zero `/init` tours, and `CLAUDE.md` `@AGENTS.md` checks                                                          |
| **`agentskills.io` (3-Tier)**                      | Task -> On-Demand Skills     | **Adopt Now**                               | Project-scoped Tier 1 (`<= 1,200` tok), Tier 2 (`<= 500` lines), Tier 3 scripts; route discovery to `search()` if Tier 1 passes `2,500` tok                          |
| **A2A `v1.0`**                                     | Host <-> Remote Agents       | **Bridge Now -> Full `v1.0` Phase 2**       | Map `0.3` polling subset (`enable_v0_3_compat`) to coordinator FSM; add `/.well-known/agent-card.json` + HTTP+JSON SSE in Phase 2 (when multi-host federation lands) |
| **`RFC 9728` / `8693` / `9421` / `WIMSE`**         | Auth & Hop Attenuation       | **Adopt `9728`+`8693` Now; Bridge `WIMSE`** | Enforce `RFC 9728` + `RFC 8707` audience pinning + credential brokering + `delegation_depth <= 5`; adopt `WIMSE` `WIT`/`WPT` + `RFC 9421` for multi-hop              |
| **NIST COSIS (`IR 8605`)**                         | Control Overlay              | **Bridge Controls Now; Defer Cert**         | Map deny-by-default ACLs, `ASI06`, eval gates, and human PRs to `SP 800-53` / `IR 8605`; defer cert export until Agentic SI overlay publishes                        |
| **`UTCP` / `llms.txt` / `AGENTS.json` / `AIPREF`** | Web Discovery                | **Bridge `UTCP` via Code Mode; Skip Rest**  | Model direct HTTP/CLI calls as Code Mode `.d.ts` modules; keep `llms.txt`/`AGENTS.json`/`AIPREF` on public web/docs sites only                                       |

---

## H2 2026 (Jul–Dec 2026) bleeding-edge addendum

Net-new July–December 2026 empirical papers, protocol milestones, and harness engineering updates extending the baselines above:

### 1. Empirical `SKILL.md` triad (`arXiv:2607.01456`, `2608.11888`, `2610.04832`)

- **Skill smells (`arXiv:2607.01456`, Jul 2026, UC Irvine):** Across `238` real-world skills, **`>99%`** contained persistent "skill smells" surviving across revisions.
- **Skill-induced failures (`arXiv:2608.11888`, Aug 2026, HUST/MSR/UIUC):** Across `307` failures (`125` functional, `182` efficiency regressions), **`68.8%` (`86/125`)** of functional failures stemmed from _Task-Implementation Faults_ (agents mistaking optional examples/templates for mandatory code), `19.2%` from _Artifact Misplacement_, and **`62.6%` (`114/182`)** of efficiency regressions from _Excessive Procedure_.
- **Skill evolution (`arXiv:2610.04832`, Oct 2026):** Across `2,608` revision pairs (`3,159` `SKILL.md` files), **explicit CLI commands + exact file paths** drove agent correctness while abstract stylistic prose yielded near-zero lift.
- **Practical rule:** Lint `SKILL.md` files like code — reject abstract style prose, mark examples explicitly non-normative, trim excessive procedural prose, and anchor rules to exact CLI invocations and paths.

### 2. Memory security and multi-party memory (`NeurIPS 2026`)

- **`EAL-Bench` (`arXiv:2609.01836`, Sep 2026 / NeurIPS 2026 PALM):** Demonstrates _Endogenous Authorization Laundering_ (stale unrevoked prose memory laundering unauthorized actions without any external attacker). **Rule:** Never store authorization or grants in prose memory or summaries; derive permissions exclusively from token scopes and event-sourced authorization grants.
- **`GroupMemBench` (`arXiv:2605.14498`, NeurIPS 2026) & `M` (NeurIPS 2026):** Multi-party belief updates and ambiguity break generic vector RAG; domain-typed memory schemas outperform one generic embedding store. **Rule:** Tag threaded-chat/memory records with `(speaker_id, group_scope, timestamp, superseded_by)` inside domain-typed tables.
- **`Sleep-Time Training` (`arXiv:2611.39784`, Nov 2026):** Offline async consolidation reconstructs verified trajectories and repairs steps without adding interactive turn latency — validating offline trace-mining and memory-consolidation background jobs.

### 3. Harnesses, KV routing, compaction, and immutable verifiers

- **`MoSIB` (Meta `arXiv:2609.37834`, Sep 2026):** Multi-branch recursive harness optimization paired with a dev-trained runtime router escapes single-trajectory local optima (`Meta-Harness`), beating it by **`+11.6%` on Terminal-Bench 2.0**, **`+34.8%`** relative on Olympiad math, and `+3.8%` on SWE-bench Lite. Evolve specialized router-selected task profiles rather than one monolithic prompt.
- **`Hack-Verifiable Environments` (`arXiv:2605.20744`, NeurIPS 2026):** Embeds deterministic canary/exploit traps into benchmarks to catch reward hacking inside evolution eval sandboxes.
- **`CacheScout` (`arXiv:2608.14624`, Aug 2026) & `CacheRoute` (`arXiv:2608.19677`, Aug 2026):** Agent-aware online transition scheduling over `vLLM` adds **`+10 to +18+ pp`** KV-cache hit rate (and `CacheRoute` spreads warm prefixes across multi-GPU clusters), reinforcing deterministic per-role prefix scheduling for self-hosted inference.
- **Native compaction & compaction-in-the-loop:** Anthropic **`compact-2026-09-04`** beta and **API `2026-10-21`** added signed server-side compaction blocks (deprecating SDK client-side compaction); Cursor's RL **Compaction-in-the-Loop** cut compaction error by **`-50%`**. Pass through provider-native compaction blocks alongside local Observation Masking while pinning test commands, modified paths, and invariants in structured storage outside lossy summaries.
- **Scale & shadow validation:** Anthropic **`Scion`/`Antique` (`2026-10-13`)** (`30,000+/day` merges breaking distributed Git) underscores keeping worktree/lease churn shallow and fast-pruning; Anthropic's **FDE Playbook (`2026-12-07`)** mandates shadow-mode trace runs and golden eval tickets before autonomous merges.

### 4. Late-2026 protocol milestones (Aug–Dec 2026)

- **`AG-UI v1.0` (Dec 2026):** Officially released and frozen with `0.x` compatibility, cached-token accounting, cancellation outcomes, and subagent tracking.
- **`ACP v2` Preview (`2026-11-20`):** Stabilized subagent sessions, plan ops, replay/retry rules, and client-set titles (`@agentclientprotocol/sdk/experimental/v2`).
- **`agentskills.io` & `AGENTS.md`:** Anthropic donated `agentskills.io` to Linux Foundation **AAIF on `2026-10-22`**, while `AGENTS.md` surpassed **`60,000` OSS repos**.
- **MCP, A2A & OTel GenAI:** MCP locked a **6-month cadence** in Nov 2026 (next spec **`2027-03-30`**, keeping `2026-07-28` Stateless Core stable); **A2A** joined AAIF (`Aug 2026`), published its **`v1.1` roadmap (`Sep 2026`)**, and shipped the official **`a2a` CLI (`Oct 2026`)**; `open-telemetry/semantic-conventions-genai` expanded `create_agent`, `invoke_workflow`, `plan`, **`search_memory`**, and **`upsert_memory`** spans (keeping prompt/tool bodies opt-in for PII safety).
