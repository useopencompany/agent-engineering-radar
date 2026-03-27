# Agent Engineering Radar

Most writing about AI agents is either theory with no operating value or demos that fall apart under real workload. This repo is a filter.

We track the papers, posts, repos, and implementation patterns that actually help teams build better agents: more reliable tool use, cleaner orchestration, tighter evals, and fewer unforced errors.

Maintained by [Open Company](https://github.com/useopencompany) and contributors.

## What this repo is

This is a curated radar for people building agents in production or heading there soon.

For each area, the goal is to answer three practical questions:

- What is worth reading?
- What seems to work?
- Where are the failure modes?

## What this repo is not

- A hype feed
- A dumping ground for every new paper
- A benchmark leaderboard without context

If a resource does not change how you design, ship, or evaluate an agent, it probably does not belong here.

## Coverage

We organize the radar around the parts of agent systems that usually break first or matter most:

- Architecture and orchestration
- Tool use and structured outputs
- Memory and context management
- Planning and reasoning loops
- Evaluation and reliability
- Safety, permissions, and guardrails

## How to read the radar

Each topic will eventually land in one of three states:

- `Tracking`: worth watching, but we do not have a strong view yet
- `Documented`: important patterns and references are collected
- `Opinionated`: we have enough evidence to recommend a default approach

The point is not to look comprehensive. The point is to be useful.

## Editorial standard

We bias toward material that is specific, reproducible, and operationally relevant.

Strong additions usually include:

- A concrete claim
- Evidence from implementation, evaluation, or repeated use
- Clear limitations
- A reason an engineering team should care

Weak additions usually sound smart but do not survive contact with a real system.

## Contributing

Open an issue or send a PR if you have a resource that changed your mind or improved your system.

Include:

- A short summary of the idea
- Why it matters in practice
- When it works
- When it breaks

## Current state

This repo is still early. The taxonomy is here; the deeper writeups and references are what come next.

## License

[MIT](LICENSE)
