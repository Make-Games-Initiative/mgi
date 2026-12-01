# MGI: architecture of a coding-agent harness for local models

MGI is a coding-agent harness. It runs long, unattended coding work on a model you
host yourself, and it can also use any OpenAI-compatible API. The main idea is a split
of roles: a stronger model writes the specification and splits the work into items, a
local model implements each item, and a deterministic check decides whether the item is
done.

This repository describes the architecture only. It contains design documents and
diagrams. It does not contain the source code, which will be released separately.

![Architecture overview](docs/img/architecture.svg)

## The parts

**Agent core.** A library that runs the agent turn loop. It knows nothing about the
provider, the host, or the user interface. The host passes in four functions: call the
model, run a tool, summarize text, and collect finished subagent results. Run alone, the
same library is a terminal agent. Every server feature (scheduling, subagents, memory,
supervision, sandboxing) attaches to it through an explicit hook. When a hook is left
empty, the agent behaves like a plain command-line agent.

**Server.** A multi-user daemon that hosts one agent per session, each on its own thread.
On top of the core it adds identity, an inference scheduler, subagents, the campaign
runner, git worktrees, model lifecycle (start, stop, idle-stop of local model servers),
and a live event stream for clients.

**Clients.** A terminal client, a web app that installs as a PWA, and a thin desktop and
mobile shell. Clients watch sessions live and answer approval requests. Approvals go to a
human's client and are never granted by the server.

**Model backends.** Two provider families: a local llama.cpp server, and any
OpenAI-compatible endpoint. All provider-specific code sits in one place in the agent
core. Model profiles name a local model file or a remote endpoint. Remote API keys are
referenced by the name of an environment variable and are never stored.

## How a turn works

Each step of a turn does the same things. It checks whether the context is over
budget and compacts if so. It builds the request: history, plus pinned constraints,
working notes and memory recall appended at the end. It waits for an inference slot,
streams the reply, and runs any tool calls the reply contains. If the model server
reports a context overflow, the loop compacts and retries instead of failing. If the
model keeps proposing edits that get rejected, the turn ends rather than letting it
thrash. Details: [docs/architecture.md](docs/architecture.md).

## Campaigns

A campaign is a plan file with several items. Each item has dependencies and a verify
command. The plan file itself is the durable state, so a crash or restart resumes from
the file, not from conversation memory. Each item runs in a fresh session (a clean
context) inside the campaign's own git worktree. Its result is decided by a verify gate,
which classifies every run as pass, task failure, or harness error. A pass is
committed. A broken check is reported as a harness problem, not blamed on the model.
When every item has passed, a land step runs the gate against the exact commit and
opens or updates a pull request. Details: [docs/campaign-lifecycle.md](docs/campaign-lifecycle.md).

## Supervision

Between steps, a two-tier supervisor compares the run against its goal. Tier 1 checks
direction: does the work still serve the goal, given the agent's stated plan? Tier 2
checks evidence. It uses its own read-only tools and a digest that leaves out the
agent's reasoning, because a monitor that reads the agent's reasoning can be misled by
it. Cheap tripwires (no edits, nothing new, no progress) run first. The supervisor can
steer the agent or halt the run, but it never kills a run by itself: a halt parks the
item for a human. Details: [docs/supervision.md](docs/supervision.md).

## Safety

There are four layers around each tool call. First, each role and phase is offered
only the tools it needs. Second, mutating calls wait for a human approval in a client,
and when no approval policy is set they are denied. Third, an in-process policy applies
a path jail, a shell command policy and an egress allowlist, and fails closed. Fourth, agent
shell commands run in an operating-system sandbox. That sandbox uses a separate user, a
scrubbed environment, bubblewrap with seccomp, its own network namespace, and outbound
traffic through a proxy only, and the harness's own state is mounted read-only. The next
step under design is one microVM per session. Details:
[docs/safety-and-sandboxing.md](docs/safety-and-sandboxing.md).

## Context and memory

Compaction works by observation masking. The last few tool results stay in full. Older
ones become a one-line note that says how to get the result again. Truncation and
model-written summaries are also available. Operator constraints and the item goal live
outside the message history and are added to every request, so compaction cannot drop
them. Memory is organized as a tree that follows the campaign. An item writes at its own
level and reads its own level and the levels above it. The campaign's design brief sits
at the root. Recall has a token budget and is marked as untrusted data. Details:
[docs/context-and-memory.md](docs/context-and-memory.md).

## Designing for a local executor

Local models fail in ways that frontier models mostly do not. They loop when asked to
extend a large document. They keep reading after they already have a diagnosis. They
re-run a check without changing anything. The harness responds with bounded items,
phase shaping, a debug loop that adds the gate result to the agent's own shell output,
flail detection, and selection by gate outcome. One rule came out of designs that failed
on live runs: never take away the tool that the current constraint needs. Details:
[docs/local-model-executor.md](docs/local-model-executor.md).

## Documents

| Page | Topic |
|---|---|
| [docs/architecture.md](docs/architecture.md) | Layers, the turn loop, scheduling, subagents |
| [docs/campaign-lifecycle.md](docs/campaign-lifecycle.md) | Plans, worktrees, the verify gate, best-of-N, landing |
| [docs/supervision.md](docs/supervision.md) | Tripwires and the two supervisor tiers |
| [docs/safety-and-sandboxing.md](docs/safety-and-sandboxing.md) | Approval, policy, OS sandbox, microVM direction |
| [docs/context-and-memory.md](docs/context-and-memory.md) | Compaction, pinned constraints, scoped memory, carry-forward |
| [docs/local-model-executor.md](docs/local-model-executor.md) | The designer/executor split and the mechanisms around the executor |

## License

The documents and diagrams in this repository are licensed under the Creative Commons
Attribution 4.0 International license (CC BY 4.0). See [LICENSE](LICENSE).
