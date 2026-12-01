# Campaign lifecycle

![Campaign lifecycle](img/campaign-lifecycle.svg)

## The plan is the state

A campaign is a plan file. It lists items, and each item has a goal, its dependencies,
a way to verify it (a shell command, review, or a human), and optional budgets. The
runner works through every ready item and writes the status and evidence for each one
back into the plan file, using an atomic write, after every transition. A crash or
restart resumes from the file and never from conversation memory. On restart the
runner first repairs interrupted state: an item left "running" is reopened, and the
dependents of failed items are blocked.

Before a plan starts, it is checked against a rulebook. The rulebook covers shape (the
plan parses, ids are unique, dependencies exist), size (items small enough for the
executor they are routed to), routing and cost caps. Settings that decide what runs
with the server's authority are server configuration and are refused when they appear
in a plan. The plan file also cannot sit inside a worktree that a campaign can write to.

## Worktrees and carry-forward

Each campaign runs in its own git worktree on its own branch. Items share that worktree
in order, and each passing item adds a checkpoint commit. A pre-push block is installed
outside the worktree, so the agent cannot push from it.

A new campaign worktree can be seeded from the best earlier attempt instead of from the
main branch head. This is called carry-forward. Partial progress from an earlier run of
the same plan is kept rather than rebuilt from scratch.

## One item

Each item runs in a new session with a clean context. The runner sets the session up
with:

- the item goal, pinned as a standing constraint that compaction cannot remove
- a memory level for this item, under the campaign's design brief
  (see [context-and-memory.md](context-and-memory.md))
- a supervisor (see [supervision.md](supervision.md))
- a subagent spawner

Before starting, the runner checks that the model endpoint answers. If it does not, the
item is flagged as a harness problem and does not count as a model failure. While the
session runs, the runner watches its event stream for completion, budget limits, stop
requests and supervisor halts.

There is no fixed cap on turns. Budgets, the supervisor and a manual stop bound a run
instead. An uncapped run depends on memory that survives compaction.

## The verify gate

When the agent says it is done, the item's verify command runs, and its result is
classified deterministically:

| Result | Meaning | What happens |
|---|---|---|
| Pass | The check ran and passed | Item marked done, checkpoint commit |
| Task failure | The check ran and failed | Retry, with a note in memory about what failed |
| Harness error | The check itself is broken (crashed, missing tool, timed out) | Reopen a few times, then park for review, with a high-importance memory note |

The third result matters. Without it, a broken check would be counted against the
model, and the model would keep trying to fix code that is not the problem. If the
agent declares completion while the gate is red, the item goes to review and the owner
is notified. The agent does not keep grinding. A check that prints a row per test must
also print a summary line, so that a passing run is distinguishable from a run that
printed nothing.

Some items set a checkpoint command. In that case the harness itself runs a
keep-the-best step between turns: it commits when the check improves and reverts when
it gets worse. The comparison is a delta against the previous result, so a failure
outside the item's scope that already existed cannot block a real improvement.

## Best-of-N

An item can be run as N independent attempts, each in its own worktree. The winner is
picked by execution, not by voting. A run that passes beats one that fails. Among
failing runs, fewer failing checks wins. A model judge is used only to break a
remaining tie. The winning worktree is adopted into the campaign worktree, and the
others are pruned.

## Escalation and re-planning

An item that fails in a way the executor cannot fix goes to a stronger designer
model. The designer either suggests a route or splits the item into smaller items,
which are spliced back into the plan. A failure on budget can trigger this re-split.
A human resolves any parked item as done or failed, and the runner then resumes.

## Landing

When every item has passed, a deterministic land step runs. It re-runs the gate on the
exact commit to be landed, pushes with a lease, opens or updates the pull request,
waits for the remote head to match, applies labels, and writes an audit record. The
gate script comes from the base branch and never from the candidate branch, so a change
cannot weaken its own check. A campaign that has read untrusted content can still land,
but it is never queued for merge automatically.
