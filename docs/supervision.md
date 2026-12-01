# Supervision

![Two-tier supervision](img/supervision.svg)

## Purpose

A local model left to run unattended for hours can drift away from the goal, stall,
or report progress it has not made. The supervisor does no primary work. At
checkpoints it compares the run against the stated goal and returns one of three
verdicts: continue, steer, or halt.

## Checks, cheapest first

**Tripwires** are deterministic and cost no model call. They look for long stretches
with no edits, repeated actions with nothing new, and no measurable progress. When a
tripwire fires, the agent is steered. If the same stall keeps firing, the run is
paused.

**Tier 1 (direction)** asks whether the work still serves the goal. It sees the goal
and the agent's own stated plan and reasoning, and it reconciles the two. Its usual
output is a steering note.

**Tier 2 (evidence)** checks the agent's claims against the artifacts: the files,
the diff and the check output. It uses its own read-only tools. It is given a digest of
the run that leaves out the agent's reasoning on purpose. A monitor that reads
reasoning can be persuaded by it, and reasoning can be made to look aligned while the
work is not. Tier 2 checks what was produced, not what was said about it.

## What a verdict does

- **Continue:** nothing is changed.
- **Steer:** a short message is added to the agent's next step.
- **Halt:** the loop stops and the item is parked for a human with its evidence. The
  item is not marked failed.

The supervisor never kills a run by itself. This conservatism is what makes it safe
to remove the hard turn cap: a run can go as long as it is making progress, and a
human decides what happens to a halted one.

## Related guards

Several smaller guards sit next to the supervisor:

- **Breakers.** A run of consecutive backend errors, or of empty turns, ends the turn.
  So does a run of consecutive rejected edits.
- **Flail detection.** This flags a pattern where reads far exceed edits with no
  progress. It was first shipped in shadow mode, so its signals could be measured
  before it was allowed to act.
- **Verify-gap classification.** A broken check is reported as a harness problem, not
  as a task failure (see [campaign-lifecycle.md](campaign-lifecycle.md)).
- **Owner questions.** An agent can ask its owner a bounded question. The question has
  a timeout and a safe default answer, which for yes/no questions is "no".
- **Manual stop.** A stop request from any client ends the campaign cleanly. The
  current item is reopened, not failed.

## Direction

The current checkpoints run between turns. One turn can last a long time with a slow
model, so the design direction is to move every hook to the step boundary. Operator
messages, stall checks and cancellation would then take effect within one model call,
instead of after a whole turn.
