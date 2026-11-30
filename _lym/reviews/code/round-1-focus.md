---
round: 1
focus:
  - "Root cause against the observed case: trace the `waiting` hook `checklistPoll` receives and the one behind `lym loom status`'s `waiting` field, from wiring to every input each reads. Can status report a wait (such as Finalize's running verify) while the pane's hook returns an empty note or none, for example through a different location, run, process state or a nil hook? Does the range's change remove that, and does the `Root-Cause:` trailer name it?"
  - "Truth of the fallback line: is there any wait a running, paused, blocked, failed or other non-terminal state can be in that the wait hook does not report, so that `waiting on no gate, lock, verify or agent` or `waiting on a resume` is false? Check each claimed source against what the hook reads, and check every `shedengine.State` value, including any that still reaches `waiting on nothing`."
  - "Frame shape for the new interpolated text: can the hook error, the pause reason or `CurrentProducer` be multi-line or empty, and what does the pane then draw, given that other consumers may treat the wait line as the single last line of the frame?"
  - "Landing the change elsewhere: do specs, docs, help text or comments in the repository still describe the wait line or the handling of a hook error the old way, and does every doc comment the range touches (including `checklistPoll`, `checklistInput` and `checklistWaitLine`) match what the code does in each branch?"
  - "Scope against the board entry: it asks for the current row and what it does when the run is not truly idle. Does each non-idle branch give that, and does the change description's claim about what the hook covers and what the status file records hold against the code?"
  - "Test coverage of added behaviour: which new branches of `checklistWaitLine` does no test row reach, and which does a row reach only in its empty-input form?"
---

Seed focus for round 1, drawn from the decision record's `## Goal` and the diff of the review range.
