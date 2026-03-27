# OpenCode

## TL;DR

Worth reading if you want a clean picture of how a modern terminal agent can be configured without a lot of product cruft. OpenCode is less useful for frontier research than for implementation patterns: agent roles, tool permissions, provider abstraction, and reusable repo-local skills.

## Overall Read

Read it for harness design ideas.

Skip it if you want benchmarks, original research, or detailed eval thinking.

## Sources

### Agents

Source: [OpenCode Agents docs](https://opencode.ai/docs/agents/)

Verdict: Worth reading.

What it says:

- OpenCode splits work between primary agents and subagents.
- It ships with a built-in `build` agent, a restricted `plan` agent, and helper subagents like `general` and `explore`.
- Agents can be limited by tools, model choice, iteration count, and subagent invocation permissions.
- It also exposes hidden system agents for compaction, titles, and summaries, which is a useful tell about where product teams think the real scaling problems are.

Why it matters:

- The `plan` versus `build` split is now a common pattern because it maps directly to how humans want to supervise risk.
- The doc makes explicit that subagents are mostly a context-management tool, not magic.
- The `steps` limit is a practical cost and containment primitive more teams should copy.

Worth your time if:

- You are designing your own agent config format.
- You want concrete examples of permissioned delegation.
- You want a simple model for separating planning from execution.

### Providers

Source: [OpenCode Providers docs](https://opencode.ai/docs/providers/)

Verdict: Skim it.

What it says:

- OpenCode uses the AI SDK and Models.dev to support a large provider surface.
- Providers are configured in a project config, and credentials are managed separately.
- The system is built to swap models and endpoints without rewriting the agent harness.

Why it matters:

- This is the right architecture if you expect model churn.
- It reinforces the broader trend that the harness layer now needs to outlive any single model vendor.

Worth your time if:

- You are building a multi-model agent stack.
- You need to think through model routing or provider portability.

## What OpenCode Seems to Believe

- Agent quality comes from clean configuration, clear permissions, and lightweight decomposition.
- Planning and execution should be separate operational modes.
- Skills and subagents are reusable infrastructure, not one-off prompt hacks.

## Bottom Line

OpenCode is a useful reference implementation for agent ergonomics. It does not yet look like the place to learn deep research lessons, but it is a good place to borrow product and harness ideas.
