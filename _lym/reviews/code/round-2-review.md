---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: LOW
    class: design
    location: internal/loomcli/pawlwiring.go#dropForkedAccounts
    summary: An account the operator sets in the beam's pair between Worktree-Create and its first mark is still dropped as a fork copy, against the board entry's 'unless the operator set one for it', and the third Design-decisions bullet of _lym/landing/summary.md still claims every key in the file at that point is a copy.
    fix: "Preferred, closing the window the board entry asks closed: in dropForkedAccounts, add a key to forked only when its value in the worktree beam.yaml still equals the value that file held at the commit the pair's records branch forked from, so a key the operator set or changed in the unmarked pair stays. Unverified: which fabricengine read returns a records path's content at the pair's fork point; fabriclayout.ConfigChanges (filled for Finalize's notice) carries a Base content per file read at a fork point between two weft branches and may serve, and fabricengine.ReadOriginFor's Origin was not read for a fork SHA. If no such read exists, the other choice is to accept the window: then rewrite the third Design-decisions bullet of _lym/landing/summary.md to say that a value set in the unmarked pair before its first mark is dropped too, which can happen only while Preflight, Record-Write or Beam-Up is halted, and add the same sentence to docs/reference/claude-accounts.md after 'A key set in the beam later is its own and stays'. Either way, update the summary bullet so it no longer reasons from 'no one can set a value for the beam before its pair exists'."
prior:
  - id: F1
    status: resolved
    answer: dropForkedAccounts now runs Unset only for forked keys and commits the worktree beam.yaml whenever AnchoredPathHasContent finds it, so a removal left uncommitted by a failed commit is committed by the next call while the pair is unmarked. StageAndCommit's diff --cached --quiet branch returns committed=false for an unchanged file, so a clean re-run makes no commit, and a pair with no beam.yaml skips the commit. The second pair of TestPawlDeps_MarkBeamDropsTheAccountsTheBeamForkedWith holds the uncommitted-removal path.
  - id: F2
    status: open
  - id: F3
    status: resolved
    answer: configChangeNotice skips beam.account and beam.task_account only when deps.PullRequest.BeamRecord is set, which internal/loomcli/landingdeps.go wires only for the pawl recipe, so only a beam's landing; a task's landing still names both, and TestFinalize_ConfigChangeNotice has a row for each.
---

### [LOW] An operator's account set in the unmarked beam pair is dropped as a fork copy

**Location:** `internal/loomcli/pawlwiring.go#dropForkedAccounts`

**Issue:** Carried from round 1 and ruled in scope by the parent; the code did not change for it this round.
`lym beam create` records the board entry's beam flag before it starts the pawl run, and `internal/hubgeom/buttons.go` `pairIsBeam` reads that flag, so from Worktree-Create on the pair is treated as a beam by `engineWorktreeKind`.
`lym claude account set` or `lym config beam --set account=…` run in it then writes the worktree `beam.yaml`.
`dropForkedAccounts` acts on every account key the worktree file holds while the origin record is unmarked, so a value written while Preflight, Record-Write or Beam-Up is halted, including a halt of the drop's own commit, is removed and committed at the next `lym loom resume`.
The board entry asks the beam to leave the key out "unless the operator set one for it".
The summary's third Design-decisions bullet reasons that no one can set a value before the pair exists, but the drop runs after the pair exists, so its conclusion does not follow.
The code comment ("A marked pair is left as it is, since the keys its file holds are its own") and the reference doc ("A key set in the beam later is its own and stays") are silent on a key set before the first mark.
The window is narrow, since the rows before Beam-Up are Go producers that spawn no agent, so the severity stays LOW.

## Focus notes

- Halts in the drop: an Unset whose commit failed leaves the file changed and the pair unmarked, and the next call commits it; a commit that landed before `MarkBeam` failed leaves nothing staged, and the next call's `StageAndCommit` returns uncommitted with no error; a pair with no `beam.yaml` never calls Unset (no key resolves to the worktree file) and skips the commit, so `git add` never sees a pathspec that matches nothing. Unset never deletes the file, since it writes a comment into an emptied layer. The second pair of the integration test holds the uncommitted-removal state a failed commit leaves.
- The notice skip: the focus names `worktreeOwnBeamKeys`, which the tree no longer holds; the skip now lives in `configChangeNotice`'s `unnamedBeamKeys`. It reaches only a beam's landing, and the comment's reason (a new beam dropped its forked values, a later value is the beam's own) holds for that landing. A task's landing still names both keys, which fits the reference's "A task's own worktree files never set either key": such a change is unexpected and worth the notice.
