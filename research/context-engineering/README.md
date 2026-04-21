# Context Engineering Research

Last reviewed: 2026-04-20

Context engineering is the sibling track to agent engineering. Agents are how work gets done; context is what the model sees when it does the work. As frontier models have gotten more capable, the biggest remaining performance and cost levers sit in this layer: what goes into the window, in what order, how it gets compressed, where it gets cached, and how it gets retrieved. Most "agent bugs" are actually context bugs.

This track covers the design patterns, implementations, and research that move the needle on retrieval quality, memory architecture, context compaction, prompt caching, and indirect prompt injection. It is adjacent to agent engineering but worth tracking separately because the failure modes and the literature are different.

## TL;DR

- **Retrieval is still the most underspecified part of the stack.** Hybrid search (BM25 + vector + rerank) is now table stakes. The interesting work is in how the results get framed for the model: contextual metadata, typed sub-queries, position-aware fusion.
- **Memory is an architecture problem, not a storage problem.** Most "agent memory" wins come from deciding what *not* to persist, how to frame entries for future models, and how to avoid cache invalidation — not from choosing a vector DB.
- **Compaction beats bigger windows.** Iterative summary updates outperform regeneration, and short focused threads outperform long ones regardless of the model's advertised context length.
- **Caching is architectural.** Prompt prefix caching saves real money but is destroyed by any mid-session mutation of the system prompt. Design around it or pay for it.
- **Indirect prompt injection is a context problem.** Any document entering the window is a potential attack surface. Treat retrieval outputs, tool results, and external files as untrusted input.

## What This Track Covers

- Retrieval architecture — BM25/vector/rerank fusion, contextual retrieval, query expansion, chunking strategy
- Memory systems — working memory, long-term memory, user modeling, session lineage
- Context compaction — summarization, pruning, handoff formats, information preservation across cycles
- Prompt caching — prefix cache strategy, breakpoint placement, frozen snapshots, cache-aware composition
- Context window economics — token budgets, position effects, attention decay, minimum-viable context
- Indirect prompt injection — detection, sandboxing, minimum-privilege defenses

## Editorial Standard

This space attracts a lot of low-signal content. To keep the bar high, entries need to meet **all four** of these criteria:

1. **Concrete implementation or deployable pattern.** Not "here is an architecture diagram." Either shipping code, a specific algorithm with pseudocode, or a pattern with enough detail to implement. Theory without an implementation path does not belong here.
2. **Measurable or observable impact.** Token cost, latency, retrieval quality, cache hit rate, or user-visible behavior change. "It feels better" is not evidence. If a pattern has no reported numbers, say so explicitly and note what would need to be measured.
3. **Clear scope and limits.** What problem it solves, what it does not solve, where it breaks. RAG posts that generalize beyond their actual domain get cut.
4. **Evidence of real use.** Shipped in production, deployed on a real corpus, or evaluated on a non-trivial benchmark. A paper with a toy eval is lower signal than a running codebase handling actual traffic.

Things we will **not** include, even if they are popular:

- Generic "how RAG works" posts with no novel claim
- Memory frameworks that are thin wrappers over a key-value store
- Vendor pages selling a vector database
- Contextual retrieval writeups that do not measure retrieval improvement
- Prompt caching explainers that do not discuss the real constraints (mutation, ordering, size)

## Reading Order

Start with what is already in `agent-engineering/` that covers context directly:

- [hermes.md](../agent-engineering/hermes.md) — the deepest open-source context engineering implementation. Frozen memory snapshots (preserving prompt prefix cache), iterative compression, background prefetch. Read this first.
- [academic.md](../agent-engineering/academic.md) — sections on Lost in the Middle, contextual retrieval, Gorilla (tool doc retrieval), and indirect prompt injection (Liu et al., AgentDojo).

Then read the files in this directory:

- [qmd.md](./qmd.md) — local-first hybrid search with context trees, position-aware fusion, and an agent-facing MCP surface. The clearest public reference for "how to build a retrieval tool that agents can actually use well."

## Files

- [qmd.md](./qmd.md)

## How This Track Relates to Agent Engineering

The two tracks overlap at the seams:

- Harness design (agent) determines how context gets assembled. Context engineering determines what goes into each slot.
- Tool design (agent) determines what actions are available. Context engineering determines how tool results get framed, stored, and retrieved later.
- Evaluation (agent) measures end-to-end task completion. Context engineering needs its own evals: retrieval recall, compression fidelity, cache hit rate, injection resistance.

Where a resource sits in both worlds (e.g., Hermes), we keep it in its primary track and link across. The goal is not clean separation but legible coverage.

## Bottom Line

Every serious agent team eventually hits a context problem: the window fills up, retrieval drags in noise, the cache keeps invalidating, or an injected instruction slips through. The patterns that solve these problems are specific and boring and rarely on the model-release changelog. This track is where we track them.
