---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/raddleparser/check.go:512
    summary: The foreign depends-unknown message repeats the separator of the `<hub shortname>:<slug>` form as a literal, although boardengine.ForeignRefSeparator is its one named constant (PATTERN-code-conventions).
    fix: "In `dependencies()` at check.go:512, drop the literal form from the way forward, since the error CheckForeignDependency returns already names the form, built from the constant, for a malformed value. Make the Detail read: `depends_on names %q, an entry of another hub's board that does not check: %v; way forward: name an entry that the board of a hub lym creel hubs lists holds, then run lym loom raddle-propose again`. Leave the rest of the finding unchanged."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/raddlecontext.go:96
    summary: At filing the proposal check re-reads the other hub's board, so an entry that was done and then pruned from that board fails depends-unknown and halts Raddle-File, although the wait is met and the local rule passes a gone board_checked entry as landed at filing.
    fix: "Give `hubboard.CheckForeignDependency` (internal/hubboard/foreignhub.go) a second parameter `requireEntry bool`. When it is false, the function checks the form and that `lym creel hubs` lists the hub (`listedHub`), and it skips the board read and the slug lookup. In `raddleBoardContext` (raddlecontext.go:96), wire `ForeignDependency: func(dependency string) (bool, error) { return hubboard.CheckForeignDependency(dependency, !filing) }`. `filing` is that function's own parameter, which it already passes to `Filing` at line 85. This makes the filing check match the board write's own `checkForeignWaits`, and the board's foreign record then marks a removed entry gone. Update the doc comments of both functions, and change the spec line at contracts/specs/raddle-proposal-spec.md:112 to say that, for a filing, only the form and the hub are checked. Unverified: whether `lym loom raddle-approve` checks with `filing` false. Not read: the approve path's `Board(...)` call."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/raddleparser/recheck.go:30
    summary: A `<hub>:<slug>` that a proposal also lists in board_checked is never on the local board, so RecheckBoard reports it as Landed, and in Dropped at filing. Raddle-File's filed notice then tells the parent that the entry landed, even while it is open.
    fix: "In `RecheckBoard`, skip a board_checked slug for which `board.ForeignDependency` reports `foreign` true. Do this in both the Landed loop (recheck.go:30) and the Dropped loop (recheck.go:50-58), with a nil ForeignDependency counting as not foreign, as `checker.foreignDependency` does. Add one row to the RecheckBoard table test with a board_checked `foreignEntry`, asserting that it is in neither Landed nor Dropped."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/raddle-proposal-spec.md:112
    summary: The depends-unknown spec line names only an unlisted hub and a missing slug, while CheckForeignDependency also fails a malformed value and a hub whose board does not read.
    fix: "Rewrite the line to read: A `<hub shortname>:<slug>` fails when it is malformed, when `lym creel hubs` does not list the hub, or when that hub's board does not read or holds no entry of the slug. Fold in F2's filing wording if that fix lands."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/hubboard/foreignhub.go:37
    summary: A hub that `lym creel hubs` does not list is reported as a board of hub X that does not read, because the hubPathOf lookup error is wrapped as a board-read failure, while the doc names the unlisted hub as its own case.
    fix: "In `CheckForeignDependency`, call `hubPathOf(hub)` first and return `fmt.Errorf(\"lym creel hubs does not list hub %s: %w\", hub, err)` on its error. Then read `boardengine.ReadTasks(fabriclayout.BoardDir(hubPath))` and wrap only that error as the board-read failure."
---

### [BLOCKING] The foreign depends-unknown message hard-codes the ref separator

**Location:** internal/raddleparser/check.go:512

**Issue:** The new Detail ends with the way forward `as <hub shortname>:<slug>`, which writes the separator `:` as a literal.
`boardengine.ForeignRefSeparator` is the one named constant for it, and `hubboard.CheckForeignDependency` already builds its form message from that constant.
`PATTERN-code-conventions` says a name that can go stale is "one named constant, declared once and referenced everywhere, never a repeated literal", and the rubric makes every violation of a listed constraint BLOCKING.
The fix drops the restated form instead of adding an import to raddleparser, because the wrapped error already names the form.

