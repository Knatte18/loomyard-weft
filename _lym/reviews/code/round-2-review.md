---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: decision
    location: _lym/landing/summary.md:81
    summary: The Goal asks for the package_budget_exempt row to be lowered or removed and reported to the orch, but nothing in the range carries that report; fabriccli's after median of 39.1 s is under the default 60 s budget while its row allows 80 s.
    fix: "For the run's parent: remove the `internal/fabriccli` entry (budget_sec 80) from the hub-wide `gate.package_budget_exempt`, applied by the hub orch from the prime worktree. Round 1's read of the hub's gate.yaml found that entry and no pairteardown entry; this round did not reread gate.yaml, so that content is unverified here. The fixer edits neither gate.yaml nor any message."
  - id: F2
    carries: F4
    severity: MEDIUM
    class: decision
    location: _lym/landing/summary.md:67
    summary: The timings were not taken the way the Goal names, a tier1 run with --host local and at most one rerun, and they show internal/pairteardown twice as slow after the cut (median 5.8 s to 12.7 s), because its subtests now run one after another on shared hubs.
    fix: "For the run's parent: take three `lym gate test --tier 1 --host local` runs of `./internal/fabriccli` and `./internal/pairteardown` at the merge base fdc4b477508eac6532aff1aafc9fefc6160d88a2 and three at HEAD, figures only a build of each commit gives. Then rule whether pairteardown's slower time is acceptable, or whether its flows should keep independent hubs in parallel subtests. Once those figures exist, the fixer replaces the summary's Measurements table with them."
prior:
  - id: F1
    status: resolved
    answer: "originOwnBranch (internal/fabricengine/pairbranch.go:253) now calls firstOnOrigin over pairBranchNames alone, code origin then records origin, and never runs runPairBranch or readPairOtherPrefix, so no ambiguity error can arise from other-prefix branches. Its doc comment states that it lists no branch under another prefix."
  - id: F2
    status: resolved
    answer: "Topology.RemoveRefusal takes remote and passes it to refuseRemoval (remove.go:547). pairteardown's refusal field, its closure and the EndSession call site pass req.Remote (teardown.go:133, :238, :345). No caller sets both Local and Remote, so the probe's localMode=false matches the removal path the request takes."
  - id: F3
    status: open
  - id: F4
    status: open
  - id: F5
    status: resolved
    answer: "summary.md's Merge danger now reads `**Door:** one-way`, which matches the origin deletes the follow-up job makes."
  - id: F6
    status: resolved
    answer: "The no-into clone is the step CloneWithoutIntoUsesTheResolvedCwd of TestCommand_CloneAndReconcileOverAClonedHub. It still asserts that the hub lies under the caller's cwd and that the anchor is the root anchor, so a broken --into default fails it."
---

### [MEDIUM] The package_budget_exempt row is neither lowered nor reported (carries F3)

**Location:** `_lym/landing/summary.md:81`
**Issue:** The amended Goal asks for the package's `package_budget_exempt` row to be lowered or removed, with the change reported to the orch, which edits it from the prime.
The range carries no such report.
The summary says only that both packages stay under the default 60 s budget, while fabriccli's exempt row still allows 80 s.
The parent holds this finding, and the decision record has no added entry since round 1, so it stays open.

### [MEDIUM] Timings not taken as the Goal names, and pairteardown got slower (carries F4)

**Location:** `_lym/landing/summary.md:67`
**Issue:** The Goal asks for `tier1` times with `--host local`, three runs before and three after, with at most one rerun.
The summary's table comes from `-count=1` integration runs with load averages of 18 to 35.
It shows `internal/pairteardown`'s median going from 5.8 s to 12.7 s, because its subtests now run serially on shared hubs.
The parent holds this finding, and no added entry settles it.

## Focus answers

- `originOwnBranch`: a remote removal of a pair made under another machine's prefix still goes ahead when origin holds a second branch of the slug under a different prefix.
  The read only asks `ls-remote` for the slug's own pair names (`fabriccore.PairBranchNames`: the prefixed name and the bare slug), through `firstOnOrigin` and `remoteHeadTip`, on the code origin and then the records origin.
  A failed lookup still returns its error, and `RefuseRemoval` turns that into `origin_unread`, which is intended.
- Probe parity: `RemoveRefusal(l, slug, force, remote)` runs `refuseRemoval(..., remote, false)`.
  `RefuseRemoval` asks `FieldPairOwnOrigin` only when `Remote && !LocalMode && OwnBySuffix`.
  The teardown probe passes `req.Remote`, and `removeThrough` takes `RemoveLocal` only for `req.Local`.
  Every caller found that sets `Local` leaves `Remote` unset (`fabriccli/remove.go:103`, `handover.go:287`, `originseams.go:171`, `leftover.go:41`, `leftover.go:119`).
  So the probe makes the same own-origin read as the removal that follows it.
  Only a fault in transit between the two reads can still refuse the removal after the session ends, and the existing `FieldPairOrigin` read already has that window.
  The comments at `remove.go:102`, `remove.go:542-546` and `teardown.go:50` state this correctly.
- `cli_test.go`: the no-into clone is a step of the clone flow, with its own fixtures and caller cwd.
  It fails if the hub lands outside the caller's cwd or the anchor is not `.`.
- Merge danger: `**Door:** one-way` matches the diff, since a remote removal now deletes the slug's own code and records branches on origin through the follow-up job.
  `**Blast radius:** fabric` names the module whose removal rules changed.
  The `pairteardown` change only threads `remote` through to fabric's probe.

## Rejected

- `internal/fabricengine/remove.go:58-59` says a branch ending in "/" and the slug counts as the pair's own "only while origin holds no task or records branch under one of the slug's own names".
  A removal without remote never asks origin, so the claim holds only for remote removals.
  `internal/fabriccore/removal.go`'s `RefuseRemoval` comment likewise still opens with "Origin is asked only for a pair with no worktree or local branch left" before naming the new exception.
  Both are wording imprecisions of LOW weight at most.
  An incremental round raises only BLOCKING findings, so neither is raised.
- Commit `80dcd0746`'s message still names `TestCommand_CloneWithoutIntoUsesTheResolvedCwd` as a top-level test, which `9880afca5` folded into the clone flow.
  The message is history, and the change description, which is current, describes the step correctly.
