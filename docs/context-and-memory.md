# Context and memory

![What the model sees each step](img/context-and-memory.svg)

## Compaction

Compaction is triggered in only two places: proactively at the start of a step when
the conversation is over budget, and reactively when the model server reports a
context overflow. Three strategies are available:

- **Truncation:** drop the oldest material.
- **Observation masking:** keep the last few tool results in full, and replace older
  results with a one-line note that says how to get them again. This is the default.
- **Summarization:** ask the model to summarize the evicted history.

Masking is the default because published comparisons find that it matches
model-written summaries at a lower cost. Reasoning from older turns can also be
stripped. History that is
evicted is written to a transcript on disk, so it is not lost, and the session log is
never rewritten.

Two refinements came from runs that went wrong:

- **A read ledger.** The ledger records what has already been read and survives
  compaction. A compacted session can see that it already paid for a piece of context,
  instead of quietly reading it again.
- **The placeholder keeps its instruction.** A masked result must still tell the model
  how to get the content back. A blank slot leaves the model with no way back to the
  real output.

## Pinned constraints

Operator constraints and the item goal are not stored in the message history. They are
appended to the end of each request when it is built. Compaction only ever sees the
history, so it cannot drop a constraint. Published work has measured agents breaking
constraints more often after the constraint was compacted out of context. Keeping
constraints out of the history closes that failure.

The agent's working notes are handled the same way. The agent maintains them with a
tool, and they are re-attached on every step.

## Scoped memory

Memory is a store of short entries organized as a tree that follows the campaign:

- The **root** holds the campaign's design brief, which acts as law for every item.
- Each **item** writes only at its own level. It reads its own level and the levels
  above it. It cannot read sibling items. Each session reads a snapshot taken when it
  opens.
- Recall has a **token budget**. Entries from the item's own level are recalled first,
  and entries from ancestor levels fill the remaining budget. Entries are scored by
  recency, importance and relevance. Relevance comes from an embedding model when one
  is available; when it is not, the score falls back to recency and importance.
- Recall is appended at the end of every request, like the pinned constraints, so it
  survives compaction.
- Recalled text is **framed as untrusted data**. Recalling an entry written by another
  session taints the run (see [safety-and-sandboxing.md](safety-and-sandboxing.md)).

The agent writes memory with a "remember" tool and queries it with a search tool. The
harness also writes some entries itself:

- **Write the outcome once.** Every attempt records its result exactly once, including
  failed attempts. The next attempt starts from what was learned, not from a re-derivation.
- **Hygiene.** Stale or wrong entries can be invalidated or superseded. Important
  entries are re-checked. A gate failure that taught nothing does not write an empty
  entry. This rule came from a run whose memory filled up with notes about a broken
  configuration, which the model then kept obeying after the configuration was fixed.
- **Consolidation** runs when a campaign finishes.

## Carry-forward

Memory carries what an attempt learned. Carry-forward carries what an attempt built:
a new campaign worktree can start from the best earlier tip instead of the main branch
head (see [campaign-lifecycle.md](campaign-lifecycle.md)). Between them, a fresh
context does not mean starting over.
