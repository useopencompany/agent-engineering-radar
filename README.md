# Agent Engineering Radar

Most writing about AI agents is either theory with no operating value or demos that fall apart under real workload. This is a filter.

We track the papers, posts, and implementation patterns that actually help teams build better agents. Every entry earns its place by answering one question: does this change how you design, ship, or evaluate a system?

Maintained by [Open Company](https://github.com/useopencompany) and contributors.

---

## What we've found so far

A few things that kept showing up across sources and held up:

**Tool design beats prompt engineering.** The [SWE-agent paper](https://arxiv.org/abs/2405.15793) showed that a small set of purpose-built tools (search, view, edit, run) outperforms giving agents raw shell access. Before you touch the prompt, check whether your tools are built for agent ergonomics, not human ergonomics.

**Short, focused contexts work better than long ones.** [Amp puts it plainly](https://ampcode.com/notes/200k-tokens-is-plenty): agents get drunk on too many tokens. [Research confirms](https://arxiv.org/abs/2307.03172) that performance drops when relevant information is buried in the middle of a long context. Design for quality, not capacity.

**The bottleneck has shifted.** Frontier models are capable enough that the scaffolding around them is now the main constraint. The teams seeing the biggest gains are redesigning workflows, permission systems, and repo structure for agents, not waiting for the next model upgrade.

**Retrieve tool documentation at inference time; don't rely on model weights.** API schemas change. Model weights don't. [Gorilla](https://arxiv.org/abs/2305.15334) showed that RAG over current API docs cuts hallucinated function calls. If your agent selects tools based on training data, you're already behind.

**The real threat is indirect prompt injection.** The primary attack surface for deployed agents isn't user input. It's tool outputs. A malicious web page or document can inject instructions into an agent's context mid-task. [Simple defenses don't hold](https://arxiv.org/abs/2310.12815). Design with minimal privilege and human review on high-stakes actions.

**Evals need to be executable.** LLM-judged evals are noisier than test-suite or functional-check evaluations. If you can't write a verifier, you're probably not measuring the right thing.

---

## Start here

If you only read a few things:

- [Harness engineering at OpenAI](https://openai.com/index/harness-engineering/) — the clearest description of what agent engineering actually looks like inside a serious org
- [How to Build an Agent (Amp)](https://ampcode.com/notes/how-to-build-an-agent) — a working code-editing agent in under 400 lines. It's a loop, not a platform.
- [SWE-agent: Agent-Computer Interfaces](https://arxiv.org/abs/2405.15793) — why ACI design, not model capability, drove the biggest performance gains on SWE-bench
- [Lost in the Middle](https://arxiv.org/abs/2307.03172) — context position effects every practitioner needs to know about
- [The Coding Agent Is Dead (Amp)](https://ampcode.com/news/the-coding-agent-is-dead) — where the field is heading, argued clearly

---

## Coverage

Two tracks, with overlap where it matters.

**Agent engineering** — the parts of agent systems that usually break first:

- Architecture and orchestration — harness design, subagent decomposition, multi-agent coordination
- Tool use and structured outputs — ACI design, function calling, error recovery
- Planning and reasoning loops — ReAct, Reflexion, Self-Refine, tree search
- Evaluation and reliability — SWE-bench, Tau-bench, WebArena, executable evals
- Safety, permissions, and guardrails — prompt injection, sandboxing, permission models

**Context engineering** — the merging property across every serious agent system we have looked at. Agents are how work gets done; context is what the model sees when it does it. Most "agent bugs" are actually context bugs.

- Retrieval architecture — BM25/vector/rerank fusion, contextual retrieval, query expansion, chunking
- Memory systems — working memory, long-term memory, user modeling, session lineage
- Context compaction — summarization, pruning, handoff formats, information preservation
- Prompt caching — prefix cache strategy, breakpoint placement, frozen snapshots
- Context window economics — token budgets, position effects, minimum-viable context
- Indirect prompt injection — detection, sandboxing, minimum-privilege defenses

### Research files

**Agent engineering** ([index](research/agent-engineering/README.md))

| File | What's in it |
|---|---|
| [adjacent.md](research/agent-engineering/adjacent.md) | OpenAI Codex, Terminal-Bench — harness engineering and eval infrastructure |
| [amp.md](research/agent-engineering/amp.md) | Permissions, tools, context management, and Amp's strategic writing |
| [claude-code.md](research/agent-engineering/claude-code.md) | Claude Code docs, subagents, Anthropic architecture |
| [factory.md](research/agent-engineering/factory.md) | Droid, autonomy tiers, AGENTS.md, linter-as-feedback |
| [opencode.md](research/agent-engineering/opencode.md) | Lean open harness design, providers, config patterns |
| [hermes.md](research/agent-engineering/hermes.md) | Frozen memory snapshots, iterative compression, background prefetch, prompt injection hardening |
| [goose.md](research/agent-engineering/goose.md) | MCP-native tool architecture, declarative providers, layered security pipeline, MOIM context injection |
| [pi-mono.md](research/agent-engineering/pi-mono.md) | Steering/follow-up queues, AgentMessage/LLM split, deliberate refusal of MCP, session trees, OSS session sharing |
| [academic.md](research/agent-engineering/academic.md) | 21 papers with opinionated writeups — what held up, what didn't |

**Context engineering** ([index](research/context-engineering/README.md))

| File | What's in it |
|---|---|
| [qmd.md](research/context-engineering/qmd.md) | Context trees, position-aware RRF/rerank blend, minimal MCP surface, HTTP transport for model warmth |

---

## Editorial standard

Every entry needs a concrete claim, evidence from real use or evaluation, and clear limitations. Entries that sound smart but don't survive contact with a real system don't belong here.

---

## Contributing

Open an issue or PR with a resource that changed your mind or improved your system. Include what it claims, why it matters in practice, and where it breaks.

## License

[MIT](LICENSE)
