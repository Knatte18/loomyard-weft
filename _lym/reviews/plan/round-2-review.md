---
verdict: BLOCKING
findings:
  - id: F10
    severity: BLOCKING
    class: decision
    location: _lym/plan/03-operator-refusals.md:57
    summary: "Card 3's rows ARequiredLayerMissingStartsNoSession and ALayerMissingSinceTheApprovalStartsNoSession hand-write tenter's refusal lines as the error of internal/tenting's check, which PATTERN-test-stand-ins forbids for a repository module's output and for an outside one that is no recording."
    fix: "The parent chooses one of two. (a) Accept the gap: an `Added after Discussion` entry says these two rows of TestRunner_StartsSessionsInTenter extend the table's injected check error although PATTERN-test-stand-ins forbids a hand-written one, and card 3 stays as it is. The record is needed because decision D10's acceptance criteria name these two rows and the PATTERN entry bars their injected text. (b) Build what is missing: card 3 takes each line from a recording of a real tenter v0.16.0 start, kept with its source (command, date, tenter version). Unverified: that a machine lacking a layer can be provoked to make either recording; lym holds no recording of a tenter refusal today, and the card may not leave that to be found out while it runs."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
---

# Plan review, round 2

The nine prior findings are resolved.
One new finding is raised, on a changed hunk of card 3.

### [BLOCKING] Card 3 hand-writes tenter's refusal lines in a test

**Location:** `_lym/plan/03-operator-refusals.md:57` and `:61`

**Issue:** Both rows inject a hand-written `tenter:` line, joined to `tenting.ErrRefused`, through `tenterSeams.check`.
Production fills that seam from `tenting.Confinement.Check`, so the row stands in for a repository module and for tenter.
`pattern/PATTERN-test-stand-ins.md` says a test never hand-writes another module's output,
that what an outside thing answers is recorded and never written by hand, and that no change adds a stand-in the rule forbids.
The risk is the one F1 showed: a hand-written line let a matcher that fails on tenter's real output pass its planned row.
The line at `:57` still differs from what tenter prints, which opens `lym tenter:` and carries a longer reason.

The counter-evidence for the parent: the table already injects check errors,
and the row `ATimedOutCheckStartsNoSessionAndNamesALessBusyMachine` was added after the rule landed.
The round 1 fix also asked for hand-written text in this row.

## Focus verdicts

- **`requiredLayerLine`:** it captures every missing layer.
  tenter writes the list and the fixed tail at `cli/command.go:573-574`, flattened to one line,
  and the unanchored pattern matches inside the `lym tenter:` line.
  The static reason texts of `internal/approval/report.go` keep their parentheses balanced,
  so `LayerNames` splits at the layer boundaries only.
  A probe error appended to a reason at run time was not checked.
  The planned row holds `;` inside its parentheses as the real line does, though it is shorter than the real one.
- **Real-tenter tests on a machine missing a layer:** each skips.
  The hub tests skip in `confineTaskStart`, and the `creelcli` smoke flow skips in `approveTenter`.
  Card 2 says both.
- **Texts stating changed behaviour:** every site the directive names is now edited by a card.
  The smaller gaps found are listed below.

## Below the incremental bar

These are not findings: each sits outside the changed hunks or below BLOCKING.

- Card 4, `tentSettings`: it loads with `gateslot.LoadConfig` and fails the start on any gate config error.
  `gateslot.LoadLaunchGuards` reads the same language row without refusing a launch on a key the launch does not read
  (`internal/gateslot/launchguards.go:23-33`).
  As planned, a tented hub with such a key, or one a newer build reconciled, refuses every tented start.
  This would be MEDIUM.
- Card 4, `TestForAgent`'s `gate` column: it writes `gate.yaml` by hand in `internal/tenting`.
  `PATTERN-test-stand-ins` asks for `configengine.Set` over the module's template.
  It breaks a listed entry, but the passage did not change in this round.
- Card 2, `TestTentAccount`'s session rows: each needs the home of the fixture `startTentSession` builds, for `agentCacheOf`.
  `startTentSession` returns no home and card 2 does not list it, so card 5's declared re-signed head would change too.
- Card 3, `ALayerMissingSinceTheApprovalStartsNoSession`: `tenter approve` already stands in the injected line,
  so the assertion passes without the way forward. `lym tenter approve` would pin it.
- Card 2, `ensureBeneath`: `os.Mkdir` after `os.Lstat` fails when a concurrent start creates the directory between the two.
  The `os.MkdirAll` it replaces did not.
- Card 4: the `tenting` package comment and `ForAgent`'s list of failures do not gain the tent settings and the gate config load.
