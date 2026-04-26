# Pi (Mario Zechner)

## TL;DR

Pi is a TypeScript monorepo containing a small agent runtime (`pi-agent-core`), a unified multi-provider LLM library (`pi-ai`), and a deliberately minimal terminal coding agent (`pi-coding-agent`) by Mario Zechner. The runtime is small enough to read in an afternoon — the whole agent loop fits in 683 lines — and the design choices are unusually legible. The patterns worth stealing are first-class steering and follow-up message queues with explicit drain modes, an `AgentMessage` / LLM-message split with a single conversion boundary so app-level types never leak into the model's view, an explicit observational-vs-barrier split between the low-level loop and the stateful `Agent` class, a per-tool sequential override that escalates to the whole batch, and a unanimous-only termination rule for batched tool calls. The coding-agent layer is the foil to Goose: where Goose makes MCP the universal tool interface, Pi explicitly opts out — no MCP, no sub-agents, no plan mode, no permission popups in the core, with everything pushed into a TypeScript extension system distributed via npm or git. The monorepo also encourages publishing real OSS coding sessions to Hugging Face as training and eval data, an underused alternative to leaderboard chasing.

## Overall Read

Read it if you are building an agent runtime in TypeScript and want a small, opinionated reference for tool execution semantics, runtime control surfaces (steering, abort, follow-up), and the AgentMessage abstraction. The code is short, the README is unusually precise about contracts, and the philosophy is stated outright rather than implied.

Read it if you are deciding how deeply to commit to MCP. Goose and Pi are the two cleanest published positions: total commitment versus deliberate refusal. Reading both is the fastest way to form a real opinion.

Skip it if you want a production-grade agent platform. Pi is a single-author project, eight months old, on version 0.70.x. The patterns are clear; the maturity claims are not.

## Source

