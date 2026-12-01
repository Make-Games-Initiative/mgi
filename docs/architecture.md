# Architecture

![The agent turn loop](img/turn-loop.svg)

## Two layers

MGI has two layers. The lower layer is an agent library. It owns the turn loop, the
tool registry, compaction, memory and the supervisor. It is provider-blind and
host-agnostic: the host passes in a function that calls the model, one that runs a tool,
one that summarizes text, and one that collects results from finished subagents. The
upper layer is a server that hosts the library, one agent per session on its own thread.

Every capability the server adds attaches to the library at a named hook. These include
admission control for inference, subagent spawning, memory, supervision, sandbox tiers
and approval routing. The standalone terminal agent leaves every hook empty and behaves
like a plain command-line agent. This keeps the core small and testable, and lets the
same loop serve an interactive user, a campaign item and a subagent.

## The turn loop

A turn is a sequence of steps. One step is one model call plus the tools that call
asks for.

1. **Step start.** Check the interrupt flag and collect results from any subagents
   that finished since the last step.
2. **Budget check.** If the conversation is over its token budget, compact it first
   (see [context-and-memory.md](context-and-memory.md)).
3. **Build the request.** Copy the history and append, at the end, the pinned
   constraints, the agent's working notes and a budgeted memory recall. These additions
   are never written back into the history.
4. **Acquire an inference slot** from the scheduler, for this turn's class.
5. **Stream the reply.** If the model server is temporarily out of capacity, back off
   and retry. If it reports a context overflow, compact harder and retry. If that is
   still not enough, truncate the largest message, and only then end the turn
   gracefully. The loop never ends with a bare error.
6. **Run tools.** Each call goes through schema gating, policy, approval and the
   sandbox. Tool output is capped. Large output is written to disk, and the model gets
   a short handle it can use to read pages of it.
7. Repeat until the reply contains no tool calls, the agent declares the task complete,
   or too many edits in a row have been rejected.

An interrupt is checked between streamed frames and at each step boundary. When a
turn is cut off, the history is repaired so that every tool call still has a matching
result.

## Tools

The tool set is offered per session, and the offered set can be restricted per role
and per phase:

- file tools: read, write, edit, list, glob, grep
- a shell tool, which is also how the agent runs tests and checks
- web fetch, which treats all fetched content as untrusted data
- optional code-comprehension tools backed by a retrieval service: ranked search, a
  repository map, a file outline, dependencies, reverse references, tests that cover a
  symbol, and type hierarchy
- subagent tools: spawn and wait, spawn in the background, check, collect, cancel
- memory tools: remember, search
- a "task complete" signal in loop mode, and a bounded question to the owner, where the
  default answer is "no"

Edits are matched in tiers: exact, then ignoring trailing whitespace, then ignoring
indentation. A syntax check runs before an edit is written. Writes are atomic, and the
previous contents are backed up first.

## Inference scheduling

One local model server is a shared, scarce resource. The server puts a single
scheduler in front of it. The scheduler has a global concurrency cap, a reserved lane
for interactive users, and strict priority: interactive first, then subagents, then
background loops, first-in first-out within each class. A subagent that is blocked
waiting on its children gives up its slot, so fan-out cannot deadlock the scheduler.

## Subagents

An agent can fan work out to child agents. Each child is a full session hosted by the
same server. Children inherit the parent's sandbox policy. A child's sandbox tier can be
raised but never lowered, and a child's tools are the intersection of the parent's
effective tools and the tools the request names. Fan-out therefore never widens what
the system can reach. Nesting depth and fan-out width are capped. Results come back as
short digests that are delivered at the parent's next step boundary.

## Server surface

The server exposes an authenticated HTTP API and a WebSocket event stream. One event
type is used for both live updates and history, so a client that reconnects can replay
the session and then continue live. Identity can come from a local token, from OIDC
sign-in (authorization code with PKCE, state and nonce), or from scoped script tokens.
Sessions, campaigns, questions and the work queue belong to their owner or to an
admin. Every response carries a strict content security policy, and every request has
its Host and Origin checked.

The server also manages local model servers. It starts a configured preset when
needed, probes the context size the model actually serves, stops the model after an
idle period, and lets a client switch between a local model and a remote
OpenAI-compatible one.
