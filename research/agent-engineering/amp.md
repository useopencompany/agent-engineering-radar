# Amp

## TL;DR

Amp is one of the few teams writing with a real point of view. Their best material is not the launch copy. It is the operational writing around permissions, tools, deep work modes, and the claim that the bottleneck has shifted from agent scaffolding to org workflow and repo legibility.

## Overall Read

Read it if you care about where coding agents are heading after the “IDE sidebar assistant” era.

Skip the thinner announcement posts. Read the manuals, permissions writing, and the strategic essays.

## Sources

### The Coding Agent Is Dead

Source: [The Coding Agent Is Dead](https://ampcode.com/news/the-coding-agent-is-dead)

Verdict: Must-read.

What it says:

- Amp argues that the current generation of coding agents is already obsolete.
- Their core claim is that frontier models are now good enough that the agent wrapper is no longer the main bottleneck.
- They say the real constraints are how teams structure codebases, permissions, and workflows for agents.
- They also explicitly move away from the editor-extension-first model toward CLI and more autonomous execution.

Why it matters:

- Even if you do not buy the full thesis, this is the cleanest articulation of the field’s directional shift.
- It explains why the serious teams now obsess over background work, orchestration, and repo hygiene.

Worth your time if:

- You want a strategic frame for the next 12 months of agent engineering.
- You are deciding whether to build for IDE interaction or delegated execution.

### Owner's Manual

Source: [Amp Owner's Manual](https://ampcode.com/manual)

Verdict: Worth reading.

What it says:

- Amp documents a serious permission model for tool use, including allow, ask, reject, and delegate-to-program decisions.
- It supports interactive CLI use and one-shot execute mode with `amp -x`.
- It treats untrusted repos and external inputs as active risk factors.
- The manual also makes clear that Amp expects agents to use standard developer tools directly, not a highly abstracted internal tool layer.

Why it matters:

- This is a practical example of “autonomy with supervision” instead of all-or-nothing approvals.
- The delegate mode is important. It means policy can live outside the agent.

Worth your time if:

- You are designing tool permissions.
- You want to understand what a serious local-agent security posture looks like.

### How We Think about Permissions

Source: [How We Think about Permissions](https://ampcode.com/permissions)

Verdict: Worth reading.

What it says:

- Amp frames permissions as a workflow choice, not just a safety checkbox.
- They show concrete rule patterns for high-autonomy, sensitive-dotfile, and custom helper setups.
- The model is simple enough for users to reason about but expressive enough for real policy.

Why it matters:

- Most agent products still treat permissions as a clumsy UX problem. Amp treats them as core harness design.
- This is one of the better public discussions of how local autonomy should actually be controlled.

Worth your time if:

- You need a practical design reference for permission systems.
- You expect your agents to operate in semi-trusted environments.

### Bring Your Own Tools

Source: [Bring Your Own Tools](https://ampcode.com/news/toolboxes)

Verdict: Worth reading.

What it says:

- Amp pushes “toolboxes” as a lighter-weight alternative to MCP servers.
- The thesis is simple: if agents repeatedly guess the wrong shell command, stop making them guess and give them a dedicated tool.
- Tools are just executables that describe themselves on startup and then execute against structured input when called.

Why it matters:

- This is the right instinct. Agent reliability often improves more from tool design than from prompt tweaking.
- It also reflects the emerging middle layer between raw shell access and heavyweight protocol integrations.

Worth your time if:

- You keep seeing agents burn time on command discovery.
- You are deciding when to use shell, MCP, or custom local tools.

### How to Build an Agent

Source: [How to Build an Agent](https://ampcode.com/notes/how-to-build-an-agent)

Verdict: Must-read.

What it says:

- A complete, working code-editing agent fits in under 400 lines of Go: an LLM, a loop, and enough tokens.
- The only three tools needed to get started are `read_file`, `list_files`, and `edit_file`.
- Models trained on contemporary data already understand tool use and select appropriate actions without being taught the concept; success depends on clear tool descriptions and a correct loop, not architectural cleverness.

Why it matters:

- This is the clearest demystification of agent internals available in public writing.
- It pushes back on the industry tendency to make agents sound complex and fragile by default.
- The implementation is simple enough that any competent engineer can read and audit it—which is exactly the posture you want before adding layers.

Worth your time if:

- You are designing or evaluating an agent runtime from scratch.
- You want a principled reference point before adopting heavier frameworks.

### Models

Source: [Models](https://ampcode.com/models)

Verdict: Worth reading.

What it says:

- Amp routes to different models by task class: large generalist models (Claude Opus 4.6, GPT-5.4) for complex reasoning, smaller models (Claude Haiku 4.5) for speed and cost, and specialized subagents (Search, Oracle, Librarian) for domain-specific subtasks like retrieval, code reasoning, and external research.
- Three named agent modes map directly onto model choices: Smart, Rush, and Deep.

Why it matters:

- Model routing is an underspecified problem for most teams. Amp's public architecture is a concrete reference for how to think about model assignment by task class.
- The specialized subagent pattern (Search, Oracle, Librarian) shows how to decompose a monolithic agent into components with different cost/latency profiles.
- This is one of the few public descriptions of a heterogeneous model fleet in production.

Worth your time if:

- You are deciding how to route work across models of different sizes.
- You want to understand the subagent specialization pattern in a real product.

### Context Management

Source: [Context Management](https://ampcode.com/guides/context-management)

Verdict: Worth reading.

What it says:

- Context is everything the model receives: messages, replies, tool calls, reasoning, system prompt, tool definitions, and environment files like AGENTS.md.
- All tokens in the window multiply with each inference call; unwanted text should be removed, not just deprioritized.
- Quality degrades with length: longer conversations increase hallucination and repeated failure rates.
- Practical controls: `@-mention` files to add context explicitly, shell mode to include terminal output, edit and restore to remove past messages, and "handoff" to distill a long thread into a focused new one.

Why it matters:

- This is one of the cleaner public explanations of what "context management" actually means operationally, not just in theory.
- The handoff pattern—distilling a long thread into a focused new one—is a concrete technique that teams rarely think about until they hit degradation.
- The framing of threads as visible context windows is directly useful for harness designers.

Worth your time if:

- You are building context compaction or summarization into an agent runtime.
- You want to explain context mechanics to a team that is new to agents.

### 200k Tokens Is Plenty

Source: [200k Tokens Is Plenty](https://ampcode.com/notes/200k-tokens-is-plenty)

Verdict: Must-read.

What it says:

- "Agents get drunk if you feed them too many tokens." Performance degrades with excess context; longer is not better.
- 200k tokens is sufficient for complex feature development when work is decomposed into short, focused threads.
- The correct pattern: one thread per discrete task, threads referencing each other via mentions rather than growing into one monolithic conversation.
- Long threads are also expensive: tokens multiply with each request, providers charge for extended contexts, and cache windows get missed during idle periods.

Why it matters:

- The field has largely assumed bigger context windows are unambiguously better. This is the clearest pushback from a team running real agents in production.
- The decompose-into-threads pattern is structurally equivalent to good software decomposition. Amp is making the case that agent work should be designed the same way.
- The cost argument is practical and often overlooked: not just performance, but actual inference spend.

Worth your time if:

- You are designing context strategy for production agents.
- You are evaluating whether to chase longer context windows or decompose tasks instead.

### User Invokable Skills

Source: [User Invokable Skills](https://ampcode.com/news/user-invokable-skills)

Verdict: Skim it.

What it says:

- Amp found that auto-invoked skills were not enough.
- They added a way for users to force the next turn to use a chosen skill.

Why it matters:

- This is a small feature with a big implication: users still know when the agent should follow a specialized playbook better than the model does.

Worth your time if:

- You are designing reusable skills.
- You care about balancing model autonomy with operator control.

### Go Deep

Source: [Go Deep](https://ampcode.com/news/deep-mode)

Verdict: Worth reading.

What it says:

- Amp introduced a `deep` mode tuned for longer, more autonomous investigations before editing.
- The model behavior they optimize for is quiet context gathering followed by deliberate execution.

Why it matters:

- This is a productized version of a real frontier pattern: different work modes need different pacing, tooling, and prompting.
- It also underlines that not every task benefits from a fast-editing assistant loop.

Worth your time if:

- You are designing multiple operating modes for different task classes.
- You want to think in terms of agent pacing, not just capability.

## What Amp Seems to Believe

- The main problem is no longer “how do I wrap a model with tools.”
- The main problem is “how do I make my engineering system legible and safe enough for autonomous work.”
- Permissions, custom tools, and non-IDE workflows are not side features. They are the product.
- A working agent is mechanically simple: an LLM, a loop, enough tokens. Complexity should be earned, not assumed.
- Context quality beats context quantity. Short, focused threads outperform long monolithic ones on performance, cost, and correctness.
- Model routing is a first-class design decision: different task classes warrant different model sizes and specializations.

## Bottom Line

Amp’s writing is sharper than most of the category. Read it less for isolated features and more for the operating thesis: the future belongs to teams that redesign workflows for agents instead of waiting for one more model upgrade. Their most underrated contribution may be the simplest: agents are not complex systems. They are a loop. The complexity you add should be justified by evidence, not by fear.
