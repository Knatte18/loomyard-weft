# Review prompt: read a state's writer before a finding narrows when a hook acts on it

`review-prompt-read-state-writer` · Note · enhancement, burler, stencil

Imported from [issue #327](https://github.com/Knatte18/loomyard/issues/327).

**What happened.** In a Code-Review round (round 1), a review finding read a hook as keyed on one field of a state record.
Its proposed fix narrowed when the hook acts, and its proposed test row built a record to match.
The record's producer never writes that combination of fields, so the proposal made a reachable behaviour unreachable.
The fixer applied the proposal as written, and only the fix-proposal self-check fork caught it.

**Why it is abnormal.** A review proposal that rests on a state no writer produces passes its own proposed test while removing real behaviour.
One late check stood between it and the branch.

**What to do.** Have the review prompt require the reviewer to read the writer of a state before proposing a finding that narrows when a hook acts on that state.
A proposed test row should build only states a writer produces.

Provenance: task `parked-run-state`, note `burler-code-r1.md`.