Source: [badlogic/pi-mono](https://github.com/badlogic/pi-mono) — MIT, TypeScript, 40k+ stars, 4.7k+ forks, created August 2025, active April 2026. Author: Mario Zechner ([badlogic](https://github.com/badlogic), creator of libgdx). Agent runtime documented from `packages/agent` at v0.70.2.

Verdict: Worth reading. Not a must-read. Specifically valuable for runtime mechanics and as a coherent counterpoint to MCP-native architectures.

Caveats up front:

- Eight months old, single author, v0.70.x. The patterns are stable; the surface is not.
- Star count partly reflects the author's prior reputation in the games and JVM communities, not independent validation of the agent work.
- No published evals against Terminal-Bench, SWE-bench, or similar. Quality claims are architectural.
- The agent-core package itself is small. Most of the interesting opinions live in the coding-agent layer and the README contracts, not novel research.

## Key Patterns

### Steering and Follow-up Queues With Explicit Drain Modes

What it does:

- The `Agent` class exposes two queues as first-class primitives. `agent.steer(message)` injects a message that runs *after the current assistant turn finishes its tool calls but before the next LLM call*. `agent.followUp(message)` queues a message that only fires *when the agent would otherwise stop*. Both are durable across tool execution.
- Each queue has a `mode`: `"one-at-a-time"` (default) drains the head and waits for the response before draining the next, `"all"` drains the entire queue into the next turn. The mode is mutable at runtime via `agent.steeringMode = ...`.
- The runtime polls `getSteeringMessages()` after every `turn_end`, and only checks `getFollowUpMessages()` when the steering queue is empty and the assistant has stopped emitting tool calls. The pi coding-agent CLI binds Enter to steer and Alt+Enter to follow-up, so the queue is the user's natural interface during a long run.

Why it matters:

- Most agent loops only support "wait for completion, then send the next message." That collapses two distinct user intents into one. Steering ("I see what you are doing, change course now") and follow-up ("when you finish, also do this") have different urgency, different timing, and different ergonomics.
- Promoting them to runtime primitives removes a class of glue code that almost every serious agent UI ends up writing badly. The drain mode is the part most reimplementations get wrong: `"all"` is what most people implement first, but `"one-at-a-time"` is what users actually want when they keep typing while the agent is mid-task.
- Pi pairs this with `clearSteeringQueue()`, `clearFollowUpQueue()`, and `clearAllQueues()` so an aborting user can reset the queue without abandoning the session. Small surface, complete coverage.

Worth your time if:

- You are building an interactive agent UI and have noticed that "send while running" is half-implemented in your loop.
- You want a reference for queue semantics that is short enough to copy.

### AgentMessage / LLM Message Split With a Single Conversion Boundary

What it does:

- `AgentMessage = Message | CustomAgentMessages[keyof CustomAgentMessages]`. The base type is the canonical LLM message union (`user` / `assistant` / `toolResult`). Apps extend the union via TypeScript declaration merging:

  ```typescript
  declare module "@mariozechner/pi-agent-core" {
    interface CustomAgentMessages {
      notification: { role: "notification"; text: string; timestamp: number };
      artifact: { role: "artifact"; ... };
    }
  }
  ```

- A required `convertToLlm: (messages: AgentMessage[]) => Message[]` function runs once per turn, immediately before the LLM call. Custom message types either map to a canonical role or are filtered out entirely (`return []`).
- An optional `transformContext` runs *before* `convertToLlm` and operates on `AgentMessage[]` itself — the right place for compaction, pruning, or external context injection that needs to see the app-level shape.

Why it matters:

- The recurring failure mode in production agent code is leaking app-level state into the LLM context: "thinking" UI states, telemetry messages, status updates, intermediate artifacts. Pi's split makes that impossible by construction. The model never sees a `notification` because the type never converts to one of the three roles.
- Putting the boundary at the LLM call rather than at message creation means the app keeps a faithful transcript (everything the user saw is in `state.messages`), while the model gets a clean view. UI replay and audit trails work without a parallel data structure.
- Declaration merging instead of inheritance is the right TypeScript idiom for an open extension point. Apps add types without editing the library or wrapping the agent in a generic.

Worth your time if:

- You have ever shipped a bug where a UI-only message ended up in the LLM context.
- You are designing the boundary between agent state and model state and have not yet picked a side.

### Observational Loop vs. Barrier Agent

What it does:

- `agentLoop()` and `agentLoopContinue()` are async generator functions that yield events as they happen. They never `await` listener handlers. The README is explicit: *"These low-level streams are observational. They preserve event order, but they do not wait for your async event handling to settle before later producer phases continue."*
- The `Agent` class wraps the loop and *does* await listeners in subscription order: `for (const listener of this.listeners) await listener(event, signal);`. Specifically, it treats `message_end` for the assistant message as a barrier before tool preflight begins — so a `beforeToolCall` hook sees agent state that already includes the assistant message that requested the call.
- The `agent_end` event is the last *loop* event, but `agent.waitForIdle()` only resolves after awaited `agent_end` listeners settle. `state.isStreaming` stays true until that settlement.

Why it matters:

- Most agent libraries pick one or the other and quietly suffer the consequences. Pure observational loops race with consumers (tool execution starts before a UI subscriber has updated state). Pure barrier loops force every listener to opt into the critical path even when they are just rendering.
- Pi documents the split and lets the caller choose. If you are wiring a TUI that needs to render the assistant message before tool calls run, you use `Agent` and get the barrier for free. If you are running a benchmark where you want the loop to go as fast as possible and listeners are fire-and-forget, you use `agentLoop` directly.
- The contract is more important than the choice: it is one of the few public agent libraries that names this race condition explicitly and gives you both knobs.

Worth your time if:

- You have ever debugged a "tool ran before the UI updated" race in a streaming agent.
- You are deciding where to put the synchronization boundary in your own agent loop.

### Per-Tool Sequential Override That Escalates to the Whole Batch

What it does:

- `toolExecution: "parallel" | "sequential"` is a global setting on the agent. Each `AgentTool` can override with its own `executionMode`.
- Critically, escalation is one-way. From `agent-loop.ts`:

  ```typescript
  const hasSequentialToolCall = toolCalls.some(
    (tc) => currentContext.tools?.find((t) => t.name === tc.name)?.executionMode === "sequential",
  );
  if (config.toolExecution === "sequential" || hasSequentialToolCall) {
    return executeToolCallsSequential(...);
  }
  return executeToolCallsParallel(...);
  ```

  If *any* tool in the batch is marked sequential, the *entire* batch runs sequentially regardless of the global setting.
- In parallel mode, preflight (argument validation, `beforeToolCall`) still runs sequentially. Only the `execute()` calls run concurrently. Tool-result messages are persisted in assistant source order even though `tool_execution_end` events fire in completion order.

Why it matters:

- The "any sequential tool forces the whole batch" rule is the right default for safety. If `git_commit` is sequential because it touches a shared lock, running it concurrently with three other tools that the model happened to batch with it is an avoidable footgun. The library refuses the footgun by default.
- Splitting preflight (sequential) from execute (parallel) gives you `beforeToolCall` semantics that are stable to reason about — you can rely on hooks running in source order — while keeping the wall-clock benefits of parallel I/O.
- Persisting tool-result messages in source order keeps the LLM transcript deterministic, which matters for prompt cache stability and for replay.

Worth your time if:

- Your agent has tools with shared resources (a shell, a workspace lock, a single Postgres connection) and you have been threading mutexes through the tool layer.
- You are designing parallel tool execution and have not yet decided on emission ordering for end events vs. transcript messages.

### Unanimous Termination

What it does:

- A tool can return `terminate: true` in its result, or an `afterToolCall` hook can set it. This is a *hint* that the agent should stop after the current tool batch and not make the automatic follow-up LLM call.
- The hint only takes effect when *every* finalized tool result in the batch has `terminate: true`:

  ```typescript
  function shouldTerminateToolBatch(finalizedCalls): boolean {
    return finalizedCalls.length > 0
      && finalizedCalls.every((finalized) => finalized.result.terminate === true);
  }
  ```

- Mixed batches continue to the next LLM call as normal.

Why it matters:

- The naive design — any tool can terminate the agent — sounds clean but breaks under model behavior. Models routinely batch multiple tool calls in a single turn (read this file, run that test, commit), and a single "I'm done" tool firing alongside two others should not silently drop them.
- Unanimous-only termination gives you a way to express "stop the loop" (a tool like `submit_answer` or `done`) without having that tool race with whatever else the model batched. The contract is simple to teach the model: when you are sure you are done, only call the one tool.
- This is a small detail that will not show up in any framework comparison table, but it is the kind of choice that determines whether your agent feels reliable or twitchy in practice.

Worth your time if:

- You have a "submit" or "done" tool that should end the agent.
- You have ever debugged an agent that mysteriously stopped because one tool in a batch returned a flag the loop happened to check.

### Tool Errors Are Thrown, Not Encoded

What it does:

- The README is direct: *"Throw an error when a tool fails. Do not return error messages as content."* The runtime catches the throw, wraps it in an error tool result with `isError: true`, and emits the standard tool-result message back to the model.
- `prepareToolCall` returns `{ kind: "immediate", isError: true }` for not-found tools, validation failures, and `beforeToolCall` blocks — short-circuiting before `execute()` runs at all.
- Streaming tools call `onUpdate(partialResult)` to emit `tool_execution_update` events. Update events are buffered and awaited at execution end, so a stream that crashes mid-flight does not lose the events that already fired.

Why it matters:

- The "encode errors as content" pattern leaks the error model into every tool implementation. Each tool ends up with its own ad-hoc error envelope, and the agent loop has to reverse-engineer what happened. Throwing puts the protocol back where it belongs — at the runtime boundary.
- Distinguishing immediate failures (cannot run) from execution failures (ran and threw) is the kind of small ontology that pays off when you start instrumenting. You can route validation failures to a different log than tool exceptions without inspecting strings.

Worth your time if:

- You are designing a tool ABI and have an "errors as content" debate to settle.

### The Coding-Agent Layer: Deliberate Refusal of MCP and Built-ins

What it does:

- The `pi-coding-agent` CLI ships with four built-in tools: `read`, `write`, `edit`, `bash` (plus `grep`, `find`, `ls`). That is the entire core surface. Everything else is an extension.
- Extensions are TypeScript modules with a default export `(pi: ExtensionAPI) => void` that can `registerTool`, `registerCommand`, `registerProvider`, `registerKeybinding`, listen to events, and replace UI components. They run with full system access — the security model is "use a container."
- Extensions and skills (following the [agentskills.io](https://agentskills.io) standard) are distributed via "pi packages": npm or git installs with a `pi` key in `package.json` or auto-discovery from conventional directories.
- The README's Philosophy section is unusually direct: *"No MCP. Build CLI tools with READMEs (see Skills), or build an extension that adds MCP support. No sub-agents. There's many ways to do this. No permission popups. Run in a container, or build your own confirmation flow with extensions. No plan mode. Write plans to files, or build it with extensions. No built-in to-dos. They confuse models. No background bash. Use tmux."* All linked to a [longer rationale post](https://mariozechner.at/posts/2025-11-02-what-if-you-dont-need-mcp/).

Why it matters:

- Pi and Goose are the two clearest published positions on tool architecture in open agent code. Goose makes MCP the universal interface and gets ecosystem interop for free. Pi refuses MCP in the core and gets a smaller, faster, tighter binary that is reshaped per user via TypeScript. Reading both is the fastest way to understand the trade.
- "No built-in to-dos. They confuse models." is the kind of opinion you only earn from running the experiment. Most coding agents have shipped a TODO tool and quietly noticed the model performs worse with it. Pi states the result and removes the tool.
- The "extensions over abstractions" stance — make every cross-cutting concern (sub-agents, plan mode, permissions, compaction, even Doom) a TypeScript extension rather than a core feature — is a credible alternative to Claude Code's "add it to the runtime" approach. It is also the reason the runtime stays small.

Worth your time if:

- You are evaluating MCP versus a closed extension API for your own product.
- You are debating which features belong in core versus in an extension layer.
- You have a strong prior either way — this is the page where someone argues the opposite case clearly.

### Session Trees as a First-Class Format

What it does:

- Sessions are JSONL files. Each entry has an `id` and `parentId`. Branching is in-place: `/tree` opens a navigator over the parent chain, `/fork` creates a new file from a previous user message, `/clone` duplicates the active branch.
- Auto-save lives in `~/.pi/agent/sessions/` organized by working directory. Resume with `pi -c` (most recent), `pi -r` (browse), `pi --session <id>`, `pi --fork <id>`.
- Compaction is lossy by design: the *full* history stays in the JSONL file. `/tree` is the recovery path — you can always navigate back before the compaction point.

Why it matters:

- The tree is the right data structure for an interactive agent session. You diverge to try an approach, find out it does not work, jump back to the branch point, try again. Pi makes that the primitive and lets `/compact` be lossy without anxiety because the original is always recoverable.
- Most coding agents store sessions as flat logs and rely on git for branching. That works only if the agent always commits — which it does not, and should not, mid-session. A native session tree fills the gap.
- JSONL with parentId is a deliberately simple format: every line is independent, append-only writes are crash-safe, and an external tool can parse the tree without understanding the agent.

Worth your time if:

- Your sessions are flat and you have noticed users branching them with copy-paste.
- You want a file format that survives crashes and supports replay without a database.

### OSS Session Sharing as Eval Data

What it does:

- The root README and the coding-agent README both lead with a request: *"If you use pi or other coding agents for open source work, please share your sessions."* Linked tooling: [`badlogic/pi-share-hf`](https://github.com/badlogic/pi-share-hf), which uploads sessions to Hugging Face.
- The author publishes his own work sessions under [`badlogicgames/pi-mono`](https://huggingface.co/datasets/badlogicgames/pi-mono) on a regular cadence.
- The framing is explicit: *"Public OSS session data helps improve coding agents with real-world tasks, tool use, failures, and fixes instead of toy benchmarks."*

Why it matters:

- The leaderboard problem in agent evals is well-known: SWE-bench is saturating, Terminal-Bench is harder but still scoped, and both miss the long tail of real coding work — half-finished refactors, environment debugging, "why does this build fail on Tuesdays" sessions. Real session traces *are* that long tail.
- Treating session traces as a public good is a stance more agent runtimes should take. Cursor, Claude Code, and most commercial agents either do not retain session traces in a shareable format or do not encourage their users to share. Pi making it a first-class affordance — with tooling, with a public dataset to point at, with the author leading by example — is a credible alternative to closed eval pipelines.
- For a team building agents, this is also a cheap source of training and eval data. The dataset is MIT-licensed sessions on a public TypeScript codebase. You can study how the model fails and recovers in tasks the author actually had to do, instead of synthetic ones.

Worth your time if:

- Your eval pipeline is leaderboard-bound and you have noticed it does not predict production behavior.
- You are looking for real session traces to bootstrap training or judge models against.

## What Pi Seems to Believe

- Agent runtimes should be small enough to read in one sitting. Mechanism over framework.
- Steering and follow-up are different intents. Both deserve runtime primitives.
- Custom message types belong in the agent, not in the LLM. Convert at the boundary, not throughout.
- Observational and barrier semantics are both useful. Pick where the boundary goes by design, not by accident.
- Tool batches should be transactional in spirit: if any tool needs serial execution, the batch is serial. If any tool wants to terminate, all of them must agree.
- Errors are control flow. Throw them. The runtime knows what to do.
- MCP is not the only answer. A typed extension API distributed via npm or git is a reasonable alternative — especially if you are willing to ship security as "use a container."
- The features other coding agents bake in (plan mode, sub-agents, permissions, MCP, to-dos, background bash) are mostly the wrong defaults. Make them extensions.
- Session trees are the right data structure for interactive agent work. Compaction is fine if the original is always recoverable.
- Real session data is the eval set worth optimizing for. Publish it, and others will too.

## Bottom Line

Pi is not a research contribution and not a production platform. It is a small, opinionated, well-documented agent runtime with a coherent set of design choices, paired with a coding agent that argues the opposite of where MCP-native tools are heading. The patterns worth stealing — steering and follow-up queues, the AgentMessage split, the observational-vs-barrier choice, sequential escalation, unanimous termination — are concrete enough to copy in a day. The philosophical stance — refuse MCP, refuse built-ins, push everything into a typed extension layer, treat real OSS sessions as the eval set — is the kind of opposite case the radar should hold open. If you read Goose and walked away thinking MCP-native was the obvious answer, read Pi. The disagreement is the point.
