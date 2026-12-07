---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/gatecli/detachfront.go#joinable
    summary: An ended, undelivered run over a changed tree is now replayed with its own exit code, so a poll after an edit gets exit 0 for a tree it never tested, which the issue's join of a running call does not license.
    fix: "In `joinable` (internal/gatecli/detachfront.go), add a case before `case run.hasExit` that returns false when `run.hasExit && run.treeChanged()`, so an ended run over a changed tree is superseded and the call starts a fresh run over the current tree, as before this change; a running run over a changed tree keeps joining. Change the `TestJoinable` rows `EndedRunUnderChangedDirtyPaths` and `EndedFixingRunUnderChangedDirtyPaths` (internal/gatecli/detachfront_test.go) to `want: false`, keeping `wantTreeChanged: true`. Reword the help of both verbs (internal/gatecli/cli.go, internal/gatecli/cardverify.go), the `startOrJoin` and `joinable` doc comments, internal/gatecli/doc.go:877-880 and docs/overview.md:1156 so they say a call joins a run still going after an edit and starts over once that run has ended. The `TestDecideReplay` and `TestFrontReplay_DeliveredMark` tree-changed rows stay, since a joined running run can still end within the call."
    origin: lens:code-correctness
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/gatecli/green.go#stillOnTree
    summary: A joined run now goes on past an uncommitted edit made after its start, and recordPass checks only HEAD's tree, so a pass over the edited files is recorded green for the clean start tree and carried to it, the hub record included.
    fix: "In `stillOnTree` (internal/gatecli/green.go), after reading HEAD's tree, also call `verifytree.DirtyPaths(g.root)` and report false when it errors or returns any path, since `openGreen` opens a green record only for a clean start; drop the doc comment's `Bound:` line about an uncommitted edit and say the worktree must still be clean. `verifytree` is already imported in package gatecli (internal/gatecli/starttree.go); green.go needs the import. Unverified: that `verifytree.DirtyPaths` reports no path the gate run writes itself; the clean start read by `readStartTree` suggests it does not."
    origin: handler
  - id: F3
    severity: LOW
    class: design
    location: internal/gatecore/detach.go#DecideReplay
    summary: When the output copy fails, the run stays undelivered but the tree line still tells the caller that running the same command again runs over the current tree, while the next call replays the same old run.
    fix: "In `DecideReplay` (internal/gatecore/detach.go) set `TreeChangedLine` to `facts.TreeChanged && !facts.CopyFailed`, and add a `TestDecideReplay` row with `TreeChanged: true, CopyFailed: true` expecting `TreeChangedLine: false, MarkDelivered: false`."
    origin: lens:code-correctness
  - id: F4
    severity: LOW
    class: design
    location: internal/gatecli/detachfront.go#readJoinState
    summary: After a fixer, a failed tree.json rewrite removes the file, and treeChanged then compares the current tree with an empty record, so the poll answers tree_changed true and invites a --restart that abandons the fixer's re-run.
    fix: "Add a `hasRecorded bool` field to `joinState` (internal/gatecli/detachfront.go), set it from `readRunFile`'s found result in `readJoinState`, and have `treeChanged` return false when it is unset, since the run's tree is then unknown; add a `TestJoinable` row with no recorded tree expecting `wantTreeChanged: false`."
    origin: lens:code-correctness
  - id: F5
    severity: LOW
    class: consistency
    location: internal/gatecli/doc.go:13
    summary: The package doc's full form of lym gate test lists every flag but the new --restart, and the card-verify form at doc.go:962 omits it too.
    fix: "Add `[--restart]` after `[--wait]` in the form at internal/gatecli/doc.go:13, and write the card-verify form at internal/gatecli/doc.go:962 as `lym gate card-verify [--restart] <card id>`."
    origin: lens:code-affected-set
  - id: F6
    severity: LOW
    class: consistency
    location: internal/gatecli/cli.go#newCommand
    summary: "The --restart flag text of both verbs promises to abandon the run when the tree changed, but an edit to an already-dirty file or to the plan under _lym is no change to the tree identity, so such a --restart silently joins the old run."
    fix: "In the `--restart` flag text in internal/gatecli/cli.go and internal/gatecli/cardverify.go, replace `when the tree changed since` with `when HEAD's tree or the dirty paths changed since`, so the flag names the identity it compares."
    origin: handler
  - id: F7
    severity: LOW
    class: scope
    location: contracts/stencils/webster/webster-body-implementer.md:146
    summary: The stencils that tell agents to run the same command again after done false never say that a result after an edit can be for the earlier tree, so an agent takes the exit code as a verdict on its current tree.
    fix: "After the sentence at contracts/stencils/webster/webster-body-implementer.md:146 add one sentence: a result whose call answered `tree_changed: true`, or whose stderr says the tree changed since the run started, is for the earlier tree, so run the same command again for the current one. Add the same clause to contracts/stencils/darn/darn-fragment-make-change.md:16, contracts/stencils/weaver/weaver-template-batch.md:139 and contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md:7."
    origin: lens:code-affected-set
