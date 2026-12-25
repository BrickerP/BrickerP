# Yupeng Lu

AI & backend engineer at Baidu. Previously at Cookiy AI. [Commits](#selected-public-commits) · [Work with me](https://brickerp.github.io/hire/) · [X](https://x.com/trashConsumer)

<p>
<a href="https://brickerp.github.io/work/quant/"><picture>
  <source media="(max-width: 900px)" width="90%" srcset="assets/opening-minute-compact.svg">
  <img align="left" width="55%" src="assets/opening-minute.svg" alt="From the workbench: The missing opening minute. A live scan and backtest can both mistake the first minute they see for the market open. Here the 09:30 bar is missing and the first bar arrives at 09:31. Read the public trading case study.">
</picture></a>
</p>

<img src="assets/research-and-notes.svg" width="148" alt="Research &amp; notes">

### [Which tools do coding agents pick?](https://brickerp.github.io/agent-stack-index/)

<p>
<a href="https://github.com/BrickerP/agent-stack-index/blob/main/releases/2026-10/REPORT.md"><picture>
  <source media="(min-width: 901px) and (max-width: 1150px)" width="38%" srcset="assets/stack-choices-2026-10.svg">
  <img src="assets/stack-choices-2026-10.svg" width="252" alt="October 2026 pilot: 10 models, 29 categories. 12 had a settled default, 7 leaned toward one tool, and 10 were contested.">
</picture></a>
</p>

### [How well do coding agents operate real CLI tools?](https://brickerp.github.io/agent-tool-sense/)

Companion to Agent Stack Index (Tool Taste × Tool Sense). Across 6,400 real-shell sessions (10 models, 32 opaque traps), native clean_touch spans 27.8 pp (84.1% vs 56.2%); a 4-line contract + live guard lifts hygiene +7.0 pp while process lifecycle stays flat (+1.8 pp).

### [Did the assistant actually contact anyone?](https://github.com/yf0522/ai-companion-runtime/pull/57)

Following a request from a tool call to a family-visible record.

### [Can a $1,877 billing bug become a Lean 4 theorem?](https://brickerp.github.io/work/lean-ledger/)

21 machine-checked proofs on the compiled accounting binary, zero Mathlib.

<br clear="all">

[Trading architecture](https://brickerp.github.io/work/quant/architecture/) · [Lean 4 accounting core](https://brickerp.github.io/work/lean-ledger/) · [WeChat × OpenCode](https://github.com/BrickerP/wechat-opencode-bot)

[Portfolio](https://brickerp.github.io/) · [The Compute Ledger](https://brickerp.github.io/ai-usage-report/) · [Email](mailto:yplmicro@gmail.com) · [LinkedIn](https://www.linkedin.com/in/yupeng-lu-41b269454/)

## Selected public commits

- [2026-12-25 · `e1e66b1`](https://github.com/BrickerP/agent-tool-sense/commit/e1e66b1ac2ae977591473bdf2e5d524aede85727) · **Agent Tool Sense** · Publish the locked 6,400-session real-shell benchmark across 10 models, 72-session OpenCode cross-check, and 107,241-call CLI wait census.
- [2026-12-21 · `3901d7e`](https://github.com/BrickerP/ai-usage-report/commit/3901d7e81bca252179f9307df406fd85e8e37e11) · **The Compute Ledger** · Replace the Python pricing, reducer, and audit core with a pure-stdlib Lean 4 binary proving 21 invariants at build time.
- [2026-11-24 · `606645c`](https://github.com/BrickerP/wechat-opencode-bot/commit/606645c83ef9a3c1619c7a9bab9e4c7da96085a0) · **WeChat × OpenCode** · Run tasks in parallel and isolate competing edits in separate checkouts.
- [2026-11-23 · `06aeaf8`](https://github.com/BrickerP/pico-wuxia-arena/commit/06aeaf8d15650ba101a517c6ff24a1205f8f247d) · **PICO Wuxia Arena** · Track head motion independently so a head update cannot replay a hand action.
- [2026-10-20 · `bed49b7`](https://github.com/BrickerP/agent-stack-index/commit/bed49b780b4ea1b43dd3f80574c1307631ce0a66) · **Agent Stack Index** · Retest apparent wording effects against sampling noise and revise the published claims.

[Browse my commits on GitHub →](https://github.com/search?q=author%3ABrickerP+merge%3Afalse&type=commits)

## Experience

Open to full-time roles (open to relocating to SF Bay Area, onsite/hybrid) and part-time/contract (~20 h/week). US Permanent Resident, no sponsorship needed. Based in Beijing, China.

**Baidu (MeDo / 秒哒)** · Software Engineer · 2026-07 to present

19 repos, 600+ changes, 41 MCP tools.

**Cookiy AI** · AI Agent Engineer · 2025-08 to 2026-07

1,040 PRs at Cookiy.

**SMU** · Software Engineer · Feb 2024 to Jan 2026 · Los Angeles, CA

**Huawei** · Software Engineer, SPU Development · Apr 2023 to Feb 2024 · Beijing

## Skills

TypeScript/Node.js, Python, Java/Spring Boot, Lean 4, MCP, agent guardrails, evals, billing, real-time systems/LiveKit, distributed systems, Kafka, Kubernetes, AWS.

## Selected work

- [user-research-skill](https://github.com/cookiy-ai/user-research-skill) (Cookiy). End-to-end user research for AI agents. 1,577 stars.
- [cookiy-cli](https://github.com/cookiy-ai/cookiy-cli). Cookiy CLI for user research from the terminal.
- [ai-usage-report](https://github.com/BrickerP/ai-usage-report). Multi-machine AI compute ledger with a pure-stdlib Lean 4 verified accounting core.
- [agent-stack-index](https://github.com/BrickerP/agent-stack-index). What AI coding models pick when they start a project from scratch. Open data.
- [agent-tool-sense](https://github.com/BrickerP/agent-tool-sense). Companion to `agent-stack-index` (Tool Taste × Tool Sense): how cleanly 10 coding models operate real CLI tools across 6,400 sandboxed sessions. [Read the report](https://brickerp.github.io/agent-tool-sense/).
- [mcp-stdio-allowlist](https://github.com/BrickerP/mcp-stdio-allowlist). Allowlist guard for MCP stdio tool calls.
- [agent-loop-breaker](https://github.com/BrickerP/agent-loop-breaker). Trips tool-retry and sign-off dead loops in an agent run.
- [agent-event-bus](https://github.com/BrickerP/agent-event-bus). Append-only hash-chained log of agent tool calls and decisions, with replay.
- [eval-set-gate](https://github.com/BrickerP/eval-set-gate). GitHub Action that fails a PR changing prompts or model config without bumping the versioned eval set.

## Education

M.S. Mathematical Finance & FinTech, Boston University, Jan 2023. B.A. Physics, Ohio State University, 2021.
