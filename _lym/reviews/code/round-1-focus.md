---
round: 1
focus:
  - "Review range: at seed time HEAD equals the base `eba83180a793ce904f51492a268cdbab3f64e894`. Re-run the range: does it hold any commit or code change, and does that agree with the parent's `No bug fixed` entry and the change description's claim of no code edit?"
  - "Amended answer key: does anything the board entry under `## Goal` still asks for, as the `Added after Discussion` entry amends it, remain undone in the tree, including the `gatedNoGateStep` judgement and the recorded ruling in the change description?"
  - "Change description against the tree and `41c7557e0`: check each claim in `_lym/landing/summary.md` about what that commit deleted and shortened, where the match is used, what each test asserts present and absent, that `gatedNoGateStep` is the shortest prefix unique to the gated Step 4 fragment, and that no test covers the reported-failure wording."
  - "Merge danger: check the `Door` and `Blast radius` lines against the range and the format in the final-summary spec."
---
At seed time `git rev-parse HEAD` printed the range's base, so the diff to review may be empty.
The change description is then the main thing the run lands, and its claims are checkable against the current tree.
