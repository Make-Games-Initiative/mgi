# Safety and sandboxing

![Layers around a tool call](img/sandbox-layers.svg)

## Principles

- **Fail closed.** If there is no approval policy, mutations are denied. If the
  sandbox is unavailable, there is no shell. Any ambiguous state resolves to "no".
- **Approvals belong to humans.** An approval request goes to a human's client. The
  server never grants one by itself.
- **Fan-out never widens reach.** A subagent's tools are the intersection of its
  parent's tools and the ones it asks for. Its sandbox tier can only be raised.
- **The agent cannot edit its own jail.** The harness's state, configuration and hooks
  are read-only inside the sandbox. A known class of jail escape works by having the
  sandboxed code write the agent's own config file. This rule closes that path.

## Layer 1: schema gating

Each role and phase is offered only the tools it needs, and a tool that is not offered
cannot be dispatched. This is the cheapest least-privilege control. The phase and
debug-loop mechanisms in [local-model-executor.md](local-model-executor.md) are built
on it. It has one hard limit, the liveness rule: the offered set must always include
an edit tool and whatever tool the active constraint needs.

## Layer 2: approval

Mutating tool calls (writes, edits, shell commands) produce an approval request.
Approval requests appear in the web app, the terminal client or the mobile shell. The
user approves or denies each request. The built-in assistant follows
the same rule. Assistant actions that change state (answering a question, stopping a
campaign, reordering work) create a pending action, and that action runs only after a
human taps to confirm it. The pending action can be used once and expires after a few
minutes.

## Layer 3: in-process policy

Every file, shell and network tool goes through a policy check before it runs. File
tools are jailed to the workspace. Shell commands are checked against a command policy.
Model-supplied URLs must pass an egress allowlist and a check that blocks loopback,
private and link-local addresses. The address check runs on every redirect and on every
DNS answer the connection actually uses. Files the harness writes in its own state
directory never follow symbolic links.

## Layer 4: operating-system sandbox

Agent shell commands run inside an OS sandbox:

- a separate, unprivileged user, with a scrubbed environment so no server secrets are
  visible
- bubblewrap with a seccomp filter
- a private network namespace, with outbound traffic allowed only through a proxy
- the harness state directory mounted read-only, with other sessions' transcripts and
  memory masked
- per-project persistent caches, so builds stay fast without sharing a writable home
  directory

Git operations that the server runs for itself have hooks disabled and a scrubbed
environment, and they check which repository they are operating on.

## Untrusted content and taint

Content from outside the current session is framed as data, not instructions, when it
enters the context. This covers web pages, memory written by another session, CI
summaries and assistant replies. Fetching a web page, or recalling memory written by another session, also marks the
run as tainted.
The taint log is stored where the agent cannot reach it. A tainted campaign can still
land, but it is never queued for merge automatically. A human looks first.

## Direction: microVMs

The design direction is one microVM per session, with a broker for secrets and egress
outside it, so that a kernel boundary sits around all tool execution. The sandbox
interface already has a tier reserved for this.
