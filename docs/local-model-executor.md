# Designing for a local executor

![Designer, executor and gate](img/executor-design.svg)

## The role split

MGI assigns work by role instead of using one model for everything:

- A **designer** is a stronger model. It can be a hosted frontier model or a large
  local one. It writes the behavioral specification and splits the work into bounded
  items. Its work is low-volume and needs judgment, so a slow model is acceptable here.
- An **executor** is a local model. It implements one item at a time and does the
  debugging and the check loops. This is where most tokens are spent, and running it
  locally keeps those tokens at no marginal cost.
- A **deterministic gate** decides whether an item is done. Neither model's own
  judgment does.

Because the backend layer is model-agnostic, each role can point at a different
server: a local llama.cpp model, or any OpenAI-compatible endpoint. Each role then gets
a model that fits its job.

## How local executors fail

The mechanisms below each answer a failure that was seen in real campaign runs:

- **Extending large documents.** Local and low-bit models reliably write a fresh,
  bounded fragment, but they loop when asked to extend a large existing document.
- **Analysis paralysis.** The model reaches a correct diagnosis and then keeps reading
  instead of editing.
- **Re-running unchanged checks.** The model runs the same check again without having
  changed anything.
- **Scratch-file loops.** When blocked, the model writes progress notes to a scratch
  file instead of the deliverable.
- **Relearning.** A fresh session re-derives what the previous session already found.

## Mechanisms

**Bounded items.** The designer writes items that a local model can finish: fresh
fragments with a mechanical merge afterwards, not "extend this file". The plan
rulebook enforces size bounds per executor. The gate checks that the deliverable is
covered, so an empty deliverable cannot pass.

**Phase shaping (writing tasks).** A writing item moves through three phases:
investigate, then draft, then refine. In the draft phase the read tools are removed,
so the only move left is to write. This forces convergence on generative work. It is
wrong for debug work, which needs reads and the shell. Debug items use the next
mechanism instead.

**Debug loop (check-verified tasks).** The harness does not add a separate "run the
check" tool that the model would have to learn to use. It intercepts the shell command
the model already uses to run the check, and it adds the harness's computed answer
before the raw output: pass or fail, what changed since the last run, and how many
edits were made. The raw output itself is never replaced. If nothing in the worktree
has changed, the cached result is served. The cache key is a fingerprint of the
worktree, so a stale result is never presented as current. Reads between check runs
have a budget. Past that budget, an extra read is declined, but the read tool is not
removed.

**Flail detection.** This flags reads far exceeding edits with no progress. It ran in
shadow mode first, so its thresholds could be measured before it was allowed to act.

**Selection by gate.** When an item is attempted more than once, the winner is chosen
by check results, not by a model vote. See [campaign-lifecycle.md](campaign-lifecycle.md).

**Memory of outcomes.** Every attempt records its result once, including failures. See
[context-and-memory.md](context-and-memory.md).

**Honest exit and escalation.** If the executor declares completion while the gate is
red, the item goes to review. It does not keep grinding. An item that is too hard is
re-split by the designer, or routed to a stronger model.

## The liveness rule

At every state the harness can be in, the tools offered to the model must include an
edit tool, plus the tool that resets or satisfies whatever constraint is currently in
force.

This rule came from two designs that passed review and then failed on live runs. The
first added a dedicated check tool, and the model never used it. The second capped
reads by removing the shell from the offered tools. The shell was also how the check
ran, and running the check was what reset the read budget, so the model was left with
a constraint it could not satisfy. Both were removed. Any change to a convergence
mechanism now ships with a test that walks the offered tool set through every
controller state, plus a live smoke run. Unit tests that call tools directly cannot see
this class of failure.

## Serving notes

A single local model server is shared by interactive users, campaign items and
subagents, through the priority scheduler described in
[architecture.md](architecture.md). Reasoning effort is a per-role setting. Long
reasoning traces kept from turn to turn can fill the context window and cause
compaction to evict tool results. For executor work the harness can therefore keep
reasoning effort low and drop old reasoning from the history.
