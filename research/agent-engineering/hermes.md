# Hermes Agent (Nous Research)

## TL;DR

Hermes is an open-source agent runtime with some of the most thorough context engineering in any public codebase. The standout patterns are a frozen memory snapshot that preserves prompt prefix cache across turns, iterative context compression that updates summaries instead of regenerating them, and background prefetch that eliminates retrieval latency. Most of this is invisible at the product level but directly impacts token cost and reliability at scale.

## Overall Read

Read the implementation if you care about context window economics, memory architecture, or prompt caching strategy. Hermes solves problems that most agent teams will hit eventually but few have documented solutions for.

Skip it if you are looking for novel agent UX or workflow design. Hermes is strongest below the surface: plumbing, not product.

## Source

Source: [Hermes Agent](https://github.com/NousResearch/hermes-agent) — open-source codebase by Nous Research

Verdict: Must-read for context engineering. The implementation is more instructive than most papers on the topic.

## Key Patterns

### System Prompt Slot Architecture

What it does:

- System prompts are assembled from 7 ordered slots: identity, skills index, context files, platform hints, behavioral guidance, tool index, and memory.
- Each slot is independently sourced and composed by `AIAgent._build_system_prompt()`.
- Context files use priority-based discovery: `.hermes.md` > `AGENTS.md` > `CLAUDE.md` > `.cursorrules`. Only one type loads. This prevents double-injection when a project has multiple context file formats.

Why it matters:

- Slot-based composition makes the system prompt auditable and testable. You can reason about each piece independently.
- The priority-based context discovery is a practical solution to a real problem: projects increasingly have context files for multiple agent runtimes, and loading all of them wastes tokens and creates contradictions.

### Frozen Memory Snapshot

What it does:

- Memory injected into the system prompt is frozen at session start. Mid-session memory writes update live state (visible in tool responses) but never modify the system prompt.
- Two parallel states: `_system_prompt_snapshot` (immutable, used for caching) and `memory_entries` / `user_entries` (live, mutated by tool calls).

Why it matters:

- This directly preserves Anthropic's prompt prefix cache across all turns in a session. Without it, any memory write would invalidate the cache and force re-processing of the entire system prompt on the next turn.
- The cost implications are significant: ~75% input token savings on multi-turn conversations, combined with their cache breakpoint strategy (system prompt + last 3 messages).

Worth your time if:

- You are building on Anthropic's API and care about prompt caching.
- You have agents that write to memory mid-session and are paying for cache misses without realizing it.

### Iterative Context Compression

What it does:

- Triggers at 50% of context window capacity. Four phases: prune old tool results (cheap, no LLM), protect head (system prompt + first exchange), protect tail by token budget (~5% of context, capped at 12K), summarize middle via auxiliary LLM.
- The summary uses a structured handoff format: Goal, Constraints & Preferences, Progress (Done / In Progress / Blocked), Key Decisions, Relevant Files, Next Steps, Critical Context.
- On subsequent compressions, the previous summary is preserved and updated, not regenerated from scratch. Items move from "In Progress" to "Done."

Why it matters:

- Regenerating summaries from scratch loses information with each compression cycle. Iterative updates prevent this drift.
- The structured handoff format gives the model a reliable scaffold to reason about what happened before compression.
- Tool/result pair integrity is maintained after compression: orphaned results get removed, orphaned calls get stub results. This prevents API rejections from providers that require matched pairs.

Worth your time if:

- You are building context compaction and have noticed information loss across compression cycles.
- You are handling long sessions where multiple compressions are expected.

### Three-Layer Memory System

What it does:

- Layer 1: Curated local memory (`MEMORY.md` at 2,200 chars, `USER.md` at 1,375 chars) with `§` delimiters. Operations: add, replace (substring match), remove.
- Layer 2: Session database (SQLite with FTS5). Full conversation transcripts, session lineage via `parent_session_id`, rich metadata (token counts, costs, tool usage).
- Layer 3: Honcho cloud memory. AI-native user modeling with three access levels: fast (profile card), medium (semantic search), expensive (dialectic — runs its own LLM). Write frequency modes: async (background, zero blocking), per-turn, per-session, or every N turns.

Why it matters:

- Each layer trades off latency, cost, and richness differently. Most agent memory systems pick one approach. Hermes lets you use all three, with the cheap local layer handling the common case and the expensive cloud layer reserved for deeper reasoning about user state.
- The memory guidance prompt frames memory as "reduce future user steering" rather than "store facts." This produces higher-quality entries because it orients the model toward what actually matters: preventing repeated corrections.

### Background Prefetch

What it does:

- Context retrieval (via Honcho) fires at the end of each turn in a background thread. By the time the next user message arrives, the data is cached and available via `pop_context_result()`.

Why it matters:

- Zero retrieval latency at query time. The agent never blocks waiting for external context.
- This is a simple pattern but rarely implemented. Most agent systems retrieve context synchronously after the user message arrives, adding visible latency to every turn.

Worth your time if:

- Your agent retrieves external context (RAG, tool state, user profiles) and you want to eliminate the latency cost.

### Platform-Specific Behavioral Injection

What it does:

- Platform hints are natural language descriptions injected into the system prompt based on the runtime environment. Examples: cron jobs get "execute fully and autonomously, do not ask questions"; WhatsApp gets "keep responses concise, no markdown"; Discord gets channel-appropriate behavior.

Why it matters:

- Behavior is shaped by context description, not feature flags or conditional code paths. The same agent code runs everywhere; only the prompt changes.
- The cron hint is particularly well-designed: it prevents the agent from asking clarifying questions when no human is present, which is a common failure mode for agents running in scheduled or headless contexts.

### Prompt Injection Hardening

What it does:

- Regex patterns detect common injection attempts in context files: "ignore previous instructions," deception patterns, HTML comment injection.
- Invisible Unicode detection catches zero-width character attacks.
- Blocked content is replaced with `[BLOCKED: {filename} contained potential prompt injection]`.

Why it matters:

- Any agent that loads external documents into its context is exposed to indirect prompt injection. Hermes treats this as a non-negotiable baseline, not an optional hardening step.
- The approach is pragmatic: regex-based detection is imperfect but catches the common attacks cheaply. Combined with minimal privilege and human review on high-stakes actions, it is a reasonable defense-in-depth layer.

### Smart Command Approval

What it does:

- An auxiliary LLM reviews flagged shell commands before execution. The prompt explicitly tells it to expect false positives and to APPROVE if clearly safe, DENY if genuinely dangerous, ESCALATE if uncertain.

Why it matters:

- Reduces approval fatigue. Pattern-matching alone over-flags safe commands. Using a model as a security reviewer lets the system distinguish `rm -rf /tmp/build_cache` from `rm -rf /`.

## What Hermes Seems to Believe

- The system prompt is an assembly problem, not a writing problem. Composition from well-defined slots beats a monolithic prompt.
- Cache efficiency is a first-class design goal. Architectural decisions (frozen snapshots, breakpoint strategy) should be made with prompt caching in mind.
- Context compression is iterative, not one-shot. Summaries should be updated, not regenerated.
- Memory quality comes from framing, not from storage capacity. "Reduce future friction" produces better entries than "remember everything."
- Retrieval latency is a solvable problem. Prefetch eliminates it without complexity.
- Every document entering the context window is a potential attack vector. Scan everything.

## Bottom Line

Hermes is not the flashiest agent runtime, but it may be the most carefully engineered context pipeline in any open codebase. The frozen snapshot pattern alone is worth studying — it is the kind of optimization that saves real money at scale and is easy to miss if you are not thinking about prompt caching. The iterative compression and background prefetch patterns round out a system that takes context economics seriously. If you are building an agent that runs long sessions, handles external documents, or needs to work across multiple platforms, Hermes has solved several of the problems you will hit.
