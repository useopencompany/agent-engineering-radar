# Goose (Block)

## TL;DR

Goose is Block's open-source agent runtime built in Rust with an Electron desktop frontend. Its defining architectural decision is that every tool source — compiled-in platform tools, spawned subprocesses, remote servers — implements the same MCP client trait. The result is a system where any MCP server works as a Goose extension with zero adapter code. The other standout patterns are a declarative provider system (add an LLM provider with a JSON file, no Rust), a multi-layer tool security pipeline, and a MOIM system that injects ephemeral extension context into the conversation without polluting stored history.

## Overall Read

Read the implementation if you care about MCP-native tool architecture, multi-provider abstraction, or agent security inspection pipelines. Goose is one of the few agent runtimes where MCP is not bolted on — it is the tool abstraction layer itself.

Skip it if you are looking for novel context engineering or memory architecture. Goose's context compaction is functional but not as sophisticated as Hermes. Its strength is the extension and provider system, not the context pipeline.

## Source

Source: [Goose](https://github.com/block/goose) — open-source codebase by Block (v1.30.0 at time of review)

Verdict: Must-read for tool architecture and MCP integration. Worth reading for provider abstraction and security patterns.

## Key Patterns

### Everything Is MCP

What it does:

- Every tool source implements `McpClientTrait`: `list_tools()`, `call_tool()`, `list_resources()`, `read_resource()`, `list_prompts()`, `get_prompt()`, `subscribe()`, `get_moim()`.
- Four extension types all conform to this interface: **Platform** (compiled into the binary, no wire protocol), **Stdio** (spawns external process, stdin/stdout MCP transport), **Builtin** (bundled MCP servers in `crates/goose-mcp/`), and **Sse** (deprecated, SSE transport).
- Platform extensions include the core toolset: `developer` (shell, write, edit, tree), `analyze` (tree-sitter code analysis for 9 languages), `todo`, `apps`, `chatrecall`, `summon` (subagents), `orchestrator` (multi-agent), `extensionmanager` (runtime extension discovery).
- Tool calls are prefixed with the extension name (e.g., `developer__shell`) unless the extension is marked `unprefixed_tools: true`.

Why it matters:

- This is the cleanest MCP integration in any open agent runtime. There is no separate "tool" abstraction alongside MCP — MCP *is* the tool abstraction. Adding a tool means implementing an MCP server, period.
- Platform extensions get the performance benefit of in-process Rust execution while third-party extensions get full MCP interop. Same interface, different transport.
- The `ExtensionManager` itself is an extension (`extensionmanager`), which means the agent can discover, enable, and disable tools at runtime through the same MCP interface it uses to call them.

Worth your time if:

- You are designing a tool system and debating whether to build a custom abstraction or adopt MCP as the primary interface.
- You want a reference implementation for MCP client architecture that handles stdio, HTTP, and in-process tools uniformly.

### Declarative Provider System

What it does:

- Hard-coded Rust providers (~20+) each implement the `Provider` trait with one key method: `stream()`. Format adapters in `providers/formats/` handle serialization for Anthropic, OpenAI, Google, Bedrock, Ollama, and other API shapes.
- Declarative providers are JSON config files specifying an `engine` (OpenAI, Ollama, or Anthropic compatible), base URL, API key env var, and model list. Cerebras, DeepSeek, Groq, Mistral, and others are defined this way — no Rust code.
- Users can drop custom provider JSONs into `~/.config/goose/custom_providers/` to add any compatible API.
- A canonical model registry maps model names across providers to normalized representations with known context limits and costs, enabling provider-agnostic model selection.

Why it matters:

- The three-tier approach (hard-coded Rust, declarative JSON, user-custom JSON) gives a clear upgrade path: start with a JSON config, graduate to a Rust implementation only if you need custom behavior.
- The canonical model registry solves a real problem: the same model (e.g., Claude Sonnet) has different names, context limits, and cost structures across providers. Normalizing this lets the agent loop make informed decisions about compaction thresholds and token budgets without per-provider logic.

Worth your time if:

- You are building a multi-provider agent and want a clean abstraction that handles format differences without leaking provider-specific logic into the agent loop.

### Multi-Layer Tool Security Pipeline

What it does:

- Before any tool executes, `ToolInspectionManager` runs four inspectors in sequence: `PermissionInspector` (checks GooseMode: Auto/Approve/SmartApprove/Chat), `SecurityInspector` (adversary and injection detection), `EgressInspector` (monitors outbound network access), `RepetitionInspector` (catches stuck agent loops).
- Results are categorized into approved, needs_approval, or denied. Tools needing approval emit `ActionRequired` events and block until the user confirms.
- Stdio extension processes have a blocklist of 31 security-sensitive environment variables (`PATH`, `LD_PRELOAD`, `DYLD_INSERT_LIBRARIES`, etc.) that are never forwarded, preventing DLL/library injection through extension env vars.
- GooseMode controls the overall permission model: Auto (approve everything), Approve (confirm every tool), SmartApprove (only flag sensitive tools), Chat (no tools, conversation only).

Why it matters:

- Most agent runtimes treat tool permissions as a single gate (allow/deny). Goose's pipeline approach means you can layer different security concerns independently: permission policy, adversarial input detection, network egress monitoring, and loop detection each have their own inspector.
- The env var blocklist for subprocess extensions is a defense that most runtimes miss entirely. A malicious MCP server config could inject `LD_PRELOAD` to load arbitrary code into every subprocess the agent spawns. Goose blocks this by default.
- The repetition inspector catches a failure mode that other runtimes handle poorly: an agent stuck in a loop calling the same tool with the same arguments. Instead of burning tokens until the context limit, it breaks the cycle.

Worth your time if:

- You are designing a permission system for agent tool execution and want a reference for layered inspection.
- You run third-party MCP servers and care about subprocess security.

### MOIM (Model-Oriented Information Multiplexer)

What it does:

- Extensions can inject real-time context into the conversation via `get_moim()`. The `collect_moim()` function in `agents/moim.rs` gathers this context from all active extensions.
- MOIM content is injected as a synthetic user message positioned just before the last assistant message in the conversation history.
- This context influences the LLM's next response but is *not* stored in the persistent session history.

Why it matters:

- Extensions often have state that the agent should know about but that doesn't belong in the conversation record: current file contents, tool availability changes, environment state. MOIM provides a clean injection point for this ephemeral context.
- The positioning (before the last assistant message) ensures the model sees the context as recent and relevant without it appearing as a user utterance in the conversation flow.
- Because MOIM is collected fresh on each turn, stale context is automatically dropped. There is no cache invalidation problem.

Worth your time if:

- You have extensions or tools that need to inject context into the agent's reasoning without permanently altering the conversation history.

### Agent Loop and Context Management

What it does:

- `Agent::reply_internal()` (~2,500 lines) runs a loop of up to 1,000 turns: stream LLM response, categorize tool calls (frontend vs. backend), run security inspection, execute approved tools in parallel via `FuturesUnordered`, push results into conversation, loop back.
- Context compaction triggers at 80% of the model's context limit. The agent summarizes conversation history using the LLM and replaces it with a compressed version. Also triggers on `ContextLengthExceeded` errors with up to 2 retry attempts.
- Background tool-pair summarization runs concurrently: old tool call + result pairs are summarized to reclaim tokens without blocking the main loop.
- A separate planning mode exists (`prompts/plan.md`) that produces a step-by-step plan or asks clarifying questions, then feeds the plan as a user message to a fresh executor conversation.

Why it matters:

- The parallel tool execution via `FuturesUnordered` is a practical optimization most agent runtimes skip. When the LLM returns multiple tool calls, executing them concurrently can significantly reduce wall-clock time.
- Background tool-pair summarization is a lighter-weight alternative to full context compaction. It targets the highest-token-cost items (tool results, which are often verbose) without summarizing the entire conversation.
- The planning mode's approach — generate a plan in one conversation, execute in a fresh one — prevents the planning context from consuming tokens during execution.

### Subagent and Multi-Agent System

What it does:

- The `summon` extension's `delegate` tool spawns isolated sub-agent sessions. Each sub-agent gets its own `Agent` instance, session, and can run synchronously or asynchronously with background task tracking.
- The `orchestrator` extension provides higher-level multi-agent management: list active sessions, start new agents, send messages between them, interrupt running agents.
- Session types include User, Scheduled, SubAgent, Hidden, Terminal, Gateway, and Acp — each with different lifecycle semantics.

Why it matters:

- Two-level agent spawning (summon for simple delegation, orchestrator for coordination) mirrors how teams actually decompose work: most tasks need a single sub-agent, but complex workflows need a coordinator.
- The Acp session type and the `crates/goose-acp` crate suggest Block is building toward an agent-to-agent communication protocol beyond MCP, with dedicated providers (`claude_acp`, `codex_acp`, `copilot_acp`) that wrap other agent runtimes as Goose providers.

Worth your time if:

- You are designing multi-agent coordination and want a reference for session isolation and agent lifecycle management.

### Recipe System

What it does:

- Recipes are YAML workflow definitions with `instructions` (system prompt), `prompt` (initial user message), `extensions` (tool configuration), `settings` (provider, model, temperature), `parameters` (typed inputs with template substitution), `response` (JSON schema for structured output), and `sub_recipes` (composition).
- Parameters support types: String, Number, Boolean, Date, File, Select. Template syntax is `{{ parameter_name }}` in prompts and instructions.
- Sub-recipes allow composition: a recipe can reference other recipes by path with value mappings.

Why it matters:

- Recipes are Goose's answer to the question "how do you make agent workflows reproducible." A recipe captures everything needed to re-run a workflow: which extensions to load, what provider to use, what to ask, and what output format to expect.
- The sub-recipe composition model means complex workflows can be built from smaller, tested pieces — similar to how shell scripts compose smaller commands.

## What Goose Seems to Believe

- MCP should be the universal tool interface, not a feature bolted onto a custom abstraction. If you commit to MCP at the architecture level, you get ecosystem compatibility for free.
- Provider diversity is a design constraint, not a nice-to-have. The system should make it trivial to add new LLM providers without touching core code.
- Tool security is a pipeline problem, not a gate. Multiple independent inspectors catch different failure modes.
- Extensions should be able to influence the agent's reasoning without permanently altering the conversation. Ephemeral context injection (MOIM) is a distinct capability from memory.
- Agent workflows should be declarative and composable. Recipes capture the full configuration needed to reproduce a run.
- Agent-to-agent communication (ACP) is the next layer above tool use (MCP). The two protocols serve different purposes and both are needed.

## Bottom Line

Goose is the strongest reference implementation for MCP-native agent architecture in any open codebase. The decision to make `McpClientTrait` the universal tool interface — not an adapter layer — means the entire extension system is interoperable by default. The declarative provider system and multi-layer security pipeline are well-executed but less novel. The MOIM pattern (ephemeral context injection from extensions) is genuinely interesting and underexplored elsewhere. If you are building an agent runtime and debating how deeply to integrate MCP, Goose is the case study for going all the way.