---

### [MEDIUM] An ended run over a changed tree is replayed with its stale exit code

**Location:** `internal/gatecli/detachfront.go#joinable`
**Issue:** `joinable` no longer compares trees for an ended run, and `DecideReplay` keeps the run's own code whatever `TreeChanged` says.
So an agent that got `done: false`, edited after the run ended, and polled gets the old tree's exit code, 0 included; only a stderr line says otherwise.
Before the change that call superseded the ended run and tested the current tree.
The issue asks to join a *running* call so its progress is not lost; an ended run has no progress to save, and replaying it trades a correct verdict for a stale one.
The change description records this as the writer's own design decision, which is a claim, not the measuring stick.

### [MEDIUM] A joined run records a green pass for content its start tree never held

**Location:** `internal/gatecli/green.go#stillOnTree`
**Issue:** `recordPass` checks only that HEAD's tree is unchanged; the `Bound:` line in `stillOnTree`'s doc comment accepts an uncommitted edit during the run.
Before this change, the poll that follows such an edit expired the run's lease, so the runner ended before later tiers recorded anything.
Now the poll joins and renews the lease, so the run goes on compiling the edited files and records its passes for the clean start tree, in the worktree's and the hub's green record.
A later call on that tree carries a pass that its content never earned.

### [LOW] The tree line's way forward is false when the replay stays undelivered

**Location:** `internal/gatecore/detach.go#DecideReplay`
**Issue:** `TreeChangedLine` is set independently of `MarkDelivered`; with a failed copy the next call joins and replays the same run, not a run over the current tree.

### [LOW] A removed tree record reads as a changed tree

**Location:** `internal/gatecli/detachfront.go#readJoinState`
**Issue:** `rewriteTreeIdentity` removes `tree.json` when its write fails, and `treeChanged` then reports a change that may not exist, inviting a `--restart` that abandons the fixer's re-run.

### [LOW] The package doc's verb forms omit --restart

**Location:** `internal/gatecli/doc.go:13`
**Issue:** The full form lists every flag of `lym gate test` but the new one; the card-verify form at `:962` lists none.

### [LOW] The --restart flag text overstates what counts as a changed tree

**Location:** `internal/gatecli/cli.go#newCommand`
**Issue:** The tree identity is HEAD's tree and the dirty paths, so an edit to an already-dirty file or a plan edit under `_lym` leaves `treeChanged` false, and `--restart` joins with no word that it did; the package doc's bound says so, the flag text does not.

### [LOW] The polling stencils do not mention a result for an earlier tree

**Location:** `contracts/stencils/webster/webster-body-implementer.md:146`
**Issue:** Each polling stencil tells agents to run the same command again and take its result; none says a result after an edit may be for the earlier tree, which the new `tree_changed` key and stderr line signal.

## Rejected

- code-correctness F4, a repeated `--restart` superseding the caller's own run after a further edit: the caller's command explicitly asks to start over on a tree change, and that is what the flag text promises.
- code-tests LOW, the `ARunUnderAChangedTreeSaysSo` row of `TestAnswerRunGoing_Envelope` duplicating the integration step: the row is the cheap tier-0 pin of the envelope key, while the integration step is a broad flow; a cheap row for a corner is what the testing rules ask for.
- The `lockKey` going answer passing no tree change: the front has not read the tree there, and nothing it says is false.
