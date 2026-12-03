---
round: 1
focus:
  - "Reachability: in `internal/gatecli`, trace every path from a `gate test` call to a farm lease or farm run (`runGreenAware`, `farmBar`, `placeTier`, the budget re-run, and any other constructor of `execution` or caller of the farm leaser). Does a call in a plain git worktree reach any of them without passing the new `e.plain` bar?"
  - "Wiring: `TestFarmBar` sets `plain` on `execution` by hand, while `runTest` sets it from the `plainRoot` that `loadGate` returns. Check what `loadGate` returns for `plainRoot`, `inHub` and `location` in a plain worktree, and settle whether any existing or new test would catch a break of that wiring, judged under the rubric's test-economy bullet."
  - "Bar order and message: with `e.plain` placed after the farm-key, host, overlay and checkout cases and before the `pool == nil` case, what does `asksForFarm` print for a plain-worktree call, including one with `--host farm`? Is the stated reason true and consistent with the neighbouring bars?"
  - "Docs: read the changed sentence in `internal/gatecli/doc.go` with the sentence after it (the one opening with `So red-first runs never go`) and the rest of the farm and plain-worktree text there, and `farmBar`'s doc comment. Do they still read correctly, and does any other repository text on where farm runs or plain-worktree runs go now disagree or need the change?"
  - "Claims: check `_lym/landing/summary.md` and the commit message against the code, including that a call with another call's listener could lease the farm before this change, that a plain worktree is inside a hub and holds slots of its own, the `Root-Cause:` trailer, and the Merge danger door and blast radius."
---

Seed for round 1.
The range is one commit touching `internal/gatecli`, measured against a decision record that holds the board entry alone, with no later amendments.
The entry asks for a `farmBar` reason for a plain worktree and a `TestFarmBar` row for it, and records its failure scenario as unverified by a run.
