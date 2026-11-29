---
round: 2
exclude_lenses: []
focus:
  - "D5 and D3 drift capture: can the main capture run at Dependency-Await, and at Drift-Baseline after D3's merge, given CheckMainCapture (internal/driftengine/checkmain.go), pairMergeBase (internal/loomcli/driftwiring.go) and the head comparison in internal/driftengine/await.go; is any claim about the merge fast-forwarding pinned?"
  - "D5 re-entry: walk a crash or halt after each step of Dependency-Await and Ahead-Await; which of the merge, capture, gate, fixer and lym loom decision add calls repeat, and what marks the merge record's merged state and aligned tip on each path, including what Parent-Align (internal/landingshed/fixer.go) then reads?"
  - "D5 step 3 and D7 stops: which parts of ParentAlign.Call (internal/landingshed/parentalign.go) run, how attempts are keyed, and for every Stuck the new rows can give, does its named way forward let the row pass and does a criterion reach it?"
  - "D5 step 8 and D7: by what edge does the run reach the amendment target and what bounds it; under which --by label does Go record an entry (internal/loomcli/decision.go); can a gate finding or a card-less entry end with no plan card carrying it?"
  - "D6 parked state: its place in the order of internal/runfsm/state.go, Act's answer (internal/runfsm/act.go), how the dobby's resume reaches the row, when the park mark is written, committed and cleared (goto, cancel, discard, Ahead-Check re-entry with its old plan-ahead record), and what a crash between mark and process end leaves"
  - "D6 and D9 readers and writers: how a machine with no pair reads the park mark (internal/pairteardown/runread.go, internal/fabricengine/originreads.go), and whether ahead_of survives the Bolt replay (internal/boardengine/replay.go) and is written when the run status is unchanged"
  - "D2: what ends the yield while a snapshot's plan is unapproved, given a yield ends the pass (internal/sheddriver/drive.go); can the plan-ahead record keep unknown keys in its chosen format through internal/state; do the new settings have defaults?"
  - "D6 resume and D10: does the wait follow B's current depends_on or only the recorded list, and does the term chosen for the dependency wait stay distinct from the parked driver in internal/loomcli/resume.go?"
---

No lens is excluded: each lens that ran has findings at MEDIUM or worse.
