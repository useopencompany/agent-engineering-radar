# Agent Engineering Research Pack

Last reviewed: 2026-03-27

## TL;DR

If you only read nine things, read these:

1. [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/) for the clearest description of how an elite team is restructuring software work around agents.
2. [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop) for practical harness details instead of product copy.
3. [Building Effective AI Agents](https://resources.anthropic.com/hubfs/Building%20Effective%20AI%20Agents-%20Architecture%20Patterns%20and%20Implementation%20Frameworks.pdf?hsLang=en) for a strong systems-level map of orchestration patterns.
4. [The Coding Agent Is Dead](https://ampcode.com/news/the-coding-agent-is-dead) for the strongest argument that workflow design now matters more than agent scaffolding.
5. [How to Build an Agent](https://ampcode.com/notes/how-to-build-an-agent) for the clearest demystification of agent internals: it is a loop, not a platform.
6. [200k Tokens Is Plenty](https://ampcode.com/notes/200k-tokens-is-plenty) for the strongest pushback on "more context is always better."
7. [Droid: The #1 Software Development Agent on Terminal-Bench](https://factory.ai/news/terminal-bench) for a concrete benchmark-driven view on agent design choices.
8. [Terminal-Bench 2.0 and Harbor](https://www.tbench.ai/news/announcement-2-0) if you care about eval infrastructure more than agent UX.
9. [Goose](https://github.com/block/goose) for the cleanest MCP-native tool architecture in any open agent runtime — every extension, built-in or third-party, implements the same MCP client trait.

The current frontier is not “who has the smartest prompt.” It is:

- Better repo instructions and reusable skills
- More deliberate subagent decomposition
- Headless and asynchronous execution
- Stronger autonomy controls and permission systems
- Better eval harnesses, especially terminal-native ones
- Better context management, especially compaction and task-local context
- More legible environments so agents can inspect UI, logs, traces, and CI directly

## Main Takeaways

- OpenCode is interesting as a clean, configurable open harness. Read it for agent configuration ideas, not original research.
- Amp is the most opinionated writing in the set. Their best material is strategic and operational, especially around permissions, tools, context management, and the post-IDE workflow. New additions: "How to Build an Agent" (the loop is simpler than you think), "Models" (model routing as a design decision), "Context Management" (handoff pattern), and "200k Tokens Is Plenty" (short focused threads beat long ones).
- Claude Code and Anthropic have the best documentation on subagents and one of the clearest high-level explanations of modern agent architecture.
- Factory is strongest when it gets concrete about autonomy levels, evals, and agent-native workflows. Ignore the enterprise puff; read the technical posts.
- OpenAI currently has the best writing on harness engineering as an engineering discipline, not just an AI product feature.
- Terminal-Bench has become core infrastructure for this category. If a team is not measuring on something like it, their claims should be discounted.
- Hermes Agent (Nous Research) has the most thorough context engineering implementation in any open codebase. The frozen memory snapshot pattern (preserving prompt prefix cache by never mutating the system prompt mid-session), iterative context compression (updating summaries instead of regenerating), and background prefetch (zero retrieval latency) are all directly applicable to production agent runtimes.
- Goose (Block) is the strongest reference for MCP-native agent architecture. The decision to make `McpClientTrait` the universal tool interface means the entire extension system is interoperable by default. The MOIM pattern (ephemeral context injection from extensions), multi-layer security inspection pipeline, and declarative provider system are all worth studying.
- Pi (Mario Zechner) is the coherent counterpoint to Goose: a small TypeScript agent runtime plus a coding agent that explicitly refuses MCP, sub-agents, plan mode, and permission popups in the core, pushing everything into a typed extension layer. Worth reading for the runtime mechanics (steering/follow-up queues with drain modes, AgentMessage/LLM split, observational-vs-barrier semantics, unanimous tool termination) and for the OSS session sharing pattern that treats real coding traces as the eval set.
- Academic: the papers that genuinely changed how people build agents are ReAct, Self-Refine, Gorilla, SWE-agent (ACI), SWE-bench, Tau-bench, Lost in the Middle, and the prompt injection work (Liu et al., AgentDojo). Everything else is either upstream foundations or downstream elaboration. See [academic.md](./academic.md) for full writeups.

## Reading Order

- Start with [adjacent.md](./adjacent.md) if you want the clearest mental model of where the field is going.
- Read [claude-code.md](./claude-code.md) next for subagents, context management, and architecture patterns.
- Read [amp.md](./amp.md) for workflow, permissions, and strong product opinions.
- Read [factory.md](./factory.md) for autonomy levels, evals, and the enterprise execution model.
- Read [opencode.md](./opencode.md) for a leaner, open, highly configurable reference point.
- Read [goose.md](./goose.md) for the deepest MCP integration in any open agent runtime: unified tool interface, declarative providers, layered security, and ephemeral context injection.
- Read [pi-mono.md](./pi-mono.md) right after Goose for the deliberate counter-position: a small TypeScript runtime, no MCP in core, runtime primitives for steering and follow-up queues, and OSS session sharing as eval data.
- Read [hermes.md](./hermes.md) for the most detailed context engineering implementation in any open codebase: frozen memory snapshots, iterative compression, background prefetch.

## Files

- [adjacent.md](./adjacent.md)
- [claude-code.md](./claude-code.md)
- [amp.md](./amp.md)
- [factory.md](./factory.md)
- [opencode.md](./opencode.md)
- [hermes.md](./hermes.md)
- [goose.md](./goose.md)
- [pi-mono.md](./pi-mono.md)
- [academic.md](./academic.md)