### [MEDIUM] A pruned done entry on the other hub halts the filing

**Location:** internal/loomcli/raddlecontext.go:96

**Issue:** Raddle-File's `verify` runs `CheckRaddleProposal(..., true)`, as the `Check` seam in `raddlewiring.go` and `loomshed/raddlefile.go:232-237` show.
That re-runs `dependencies()`, which calls `CheckForeignDependency`, and the function refuses any slug the other hub's board no longer holds (`foreignhub.go:41-42`).
`Store.Prune` removes done entries (`boardengine/store.go:843-846`), and `ForeignDone`'s doc states that a pruned done entry keeps the wait ended.
An approved proposal whose foreign entry lands and is pruned before filing therefore stops with "the proposal fails its checks".
Its way forward tells the agent to re-propose over a wait that is already met.
The local counterpart passes a gone `board_checked` entry as landed "whether or not the run is filing" (`check.go:461`), so the new branch departs from it with no stated reason.
The board write's own `checkForeignWaits` checks only the form and the hub listing, so the stricter check at filing protects nothing that the write does not already protect.

### [LOW] RecheckBoard reports a foreign board_checked slug as landed

**Location:** internal/raddleparser/recheck.go:30

**Issue:** A run that still uses the old workaround and lists `ten:x` in `board_checked` gets it counted as gone from the board.
It then appears in `Landed`, which `loomshed/raddlefile.go:183` passes to `raddleFiledNotice`, so the parent is told an entry landed while it may be open.
It also appears in `Dropped` at filing.
The diff makes these values valid in `depends_on` but leaves `RecheckBoard` judging them as local slugs.

### [LOW] The spec names only part of the foreign refusals

**Location:** contracts/specs/raddle-proposal-spec.md:112

**Issue:** `CheckForeignDependency` also refuses a malformed value (`foreignhub.go:34-35`) and a board that does not read (`foreignhub.go:37-39`), and the spec line names neither.

### [LOW] An unlisted hub is reported as an unreadable board

**Location:** internal/hubboard/foreignhub.go:37

**Issue:** `hubEntries` returns the `hubPathOf` lookup error unchanged, and `CheckForeignDependency` wraps every error as "the board of hub %s does not read".
The agent reading the finding is told that a board failed to read when the hub is in fact not listed.

## Holistic review

The diff builds all three Goal points.
A part's `depends_on` takes `<hub shortname>:<slug>`, the proposal check judges it against that hub's board through `hubboard.CheckForeignDependency`, and Raddle-File keeps the wait.
The filing board now carries the other-hub seams, so the write's `checkForeignWaits` passes the wait and `seedForeignWaits` records it.
For writes that add no foreign wait, the other `openHubBoard` callers in `raddlewiring.go` and `decision.go` behave as before.
Cycle detection, `reachable` and `depends-missing` treat a foreign value as a leaf, which is correct.
Malformed forms are refused alike by `CheckForeignDependency` and by the board write that `lym board set-deps` goes through.
The run's own hub shortname passes both checks alike.
The `Root-Cause:` trailer names the defects the diff removes.
The change description's claims match the diff, and its two-way door and `raddle` blast radius fit, since no record format changes.
`CheckForeignDependency` and its wiring have no test of their own, as the change description states.
A break in either fails loudly, as `depends-unknown` or as the write's refusal, rather than dropping the edge silently, so the test-economy rule raises no finding.
The agent stencil sends the agent to the spec for the `depends_on` format, so the agent can find the new form there.

## Rejected

- No other `openHubBoard` caller changes behaviour: `checkForeignWaits` and `seedForeignWaits` act only on a foreign wait the write adds.
- A done foreign entry passing at propose, where a local one fails `depends-landed`: the change description states this as a design decision, and the board marks such a wait met on its first read, so the edge holds nothing back.
- Missing tests for `CheckForeignDependency`, the `raddleBoardContext` wiring and the `openHubBoard` seams: under the test-economy rule a missing test is a finding only for a case that broke before or guards something critical. A break here is loud, not silent.
