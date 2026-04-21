# QMD (Tobi Lütke)

## TL;DR

QMD is a local-first hybrid search engine for markdown notes, meeting transcripts, and documentation, with a first-class MCP server for agents. It combines BM25 full-text search, vector similarity, and cross-encoder reranking — all running on device via GGUF models — behind a small, deliberately shaped tool surface. The patterns worth studying are context trees (path-scoped descriptive metadata returned alongside every match), position-aware fusion between retrieval and the reranker (so the reranker cannot destroy high-confidence exact matches), and an HTTP MCP transport that keeps local models warm across clients.

## Overall Read

Read it if you are building retrieval tooling that agents have to use well, or if you are designing the interface between a search backend and an LLM caller. The implementation is the argument — it is one of the clearer public references for how to make search *agent-ergonomic* rather than just human-ergonomic.

Skip it if you want novel retrieval research. The individual components (RRF, cross-encoder rerank, smart chunking) are standard RAG practice. The value is in the composition and the agent-facing surface.

## Source

Source: [tobi/qmd](https://github.com/tobi/qmd) — MIT, TypeScript, ~22k stars (partly founder halo — the author is Shopify's CEO). Created December 2025.

Verdict: Worth reading. Not a must-read paper-equivalent, but a concrete reference for several patterns that most retrieval tools get wrong.

Caveats up front:

- No published benchmarks. Quality claims are architectural, not empirical.
- Single-author project, four months old at time of writing.
- Popularity is partially driven by who built it, not by independent validation.

## Key Patterns

### Context Trees

What it does:

- Descriptive metadata can be attached to a collection or any path within it (`qmd context add qmd://docs "Work documentation"`, `qmd context add qmd://docs/api "REST API reference"`).
- Every search result returns the applicable context alongside the snippet. Context composes down the tree — a match under `docs/api/auth.md` surfaces both the collection-level context and the path-level context.
- Context is also available via the SDK (`store.listContexts()`, `setGlobalContext()`) and is stored in a dedicated `path_contexts` table, not mixed into document content.

Why it matters:

- This is the pattern the repo calls its "key feature," and it is the part most worth stealing. It is a cheaper, more structured alternative to Anthropic's contextual retrieval (which rewrites each chunk with LLM-generated context at indexing time).
- Instead of paying to rewrite every chunk, you pay once to describe a tree of paths, and the framing surfaces automatically. The LLM receives structural context ("this lives in 'Q4 meeting transcripts'") without chunk-level inflation.
- For an agent doing tool selection, the context label often matters more than the snippet. "This file is in the legacy archive" changes whether the agent cites it, even if the content looks relevant.

Worth your time if:

- You are indexing a heterogeneous corpus where the same terms mean different things in different collections.
- You are paying for contextual retrieval at index time and looking for a cheaper baseline.

### Position-Aware RRF / Reranker Blend

What it does:

- After query expansion and parallel BM25 + vector retrieval, results are fused with Reciprocal Rank Fusion (`k=60`, original query weighted ×2, top-rank bonus of +0.05 for #1 and +0.02 for #2–3).
- The top 30 candidates go to an LLM cross-encoder reranker (Qwen3-Reranker 0.6B, yes/no with logprob confidence).
- The final score is a blend that depends on where the document ranked in RRF:
  - RRF rank 1–3: **75% retrieval / 25% reranker**
  - RRF rank 4–10: **60% retrieval / 40% reranker**
  - RRF rank 11+: **40% retrieval / 60% reranker**

Why it matters:

- Naive "rerank then return" destroys exact matches. A document that is the obvious keyword hit for a rare term can get demoted by a reranker that finds it "less semantically aligned" than a fluff match.
- The position-aware blend encodes a simple hypothesis: retrieval is more trustworthy at the top of the list (high-confidence literal matches), and the reranker is more trustworthy at the bottom (where fusion noise dominates). Each is used where it is strongest.
- The top-rank bonus is a similar hedge: preserve documents that scored #1 for the *original* query, so that aggressive query expansion cannot dilute strong literal hits.

Worth your time if:

- You are running rerank-after-retrieval and have noticed the reranker hurting obvious exact matches.
- You are tuning RRF and want a concrete blending heuristic to try.

### Minimal MCP Tool Surface

What it does:

- The MCP server exposes exactly four tools: `query`, `get`, `multi_get`, `status`.
- `query` takes typed sub-queries (`lex` / `vec` / `hyde`) and fuses them internally.
- `get` accepts a path or a 6-character docid. Not-found responses include similar-file suggestions, so the agent can self-correct without a roundtrip.
- `multi_get` supports glob patterns, comma-separated lists, and docids, with a default 10KB-per-file byte cap.

Why it matters:

- This mirrors the SWE-agent ACI lesson — a small set of purpose-built tools beats raw shell access. Everything an agent needs to do against a corpus is available in four primitives.
- The `multi_get` byte cap is a quietly important detail: without it, a glob that matches a few large files can blow the context window on a single tool call. Building the budget into the primitive, rather than into the calling agent's logic, means every agent gets it for free.
- Including fuzzy suggestions on `get` failures is cheap and removes a common failure mode (agent guesses the path, misses, has to call `query` again to recover).

Worth your time if:

- You are designing MCP servers or agent tool surfaces.
- You have seen agents hit the "dump everything into context" failure mode with unbounded retrieval tools.

### HTTP Transport for Shared Model Warmth

What it does:

- By default, MCP uses stdio: each client launches qmd as a subprocess. That reloads ~2GB of GGUF models per subprocess.
- The HTTP transport (`qmd mcp --http --daemon`) runs a single long-lived server on localhost. Multiple clients (Claude Desktop, Claude Code, a custom agent) share the same model instances.
- Embedding and reranking contexts are disposed after 5 minutes of idle time, and transparently recreated on the next request (~1s penalty). The models themselves stay resident in VRAM.

Why it matters:

- Local model warmth is a real operational concern that most local agent tool servers ignore. Reloading a 1B reranker on every query turns a 50ms request into a 5s request.
- The pattern generalizes: any MCP server that owns expensive state (models, DB connections, file watchers) should expose an HTTP mode for shared deployment, not assume stdio subprocess-per-client is fine.
- The idle disposal with transparent recreation is the right tradeoff: the working set stays warm, but memory doesn't leak on idle servers.

Worth your time if:

- You are building a local MCP server with expensive initialization.
- You have multiple agents (Claude Desktop + Claude Code + something custom) all hitting the same tool and paying model-load latency on each.

### Typed Sub-Queries Exposed to Callers

What it does:

- Both the CLI and SDK let callers pass pre-expanded, typed queries instead of a single string: `{type: 'lex' | 'vec' | 'hyde', query: '...'}`.
- `lex` is BM25 with operator syntax (`"connection pool" timeout -redis`). `vec` is semantic similarity. `hyde` is hypothetical-document retrieval.
- Callers can mix: a lex query with exact terms, a vec query with a paraphrased intent, both fused and reranked together.

Why it matters:

- This makes the agent retrieval-aware. Most RAG APIs treat search as a black box and accept a single string. When the agent knows a file name or an exact phrase, it cannot tell the backend to treat that part literally.
- Exposing the fusion inputs lets the calling agent (or a higher-level planner) compose a query that reflects what it actually knows. This is a small interface change with outsized quality gains on corpora where exact match matters.

Worth your time if:

- Your agents know more about their queries than a single string can express.
- You want to give a higher-level orchestrator explicit control over fusion inputs.

### Query Expansion via a Fine-Tuned Small Model

What it does:

- Query expansion is handled by a purpose-built 1.7B model (`qmd-query-expansion-1.7B-q4_k_m`), fine-tuned by the author and distributed via HuggingFace.
- The expander produces a small number of alternative phrasings, weighted against the original (which stays at ×2).
- LLM responses are cached in the `llm_cache` table — same query, same cached expansions.

Why it matters:

- This is an argument against using frontier models as infrastructure. Query expansion does not need Opus-level reasoning; it needs reliable, low-latency paraphrasing. A fine-tuned small model is faster, cheaper, and runs on-device.
- The economics matter for any hot-path LLM call inside a retrieval pipeline: rerankers, expanders, intent classifiers. The question is less "which model is smartest" and more "what is the smallest model that does this job correctly."
- Caching expansions is free quality — the same query text always yields the same expansions, so there is no reason to pay twice.

Worth your time if:

- You have frontier-model calls in your retrieval hot path.
- You are weighing fine-tuning a small model against prompting a large one for a specific repetitive task.

### Smart Chunking With Scored Breakpoints and AST Fallback

What it does:

- Chunks target ~900 tokens with 15% overlap, but the cut point is chosen by a scoring algorithm over candidate break points (H1 = 100, H2 = 90, code fence = 80, horizontal rule = 60, blank line = 20, list item = 5).
- Within a 200-token window before the target, each break point is rescored with a squared-distance decay: `finalScore = baseScore × (1 - (distance/window)² × 0.7)`. A distant heading can still outrank a nearby line break.
- Break points inside code fences are ignored — code blocks stay whole when possible.
- For `.ts`, `.tsx`, `.js`, `.jsx`, `.py`, `.go`, `.rs`, tree-sitter AST nodes add additional scored break points (class/interface = 100, function/method = 90, type alias = 80, import = 60). Opt-in via `--chunk-strategy auto`.

Why it matters:

- Most production RAG systems still use fixed-size chunking or naive separator splits. The quality ceiling for retrieval is bounded by chunk boundaries — a relevant passage split across two chunks gets half the score of a passage contained in one.
- The scoring-plus-distance-decay formulation is a principled middle ground between "always cut at H2" (brittle) and "cut at token limit" (destructive). It handles the common case (a nearby strong boundary wins) and the edge case (no nearby boundary — fall back to the best available) without special cases.
- AST-aware chunking for code is non-negotiable for any retrieval layer over a codebase. Splitting a function in half is a mistake that no amount of reranking can fix.

Worth your time if:

- You are chunking markdown or code and getting inconsistent retrieval quality.
- You have observed that your best passages get split across chunk boundaries.

### Local-First With Content-Addressable Storage

What it does:

- Everything runs on device. Index lives at `~/.cache/qmd/index.sqlite`. Models cache to `~/.cache/qmd/models/`.
- Documents are content-hashed into 6-character docids. Results reference docids, which makes them stable across rename and cheap to diff for incremental re-embedding.
- SQLite schema: `collections`, `path_contexts`, `documents`, `documents_fts` (FTS5), `content_vectors` (chunk metadata), `vectors_vec` (sqlite-vec), `llm_cache`.
- Indexing is incremental by content hash — unchanged files are skipped on update.

Why it matters:

- Content-addressable docids make the tool surface robust to file movement. An agent that caches "this docid is relevant to authentication" can refer to that document even after it is renamed or moved.
- Single-file SQLite indexes are portable, inspectable, and trivially backed up. Most RAG stacks require a separate vector database service, which is operational overhead for a personal or small-team tool.
- Keeping everything local is the right default for personal knowledge bases. Sending meeting transcripts to a third-party embedding API is a policy hazard most teams do not want to audit.

Worth your time if:

- You are building single-user or small-team agent tooling and want to avoid a vector DB service.
- You need stable references to documents across file movement and agent sessions.

## What qmd Seems to Believe

- Retrieval is an interface problem as much as it is a ranking problem. The caller should be able to see and shape the fusion inputs.
- Small, purpose-built tools beat sprawling APIs. Four MCP tools are enough.
- The reranker should not destroy high-confidence retrieval results. Position-aware blending encodes this as a hard constraint.
- Contextual framing should be structural (path-scoped metadata), not textual (rewritten chunks). Pay once, apply everywhere.
- Frontier models are the wrong tool for repetitive inference in a retrieval pipeline. Fine-tune or use small models for hot-path calls.
- Chunking is the retrieval quality ceiling. Scoring boundaries beats fixed-size cuts.
- Local-first is the default. Cloud retrieval is an opt-in, not a starting point.

## Bottom Line

QMD is not a retrieval research contribution, and it is not pretending to be. It is a carefully designed retrieval tool with an agent-facing surface, and the surface is what makes it worth reading. Context trees, position-aware fusion, the four-tool MCP contract, and the HTTP transport for shared model warmth are all patterns that generalize beyond this specific project. Any team building retrieval tooling that agents have to use — not just call — will get value from studying the interface choices, even if they never ship qmd itself.
