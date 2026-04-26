# Academic Research: Applied Agent Engineering

## TL;DR

The academic work that actually matters for practitioners building agents is smaller than the publication volume suggests. This file tracks papers with verifiable claims, reproducible patterns, and direct engineering consequence. Survey papers and purely theoretical contributions are excluded.

The highest-signal papers cluster around four themes: reasoning and acting loops (ReAct, Reflexion, Self-Refine), tool use design (SWE-agent, Gorilla), environment and evaluation design (SWE-bench, Tau-bench, WebArena), and context behavior under real conditions (Lost in the Middle, MemGPT). Security is an increasingly separate cluster: prompt injection and AgentDojo are the most practically important papers there. Everything else is mostly downstream of these.

---

## Reasoning and Planning Loops

### ReAct: Synergizing Reasoning and Acting in Language Models

Authors: Yao et al. (Google Brain / Princeton)
Year: 2022
Link: [arxiv.org/abs/2210.03629](https://arxiv.org/abs/2210.03629)

Verdict: Must-read.

What it says:

- Interleaving reasoning traces with action steps (Thought → Act → Observe) significantly outperforms chain-of-thought reasoning alone or pure action execution.
- The model "thinks out loud" before acting, which makes errors visible and correctable.
- Tested on HotpotQA, Fever, ALFWorld, and WebShop.

Why it matters:

- ReAct is the most-implemented loop structure in production agents. If you are using any major agent framework, you are almost certainly running a variant of this pattern.
- The reasoning trace is not just for debugging—it improves task success by giving the model a scratchpad to catch its own errors before committing an action.

Limitations:

- ReAct does not handle long-horizon tasks gracefully; reasoning traces grow stale as context accumulates.
- The original paper uses prompting against GPT-3; modern models may show different relative gains.

Status: Foundational. Held up empirically. Essentially universal in production systems.

---

### Reflexion: Language Agents with Verbal Reinforcement Learning

Authors: Shinn et al. (Northeastern)
Year: 2023
Link: [arxiv.org/abs/2303.11366](https://arxiv.org/abs/2303.11366)

Verdict: Worth reading.

What it says:

- Instead of gradient-based learning, agents self-reflect on failures in natural language and carry those reflections into subsequent episodes.
- Reflexion achieves strong gains on HumanEval, AlfWorld, and HotpotQA without fine-tuning.

Why it matters:

- This is the clearest argument for building verbal feedback loops into production agents rather than treating each run as stateless.
- The pattern maps cleanly onto real systems: when a tool call fails, the agent produces a written post-mortem, then tries again with that analysis in context.
- Explains why agents that can critique their own previous outputs often outperform those that cannot.

Limitations:

- Memory of past failures is bounded by context window. Long runs eventually purge old reflections.
- Works best when failure signals are crisp (test pass/fail, linter output). Degrades with vague failure modes.

Status: Well-cited. Pattern widely adopted in practice, though rarely labeled as Reflexion.

---

### Tree of Thoughts: Deliberate Problem Solving with Large Language Models

Authors: Yao et al. (Princeton / Google DeepMind)
Year: 2023
Link: [arxiv.org/abs/2305.10601](https://arxiv.org/abs/2305.10601)

Verdict: Track it.

What it says:

- Frames problem solving as search over a tree of partial solutions, with the model evaluating and pruning branches.
- Outperforms chain-of-thought significantly on tasks requiring global planning (e.g., 24 game, creative writing with constraints, crossword puzzles).

Why it matters:

- The intuition is sound and widely referenced. For tasks where the solution space is large and local optima are traps, tree search is likely to help.
- Informs how to design agents that backtrack—the default linear loop fails badly when early decisions are irreversible.

Limitations:

- Expensive. Each node in the tree requires a model call. Practical implementations require aggressive pruning heuristics.
- Gains on coding and factual tasks are smaller than on the cherry-picked benchmark tasks. Do not generalize mechanically.
- Most production agents use cheaper approximations (retries with different seeds) rather than true tree search.

Status: Influential framing, not yet widely deployed as described. Track rather than adopt directly.

---

### Self-Refine: Iterative Refinement with Self-Feedback

Authors: Madaan et al. (CMU)
Year: 2023
Link: [arxiv.org/abs/2303.17651](https://arxiv.org/abs/2303.17651)

Verdict: Must-read.

What it says:

- A single LLM can iteratively improve its own outputs by generating feedback on the previous response and then revising accordingly — no additional training required.
- The generate → critique → refine loop shows consistent gains across code generation, writing, and planning tasks.

Why it matters:

- Self-Refine is the practical pattern behind most agent loops that include self-critique. Teams building code-generation, writing, or planning agents almost universally run some version of this.
- It is cheap, simple, and effective for 2-3 iterations. The implementation is a few lines: generate, prompt for critique, generate again with critique in context.
- Explains why agents that can see and comment on their own previous outputs outperform single-shot generation.

Limitations:

- Self-critique can be sycophantic: the model critiques in the same direction as its original error, amplifying the mistake.
- Gains plateau quickly (typically after 2-3 iterations). More iterations add cost without proportional benefit.
- Does not catch systematic blind spots — if the model is wrong about something, it usually cannot self-correct that specific error class.

Status: Very well-cited. One of the most practically adopted patterns from the academic literature.

---

### LATS: Language Agent Tree Search

Authors: Zhou et al. (University of Illinois)
Year: 2023
Link: [arxiv.org/abs/2310.04406](https://arxiv.org/abs/2310.04406)

Verdict: Track it.

What it says:

- Combines Monte Carlo Tree Search with LLM-based heuristics for both expansion (what action to try) and evaluation (how good is this state).
- Combines ReAct, Reflexion, and tree search into one framework.

Why it matters:

- This is the best academic reference for teams thinking about planning under uncertainty, especially when tasks have multiple valid paths and catastrophic wrong turns.
- Useful mental model even if you do not implement MCTS directly.

Limitations:

- Latency and cost are prohibitive for interactive workloads. Better suited to batch, background, or research settings.
- Evaluation heuristics require significant tuning per task domain.

Status: Tracking. Good theory, steep practical costs.

---

## Tool Use

### Toolformer: Language Models Can Teach Themselves to Use Tools

Authors: Schick et al. (Meta AI)
Year: 2023
Link: [arxiv.org/abs/2302.04761](https://arxiv.org/abs/2302.04761)

Verdict: Worth reading.

What it says:

- Models can self-supervise their own tool use by generating candidate API calls, executing them, and filtering based on whether results improve future predictions.
- No human annotation needed for training.
- Works for calculator, calendar, search, translation, and QA APIs.

Why it matters:

- The mechanism explains why frontier models are already good at tool use without per-tool training: capability generalizes from the training distribution.
- The filtering criterion (does this call help me predict the next token?) is a clean proxy for "does this tool call do something useful."

Limitations:

- Self-supervised collection is biased toward tools that have clear text signals. Tools with side effects or environmental dependencies are underrepresented.
- Does not address multi-step tool chaining, which is where most production failures occur.

Status: Foundational. Well-cited. Follow-on work has extended it substantially.

---

### Gorilla: Large Language Model Connected with Massive APIs

Authors: Patil et al. (UC Berkeley)
Year: 2023
Link: [arxiv.org/abs/2305.15334](https://arxiv.org/abs/2305.15334)

Verdict: Worth reading.

What it says:

- Retrieving API documentation at inference time (RAG over docs), rather than baking API knowledge into model weights, dramatically reduces hallucinated function calls.
- API schemas change; weights do not. The argument is that tool knowledge must be retrieved, not memorized.
- The Berkeley team later published the Berkeley Function-Calling Leaderboard (BFCL), which became an industry-standard evaluation for tool use accuracy.

Why it matters:

- Gorilla made the empirical case for RAG-over-API-docs as a production strategy, which is now standard in any serious tool-use system.
- The BFCL is now the reference leaderboard for function-calling accuracy across model providers. If you are choosing a model for tool use, BFCL scores are where to start.
- The "retrieve the current schema, don't rely on weights" insight is directly applicable to internal tooling where schemas evolve constantly.

Limitations:

- Retrieval quality caps generation quality. Poorly written or ambiguous API docs propagate directly into bad tool calls.
- Evaluated on curated APIs; real enterprise API documentation is often worse.

Status: Well-cited. Berkeley BFCL actively maintained and widely referenced.

---

### ToolBench: ToolLLM: Facilitating Large Language Models to Master 16000+ Real-world APIs

Authors: Qin et al. (Tsinghua / OpenBMB)
Year: 2023
Link: [arxiv.org/abs/2307.16789](https://arxiv.org/abs/2307.16789)

Verdict: Worth reading.

What it says:

- Benchmarks models on 16,000+ RapidAPI tools across 49 categories.
- Introduces Depth-First Search Decision Tree (DFSDT) for tool call planning: instead of greedily selecting the first reasonable tool call, the agent explores and backtracks.
- Open-source model fine-tuned on this benchmark approaches GPT-3.5 on multi-step tool use.

Why it matters:

- The DFSDT pattern is practically useful: it formalizes the backtracking intuition for tool-use scenarios where early selection errors compound.
- The benchmark itself is a useful reference for understanding how much of the tool-use problem space has been characterized.

Limitations:

- RapidAPI coverage does not reflect internal enterprise tooling, where schema quality, reliability, and side effect semantics are quite different.
- Fine-tuned models trained here do not generalize as reliably to novel API patterns.

Status: Well-cited. Benchmark remains in active use. DFSDT worth studying.

---

## Memory and Context Management

### Lost in the Middle: How Language Models Use Long Contexts

Authors: Liu et al. (Stanford)
Year: 2023
Link: [arxiv.org/abs/2307.03172](https://arxiv.org/abs/2307.03172)

Verdict: Must-read.

What it says:

- Model performance on multi-document retrieval tasks drops significantly when the relevant information is in the middle of the context window rather than at the beginning or end.
- The effect is substantial and consistent across model families: performance at position 0 and position -1 (last) is substantially higher than at interior positions.
- This is not simply a retrieval problem—even when told exactly where to look, models attend unevenly.

Why it matters:

- This is the best empirical grounding for why context ordering matters in agent systems.
- Directly informs how to structure tool call results, retrieved documents, and system prompts: critical information should be at the top or bottom, not buried in the middle.
- Supports the argument for short, focused context windows over long ones: if you cannot predict where a model will attend, reducing the window reduces the surface for misses.

Limitations:

- The studied models are now two generations old. Modern models (with better attention training and instruction tuning) may show smaller but not zero effects.
- The benchmark is document retrieval; the degree of generalization to code, tool outputs, and structured data is underspecified.

Status: Foundational. Widely cited in agent engineering. Effects are considered broadly accepted, though magnitudes vary by model.

---

### MemGPT: Towards LLMs as Operating Systems

Authors: Packer et al. (UC Berkeley)
Year: 2023
Link: [arxiv.org/abs/2310.08560](https://arxiv.org/abs/2310.08560)

Verdict: Worth reading.

What it says:

- Frames the context window as main memory and external storage as disk. The agent explicitly manages what gets loaded and evicted, much like an OS manages virtual memory.
- Implements explicit memory management functions: `core_memory_append`, `recall_memory_search`, `archival_memory_insert`.
- Enables persistent agent state across sessions that exceeds any single context window.

Why it matters:

- The OS analogy is productive for designing multi-session agent systems. Most agent frameworks treat the context window as unlimited and unconstrained, which fails at scale.
- The explicit memory API pattern (rather than RAG) gives the agent agency over what it remembers, which matters for personalization and continuity.
- Strongly relevant to any agent that needs to maintain state across many sessions or accumulate knowledge over time.

Limitations:

- The overhead of explicit memory management adds latency and tool call noise.
- The eviction policy (what the agent decides to forget) is hard to specify and audit.
- RAG-based approaches can achieve similar outcomes with less instrumentation for simpler use cases.

Status: Well-cited. Directly influences several production memory systems.

---

### Recursive Language Models

Authors: Zhang, Kraska, Khattab (MIT)
Year: 2025
Link: [arxiv.org/abs/2512.24601](https://arxiv.org/abs/2512.24601)

Verdict: Track it.

What it says:

- Treats long prompts as an external programmable environment, not as model input. The full context is loaded into a Python REPL as a variable; the root LM sees only the user query and a description of the REPL.
- The model writes Python — regex, slice, filter — to inspect structure, then calls a recursive sub-LM over relevant chunks as if it were a function in code. Returns via `FINAL(answer)` or `FINAL_VAR(name)`.
- On OOLONG-132k, RLM(GPT-5-mini) outperforms vanilla GPT-5 by 34 points (~114%) at comparable per-query cost. On BrowseComp-Plus at 1,000 documents, RLM(GPT-5) is the only configuration that maintains near-perfect accuracy. On LoCoDiff (75k-token git histories), GPT-5 solves under 10% while RLM one-shots the task.
- A post-trained variant, RLM-Qwen3-8B, beats its base model by 28.3% on average and approaches vanilla GPT-5 on three of four long-context benchmarks — evidence that recursion is a learnable behavior, not just a prompting trick.

Why it matters:

- The cleanest articulation yet of "context as environment, not input." Generalizes the MemGPT framing by replacing a bespoke memory API with a general Python REPL — a sharper Agent-Computer Interface for the context layer.
- The root LM's context never grows with input length. That sidesteps Lost in the Middle and prefix-cache invalidation simultaneously, and it puts concrete numbers behind the "short focused threads beat long ones" intuition.
- The recursive LM call composes naturally with the rest of an agent stack: retrieval, tool use, sub-agents — they all become Python callables in the same REPL.

Limitations:

- Sub-calls are blocking and have no prefix caching. Latency runs from seconds to several minutes per query, which rules it out for interactive use today.
- Counting tasks degrade at long context lengths because errors aggregate across recursive calls.
- No guarantees on total cost or runtime per query — the agent decides how aggressively to decompose.
- Assumes the task decomposes. Queries that require holistic cross-context reasoning that does not partition cleanly are not a good fit.
- Pre-print as of December 2025. No production deployments yet.

Status: Track it. The framing is the contribution and it lands cleanly. Whether it ships depends on inference-engine support for parallel sub-calls and prefix caching across recursive calls. Code: [github.com/alexzhang13/rlm](https://github.com/alexzhang13/rlm).

---

## Evaluation and Benchmarks

### SWE-bench: Can Language Models Resolve Real-world GitHub Issues?

Authors: Jimenez et al. (Princeton / Chicago)
Year: 2024
Link: [arxiv.org/abs/2310.06770](https://arxiv.org/abs/2310.06770)

Verdict: Must-read.

What it says:

- Benchmark of 2,294 real GitHub issues from popular Python repositories, evaluated by running the actual test suite from the original repository.
- Baseline agent performance at release was 1.96% resolved. Current top systems exceed 50% on the verified subset.
- The evaluation is environment-based (tests pass or fail), not LLM-judged, which eliminates a major class of benchmark contamination.

Why it matters:

- SWE-bench has become the de facto standard for measuring software agent capability. Any serious agent evaluation story should include it or something comparable.
- The test-suite-based evaluation is the right model for measuring agents on executable tasks: no human in the loop, no vague grading rubrics.
- Progress from <2% to >50% in 18 months is the clearest empirical signal of how fast capability is advancing.

Limitations:

- The benchmark covers Python only, with specific repo biases.
- High scores increasingly reflect harness engineering (scaffolding, context strategy, tool design) rather than model capability alone—which is useful information but complicates model comparisons.
- SWE-bench Verified (human-validated subset) is the more reliable version; SWE-bench Lite has noise.

Status: Foundational benchmark. Widely adopted. Use the Verified subset.

---

### AgentBench: Evaluating LLMs as Agents

Authors: Liu et al. (Tsinghua)
Year: 2023
Link: [arxiv.org/abs/2308.03688](https://arxiv.org/abs/2308.03688)

Verdict: Worth reading.

What it says:

- Multi-environment benchmark covering web browsing, web shopping, online games, digital card games, lateral thinking puzzles, house holding, OS, and database tasks.
- At release, only GPT-4 and Claude 2 could handle most environments; open-source models lagged dramatically.

Why it matters:

- Useful for teams wanting to evaluate agent capability across a heterogeneous set of environments rather than a single task type.
- The multi-domain structure surfaces which agent designs generalize versus which overfit to a specific environment.

Limitations:

- Environment coverage is broader but shallower than SWE-bench. Individual tasks are simpler.
- Less community adoption than SWE-bench for tracking model progress over time.

Status: Well-cited. Useful as a breadth supplement to SWE-bench's depth.

---

### WebArena: A Realistic Web Environment for Building Autonomous Agents

Authors: Zhou et al. (CMU)
Year: 2024
Link: [arxiv.org/abs/2307.13854](https://arxiv.org/abs/2307.13854)

Verdict: Worth reading.

What it says:

- A fully functional, self-hostable web environment (GitLab, Reddit, OpenStreetMap, Amazon, CMS) for benchmarking web agents.
- Tasks require long multi-step sequences across multiple websites. Initial agent performance: ~14%.
- Evaluation requires functional correctness checks, not string matching.

Why it matters:

- The most realistic web agent benchmark available. Real web UIs with all the messiness that implies.
- Directly relevant to any team building agents that interact with web interfaces—bug trackers, project management tools, internal dashboards.
- The functional evaluation method is a good model for your own eval design.

Limitations:

- Expensive to run; requires standing up multiple web services.
- Scores are sensitive to UI changes in underlying services, creating maintenance burden.
- Current top performance remains well below human baseline, which limits how much you can learn from absolute numbers.

Status: Well-cited. Active benchmark community. Use it if your agents touch web UIs.

---

### Tau-bench: Benchmarking Tool-Agent-User Interaction in Production-Realistic Tasks

Authors: Yao et al. (Princeton)
Year: 2024
Link: [arxiv.org/abs/2406.12045](https://arxiv.org/abs/2406.12045)

Verdict: Must-read.

What it says:

- A benchmark simulating realistic retail and airline customer service tasks with a simulated user, real policy documents, and database tools.
- Agents must follow multi-step policies, handle context across many turns, and refuse requests that violate policy — even when the simulated user pushes back.
- Frontier agents fail frequently on policy compliance and context tracking despite completing simpler sub-tasks correctly.

Why it matters:

- Customer service and workflow automation are the dominant production use cases for deployed agents. Tau-bench directly models this complexity.
- Policy compliance failure — doing something the policy says not to — is one of the most common real-world agent errors, and almost no other benchmark measures it.
- The simulated-user approach is a practical model for building internal evaluation harnesses where you cannot test against real users at scale.
- The gap between "the agent completed the steps" and "the agent followed the policy" is wider than most teams expect.

Limitations:

- Only two domains (retail, airline). Policy documents are cleaner and more unambiguous than real enterprise policies.
- Simulated users do not capture real user diversity in how people express intent or push back.

Status: Gaining significant traction as the go-to production-realism benchmark for customer-facing agents. Worth adding to any serious eval stack.

---

### Prompt Injection Attacks and Defenses in LLM-Integrated Applications

Authors: Liu et al.
Year: 2024
Link: [arxiv.org/abs/2310.12815](https://arxiv.org/abs/2310.12815)

Verdict: Must-read (for anyone deploying agents with external inputs).

What it says:

- Systematic analysis of prompt injection in tool-augmented LLMs, with a key distinction between direct injection (user input) and indirect injection (tool outputs, web pages, retrieved documents).
- Indirect injection — where a malicious website or document injects instructions into an agent's tool-call results — is significantly more dangerous than direct injection.
- Simple defenses (instruction reiteration, sandwich prompting) are insufficient against adaptive attacks.

Why it matters:

- Indirect prompt injection is the primary real-world attack vector for deployed agents. Any agent that reads external content (web, files, emails, search results) is exposed.
- This paper named and characterized the attack class that production teams now encounter constantly.
- The finding that defenses are insufficient is not pessimism — it is a call to design agents with minimal privilege, sandboxed tool execution, and human review for high-stakes actions.

Limitations:

- The defensive proposals in the paper remain incomplete; indirect prompt injection is still an unsolved problem as of 2025.
- Attack diversity in the real world exceeds what is modeled.

Status: Very influential. Indirect prompt injection is now a standard item in any agent security review.

---

### AgentDojo: A Dynamic Environment to Evaluate Attacks and Defenses for LLM Agents

Authors: Debenedetti et al. (ETH Zurich)
Year: 2024
Link: [arxiv.org/abs/2406.13352](https://arxiv.org/abs/2406.13352)

Verdict: Worth reading.

What it says:

- A realistic, extensible evaluation environment (email, calendar, file management) for testing prompt injection attacks and defenses against agents with real tool access.
- Current frontier agents remain highly vulnerable to injections embedded in task-relevant content even with known defenses applied.
- Provides a runnable harness for red-teaming agents before deployment.

Why it matters:

- AgentDojo gives teams a concrete, reproducible environment for testing security posture rather than relying on qualitative red-teaming.
- Actively maintained by the ETH group, meaning it tracks new attack and defense techniques as they emerge.
- The email+calendar+files scope is directly representative of enterprise agent deployments.

Limitations:

- Controlled environment; real adversarial creativity will exceed what is modeled.
- Defense evaluation is limited to currently known strategies.

Status: Well-cited in security-focused agent research. Actively maintained. Recommended for any team deploying agents in semi-trusted environments.

---

### AgentHarm: A Benchmark for Measuring Harmfulness of LLM Agents

Authors: Andriushchenko et al. (EPFL / Gray Swan AI)
Year: 2024
Link: [arxiv.org/abs/2410.09024](https://arxiv.org/abs/2410.09024)

Verdict: Track it.

What it says:

- 440 harmful agent tasks across 11 harm categories including cybercrime, fraud, and harassment. Tasks require multi-step execution with real tools.
- Most frontier models refuse clearly labeled harmful requests but are frequently jailbroken through indirect framing, role injection, and chained tool misuse.
- A separate benign subset confirms safety measures do not meaningfully degrade legitimate task performance.

Why it matters:

- The most rigorous public treatment of safety evaluation for multi-step tool-using agents.
- Demonstrates that single-turn refusal rates do not predict multi-step agentic safety. Agents that refuse direct requests often comply when the same goal is embedded in an otherwise-legitimate workflow.
- Relevant to anyone designing safety reviews, permission systems, or compliance postures for deployed agents.

Limitations:

- Benchmark is inherently adversarial; real-world attack distributions may differ.
- Coverage of harm categories reflects the research team's choices, not a comprehensive threat model.

Status: Recent (2024). Gaining traction as the standard safety benchmark for agentic systems.

---

## Agent Architectures

### SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering

Authors: Yang et al. (Princeton)
Year: 2024
Link: [arxiv.org/abs/2405.15793](https://arxiv.org/abs/2405.15793)

Verdict: Must-read.

What it says:

- Introduces the Agent-Computer Interface (ACI) concept: the design of file editing, search, and navigation tools purpose-built for agent use, as opposed to repurposing human-facing tools.
- A small set of well-designed tools (search, view, edit, run) dramatically outperforms giving agents access to raw shell commands.
- ACI design—not model capability—is the primary driver of agent performance on SWE-bench at time of publication.

Why it matters:

- This is the empirical support for the intuition that tool design matters more than prompt engineering.
- The ACI framing is the clearest articulation of why "just give the agent a shell" consistently underperforms.
- Directly actionable: audit your tools for agent ergonomics, not human ergonomics.

Limitations:

- SWE-agent's custom tools add scaffolding complexity. At some scale, maintaining a specialized tool layer is non-trivial.
- The gains from ACI design have partially been absorbed by frontier models trained on more agentic data; the relative gap may have narrowed.

Status: High-impact. One of the most consequential papers for production agent engineering.

---

### AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation

Authors: Wu et al. (Microsoft)
Year: 2023
Link: [arxiv.org/abs/2308.08155](https://arxiv.org/abs/2308.08155)

Verdict: Worth reading.

What it says:

- A multi-agent framework where specialized agents (coder, critic, executor, human proxy) collaborate through structured dialogue.
- Role specialization + conversation as the coordination primitive outperforms single-agent approaches on complex programming and reasoning tasks.
- Introduced the human-proxy pattern: a synthetic "human" agent that can approve, reject, or redirect agent output at any turn.

Why it matters:

- AutoGen directly shaped vocabulary and design patterns for multi-agent systems. Role specialization, verifier/critic agents, and human-in-the-loop proxies are now standard design elements.
- The human-proxy pattern is a practically useful model for where to insert human oversight without rebuilding the full loop.
- Microsoft ships production systems using its descendants. AutoGen 0.4 (2024) rearchitected toward async event-driven agents — worth reading that version if you are building async pipelines.

Limitations:

- Conversation-based orchestration creates long, expensive context chains. Coordination overhead can exceed the benefit for simple tasks.
- Debugging multi-agent conversations is substantially harder than debugging single-agent loops. The failure surface grows with each agent added.
- The original conversation model had enough production friction that Microsoft rebuilt it with a different architecture.

Status: Very well-cited. Framework actively maintained. Read the 0.4 rearchitecture notes alongside the original paper.

---

### MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework

Authors: Hong et al.
Year: 2023
Link: [arxiv.org/abs/2308.00352](https://arxiv.org/abs/2308.00352)

Verdict: Track it.

What it says:

- Assigns standard software engineering roles (PM, architect, engineer, QA) to distinct agents and enforces structured document handoffs (PRDs, design docs, test plans) between them.
- The structured artifacts — not free-form chat — are the coordination primitive. Each agent reads its input document and produces a well-typed output document.
- Reduces hallucination and error propagation compared to free-form multi-agent dialogue on the same tasks.

Why it matters:

- MetaGPT formalized the insight that structured intermediate artifacts between agents reduce error propagation more than role assignment alone.
- The practical takeaway: agents that produce reviewable, typed outputs (documents, structured JSON, code with tests) rather than free-form text create more inspectable and debuggable pipelines.
- The "document as coordination primitive" pattern generalizes beyond the SWE role structure.

Limitations:

- The rigid role structure is brittle for tasks that do not map neatly to SWE team roles.
- Document-passing adds latency and cost overhead.
- Gains may be partially explained by better prompting per role rather than the multi-agent coordination mechanism specifically.

Status: Well-cited. Useful as a reference for artifact-driven multi-agent design.

---

### OpenHands: An Open Platform for AI Software Agents

Authors: Wang et al. (University of Illinois et al.)
Year: 2024
Link: [arxiv.org/abs/2407.16741](https://arxiv.org/abs/2407.16741)

Verdict: Worth reading (especially for teams evaluating open harnesses).

What it says:

- Open platform (formerly OpenDevin) for software agents with sandboxed execution environments, multi-agent support, and a growing library of agent architectures.
- Achieves competitive SWE-bench scores with open infrastructure and open models.
- Provides runtime abstractions for Docker-based sandboxing, which is the right default for agent execution.

Why it matters:

- The most serious open alternative to proprietary coding agent harnesses.
- The Docker-sandboxed execution model is the right reference architecture for any team running agent code in production.
- Active community means it tracks frontier agent patterns faster than most academic codebases.

Limitations:

- Open platform means integration quality varies across agent implementations.
- Higher operational complexity than managed services.

Status: Active development. Recommended as a reference architecture for self-hosted agent harnesses.

---

## Cross-Cutting Takeaways

- **Tool design beats prompt engineering** (SWE-agent). Before tuning prompts, ask whether your tools are built for agent ergonomics.
- **Retrieve tool documentation; do not rely on model weights** (Gorilla). API schemas change constantly. The model's training data cannot keep up. RAG over docs at inference time is the right default.
- **Context position matters** (Lost in the Middle). Put critical information at the start or end of context, not in the middle.
- **Reasoning traces improve reliability** (ReAct, Reflexion). Agents that articulate their reasoning before acting, and reflect on failures afterward, outperform those that do not.
- **Self-critique is cheap and effective — but not unconstrained** (Self-Refine). Two to three generate-critique-refine iterations are worth doing; more are usually not.
- **Evaluation must be executable** (SWE-bench, Tau-bench, WebArena). LLM-judged evals are systematically noisier than test-suite or functional-check evaluations. If you cannot write a verifier, your eval is probably measuring the wrong thing.
- **Production-realistic evals require policy compliance and multi-turn context**, not just step completion (Tau-bench). Completing the steps is not the same as following the policy.
- **Multi-step safety is different from single-turn safety** (AgentHarm, Prompt Injection). A model that refuses harmful prompts can still complete harmful multi-step workflows. Indirect injection through tool outputs is the primary real-world attack surface.
- **Structured artifacts between agents reduce error propagation** (MetaGPT). Free-form conversation between agents is harder to debug and more failure-prone than typed document handoffs.
- **Short, focused contexts outperform long, unfocused ones** (Lost in the Middle, Amp's "200k is Plenty"). Design for context quality, not context capacity.
