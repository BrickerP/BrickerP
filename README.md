# Yupeng Lu

AI & backend engineer at Baidu. Previously at Cookiy AI. [Commits](#selected-public-commits) · [Work with me](https://brickerp.github.io/hire/) · [X](https://x.com/trashConsumer)

<p>
<a href="https://brickerp.github.io/work/quant/"><picture>
  <source media="(max-width: 900px)" width="90%" srcset="assets/opening-minute-compact.svg">
  <img align="left" width="55%" src="assets/opening-minute.svg" alt="From the workbench: The missing opening minute. A live scan and backtest can both mistake the first minute they see for the market open. Here the 09:30 bar is missing and the first bar arrives at 09:31. Read the public trading case study.">
</picture></a>
</p>

<img src="assets/research-and-notes.svg" width="148" alt="Research &amp; notes">

### [When should an agent stop polling?](https://brickerp.github.io/agent-progress-guard-study/)

Across 641 valid traces from 9 CLI routes, progress + ETA scored 75.7% on synthetic jobs, exact repeat 48.2%, and no guard 80.8%.

### [Which tools do coding agents pick?](https://brickerp.github.io/agent-stack-index/)

<p>
<a href="https://github.com/BrickerP/agent-stack-index/blob/main/releases/2026-10/REPORT.md"><picture>
  <source media="(min-width: 901px) and (max-width: 1150px)" width="38%" srcset="assets/stack-choices-2026-10.svg">
  <img src="assets/stack-choices-2026-10.svg" width="252" alt="October 2026 pilot: 10 models, 29 categories. 12 had a settled default, 7 leaned toward one tool, and 10 were contested.">
</picture></a>
</p>

### [Did the assistant actually contact anyone?](https://github.com/yf0522/ai-companion-runtime/pull/57)

Following a request from a tool call to a family-visible record.

### [Can a $1,877 billing bug become a Lean 4 theorem?](https://brickerp.github.io/work/lean-ledger/)

21 machine-checked proofs on the compiled accounting binary, zero Mathlib.

<br clear="all">

[Trading architecture](https://brickerp.github.io/work/quant/architecture/) · [Lean 4 accounting core](https://brickerp.github.io/work/lean-ledger/) · [WeChat × OpenCode](https://github.com/BrickerP/wechat-opencode-bot)

[Portfolio](https://brickerp.github.io/) · [The Compute Ledger](https://brickerp.github.io/ai-usage-report/) · [Email](mailto:yplmicro@gmail.com) · [LinkedIn](https://www.linkedin.com/in/yupeng-lu-41b269454/)

## Selected public commits

- [2026-12-24 · `d257b2e`](https://github.com/BrickerP/agent-progress-guard-study/commit/d257b2efbe66befc29082c6a74027ee6ed63eb2a) · **Agent Progress Guard Study** · Publish the preregistered replay data, paired outcomes and cost analysis.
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
- [agent-progress-guard-study](https://github.com/BrickerP/agent-progress-guard-study). Preregistered comparison of four polling policies. [Read the paper](https://brickerp.github.io/agent-progress-guard-study/).
- [agent-stack-index](https://github.com/BrickerP/agent-stack-index). What AI coding models pick when they start a project from scratch. Open data.
- [mcp-stdio-allowlist](https://github.com/BrickerP/mcp-stdio-allowlist). Allowlist guard for MCP stdio tool calls.
- [agent-loop-breaker](https://github.com/BrickerP/agent-loop-breaker). Trips tool-retry and sign-off dead loops in an agent run.
- [agent-event-bus](https://github.com/BrickerP/agent-event-bus). Append-only hash-chained log of agent tool calls and decisions, with replay.
- [eval-set-gate](https://github.com/BrickerP/eval-set-gate). GitHub Action that fails a PR changing prompts or model config without bumping the versioned eval set.

## Education

M.S. Mathematical Finance & FinTech, Boston University, Jan 2023. B.A. Physics, Ohio State University, 2021.
