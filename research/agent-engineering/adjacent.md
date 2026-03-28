# Adjacent Work: OpenAI, Terminal-Bench, and the Wider Frontier

## TL;DR

This is the highest-signal file in the pack. If you want to understand where agent engineering is going, read OpenAI’s recent Codex engineering posts and the Terminal-Bench material together. The theme is consistent: agent quality now depends on harness design, environment legibility, eval loops, and orchestration more than on one more prompt trick.

## Overall Read

Read this first if you are building a serious agent program.

## Sources

### Harness engineering: leveraging Codex in an agent-first world

Source: [Harness engineering](https://openai.com/index/harness-engineering/)

Verdict: Must-read.

What it says:

- OpenAI describes what changes when engineers stop being the primary code writers and start becoming spec writers, environment designers, and feedback-loop builders.
- They made app UIs, logs, metrics, traces, and worktree-specific environments directly legible to Codex.
- They also push agent-to-agent review loops and long-running autonomous execution.

Why it matters:

- This is the clearest public description of what “agent engineering” actually becomes inside a serious org.
- It reframes the problem from prompt engineering to environment and feedback engineering.

Worth your time if:

- You are trying to understand the next operating model for software teams.
- You want one post that justifies building better harnesses, not just buying better models.

### Unrolling the Codex agent loop

Source: [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop)

Verdict: Must-read.

What it says:

- OpenAI breaks down the mechanics of the local agent loop: the user, the model, the tools, and the orchestration logic between them.
- The post is narrower than the harness essay and more useful if you are implementing agent runtime behavior.

Why it matters:

- Good public writing on the actual loop is still rare.
- This is where you look when you need implementation texture instead of category slogans.

Worth your time if:

- You are building or modifying an agent runtime.

### Introducing Codex

Source: [Introducing Codex](https://openai.com/index/introducing-codex/)

Verdict: Worth reading.

What it says:

- OpenAI positions Codex as a multi-agent cloud workflow plus local CLI tooling.
- The useful part is their emphasis on parallel task execution, explicit transparency through logs and citations, and well-scoped task assignment.

Why it matters:

- This post marks the shift from “AI pair programmer” to “asynchronous engineering agent.”
- It also makes clear that local and cloud agent workflows are converging.

Worth your time if:

- You need to understand the product direction of the category, not just one harness implementation.

### A practical guide to building agents

Source: [A practical guide to building agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)

Verdict: Worth reading.

What it says:

- OpenAI offers a general framework for deciding when to use agents, how to scope them, and how to add guardrails.
- It is broader than the Codex-specific posts and less technical, but still useful as a framing document.

Why it matters:

- This is the right kind of broad primer to hand to stakeholders before they start asking for autonomous systems everywhere.

Worth your time if:

- You need a common intro doc for product, engineering, and leadership.

### Terminal-Bench Introduction

Source: [Introducing Terminal-Bench](https://www.tbench.ai/news/announcement)

Verdict: Must-read.

What it says:

- Terminal-Bench is a benchmark and harness for measuring how well agents complete complex terminal tasks.
- The benchmark includes task descriptions, Dockerized environments, oracle solutions, and verification scripts.

Why it matters:

- Terminal use is the common substrate across many serious coding agents.
- This is one of the few evaluations that measures something close to how real agent systems operate.

Worth your time if:

- You need a benchmark that looks more like deployment reality than static codegen tasks.

### Terminal-Bench 2.0 and Harbor

Source: [Terminal-Bench 2.0 and Harbor](https://www.tbench.ai/news/announcement-2-0)

Verdict: Must-read.

What it says:

- The Terminal-Bench team is pushing toward harder tasks, better verification, cloud-scale evaluation, and eventually optimization loops for SFT, RL, and prompt tuning.
- Harbor is their answer to the operational pain of running large-scale agent evals.

Why it matters:

- This is where the eval stack is going: not just scoring agents, but improving them through the same infrastructure.
- If your evaluation story does not look at least vaguely like this, it is probably too weak.

Worth your time if:

- You are building internal agent eval infrastructure.
- You care about data generation and optimization, not just leaderboard screenshots.

### Midday ai-sdk-tools: extracted agent infrastructure as open-source library

Source: [ai-sdk-tools](https://github.com/midday-ai/ai-sdk-tools) (MIT, 2k+ stars)

Verdict: Worth reading.

What it says:

- Midday, an open-source business management platform, extracted their internal AI agent infrastructure into a standalone library extending the Vercel AI SDK.
- The library ships six packages: agents (multi-agent orchestration), memory (persistent context), artifacts (typed streaming to React), store (state management), cache (tool-level caching), and devtools.
- The agents package introduces pattern-based routing via `matchOn` (strings and regex) that dispatches to specialist agents before hitting the model, cutting unnecessary LLM calls. An orchestrator agent holds a `handoffs` array for model-mediated routing when patterns don't match.
- The memory package provides a working-memory scratchpad (user preferences, learned facts) with pluggable backends (Drizzle for SQL, Upstash for Redis, in-memory for dev) and a simple 4-method provider interface.
- The artifacts package defines Zod-validated schemas that stream structured data to React hooks with progress tracking, cancellation, and error handling — a concrete answer to "how does an agent push typed data to a UI."
- Separately, Midday exposes 50+ business tools via an MCP server with granular read/write permissions, letting external agents (Cursor, Claude Desktop) operate on user data.

Why it matters:

- Pattern-based routing before LLM is a practical latency and cost optimization that most orchestration frameworks ignore. It sits between hard-coded routing and full LLM triage.
- The working-memory scratchpad is a simpler, production-tested alternative to MemGPT-style paging. It shows that basic key-value persistence across sessions covers most real agent memory needs.
- Typed artifact streaming solves a gap the radar hasn't covered: how agents deliver structured, progressive results to a frontend. Zod schemas as the contract between agent and UI is a clean pattern.
- MCP-as-product-API (not just MCP-as-dev-tool) is an emerging pattern where products expose their domain as tool surfaces for external agents. Midday's 50+ tools with permission scoping is one of the more complete public examples.

Worth your time if:

- You are building agent orchestration and want a reference for routing strategies below full LLM triage.
- You need patterns for agent-to-UI data streaming beyond plain text.
- You are evaluating MCP as an integration surface for your own product.

## Cross-Cutting Themes

- Harnesses are becoming products in their own right.
- Repo instructions and skills are standardizing.
- The terminal remains the default action surface because it is powerful, inspectable, and sandboxable.
- The next quality gains come from better tools, better feedback loops, and better environment instrumentation.
- Benchmarks are shifting from “measure a task” to “measure, inspect, optimize, repeat.”

## Bottom Line

The frontier has moved from “can the model code” to “can the system around the model make coding reliable.” The best reading in this category now comes from teams willing to talk about harnesses, evals, permissions, and environment design in uncomfortable detail.
