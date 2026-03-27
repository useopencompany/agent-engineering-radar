# Factory

## TL;DR

Factory is worth reading when it gets concrete about autonomy, evals, and workflow design. The strongest material is about `droid exec`, autonomy levels, Terminal-Bench performance, and the mechanics of agent-native development. The weaker material is generic enterprise outcome marketing.

## Overall Read

Read the technical docs and benchmark posts.

Treat customer-case numbers as directional, not scientific.

## Sources

### Agent Native Development

Source: [Agent Native Development](https://factory.ai/news/build-with-agents)

Verdict: Worth reading.

What it says:

- Factory argues that once code generation stops being the bottleneck, review and validation become the limiting factors.
- Their definition of agent-native development is that the agent runs the inner loop: gather context, plan, implement, validate, and submit a reviewable change.

Why it matters:

- This is one of the cleaner descriptions of how workflows change when agents are competent enough to own the inner loop.
- It aligns closely with what serious users are already doing in practice.

Worth your time if:

- You are trying to redesign engineering workflows rather than just add AI to an old one.

### Droid Exec

Source: [Droid Exec overview](https://docs.factory.ai/cli/droid-exec/overview)

Verdict: Must-read.

What it says:

- `droid exec` is a headless, one-shot task runner for CI, batch jobs, and scripts.
- It is read-only by default and only mutates when you raise autonomy explicitly.
- Factory designed it for composability, structured artifacts, and clear permission failures.

Why it matters:

- This is exactly where the field is moving: asynchronous, scriptable, automation-first agent execution.
- The secure-by-default stance is also stronger than most rivals.

Worth your time if:

- You are building agents into CI, issue queues, or background jobs.
- You care about one-shot execution instead of chat sessions.

### CLI Reference: Autonomy Levels

Source: [Factory CLI Reference](https://docs.factory.ai/reference/cli-reference)

Verdict: Must-read.

What it says:

- Factory exposes explicit autonomy tiers from read-only through `low`, `medium`, and `high`, with a final unsafe mode for disposable environments.
- Each level maps to a real risk envelope: safe edits, local development work, commits, push, deploy, and fully unsafe modes.

Why it matters:

- This is one of the cleanest public implementations of tiered autonomy.
- It gives users a mental model they can actually operate with.

Worth your time if:

- You are defining approval or sandbox policies.
- You want a concrete reference for autonomy UX.

### Using Linters to Direct Agents

Source: [Using Linters to Direct Agents](https://factory.ai/news/using-linters-to-direct-agents)

Verdict: Worth reading.

What it says:

- Factory argues that the best way to steer agents is often not more natural-language prompting but stronger machine-readable feedback loops.
- Linters become both guardrails and coordination infrastructure.

Why it matters:

- This is an important shift. The best agent teams increasingly rely on deterministic feedback sources instead of conversational correction.

Worth your time if:

- You want to raise reliability without building a full custom eval stack first.

### Droid on Terminal-Bench

Source: [Droid: The #1 Software Development Agent on Terminal-Bench](https://factory.ai/news/terminal-bench)

Verdict: Must-read.

What it says:

- Factory claims the right agent design can matter more than model selection.
- Their reported levers are minimalist tool design, stronger environment awareness, fast exploration, explicit planning, and support for long-running processes.
- The article is useful because it goes beyond leaderboard bragging and actually explains what changed.

Why it matters:

- This is one of the better public benchmark writeups in the category.
- Even if you discount some self-serving framing, the design lessons are strong.

Worth your time if:

- You are tuning an agent harness and need hypotheses that are specific enough to test.

### AGENTS.md Collaboration

Source: [Factory joins AGENTS.md collaboration with OpenAI](https://factory.ai/news/agents-md)

Verdict: Skim it.

What it says:

- Factory is participating in the push toward `AGENTS.md` as a shared repository instruction standard.
- The standard aims for one consistent filename and location while staying flexible across stacks and monorepos.

Why it matters:

- Repo-local instructions are becoming baseline infrastructure for coding agents.
- Standardization here lowers switching costs between tools and makes org knowledge more portable.

Worth your time if:

- You are deciding how to encode repo-specific agent instructions.

## What Factory Seems to Believe

- The future is headless and delegated.
- Autonomy should be explicit, tiered, and operable.
- Better harness design can still unlock major gains even when models are strong.
- Validation and environment instrumentation are now central product features.

## Bottom Line

Factory is strongest when it talks like a harness team and weakest when it talks like an enterprise software company. Read the docs, read the benchmark post, and largely ignore the fluff around them.
