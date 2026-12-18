---
dispositions:
  - id: R2-F1
    disposition: fixed
  - id: R2-F2
    disposition: fixed
  - id: R2-F3
    disposition: fixed-differently
    reason: "The sentence is added as proposed but narrowed to what the code holds: only a tier that reuses Go's test results (`test_cache` and no `NoCarry`) reads a planted entry, since `gateslot.TierEnv` puts `-count=1` first for every other tier (`internal/gateslot/pool.go`). The review's premise that the gate's GOFLAGS carry no `-count=1` holds only for such a tier."
  - id: R2-F4
    disposition: fixed
  - id: R2-F5
    disposition: fixed
  - id: R2-F6
    disposition: fixed
  - id: R2-F7
    disposition: fixed-differently
    reason: "The line is recognised as proposed, but its way forward keeps the approval one beside the layer and `shuttle.tenting` one, in place of replacing it: tenter v0.13.0's `approval.Check` gives the line whether or not the copy sets `required`, and D10's Bound lets a copy approved without `required: true` start once approved again."
  - id: R2-F8
    disposition: fixed
---

# Round 2 fixer-report — discussion decision record

## Changes

Each finding's premise was checked against the code it cites; every one held.

- **R2-F1** (fixed). D5 now names the route: tent settings are set inside the confinement through `Confinement.Env`, and a nested start's lym sets them again.
  The precedence site is the tented start, which drops every tent setting's name from the env list it passes to `Confinement.LineWithEnv`.
  The rationale is reworded as the fix asked.
  `env.keep` is settled by dropping it: D1's list entry, D2's "the policy's `env.keep` passes on", D5's sentence, the PATTERN-language-table clause and the D5 `env.keep` criterion are all removed.
  Verified: `hubgeom.go:178`, `renamecheck.go:70` and `paneline.go:41-66`, where the `NAME="$NAME"` words come after `Confinement.Env`.
- **R2-F2** (fixed). D13 says its old-copy refusal and D4's link or outside-value refusal carry the operator-approval mark.
  The site: `forAgent` returns a sentinel of `internal/tenting`, which `codeRunConfinement`, `reviveLine` and `checkTenterStart` wrap with `shedengine.MarkRefusal(shedengine.RefusalOperatorApproval, …)`.
  These are the only three callers of `tentConfinement`.
  The D13 criterion gains the `wantRefusal` row beside `ARefusedStartStartsNoSession`.
  The unverified fact is now checked: `TestRunner_StartsSessionsInTenter` stages one Bolt checkout per hub, each with its own `grants.yaml` (`inGitCheckHub`, `tenter_test.go:117-133`).
  So an old-copy hub can be staged, and the criterion says so.
- **R2-F3** (fixed differently, see the frontmatter). D4's Bound gains the planted test-result sentence and notes that today's machine-wide `GOCACHE` carries the same exposure.
  The unverified fact is now checked: gate tier runs take `codeRunConfinement` (`internal/gatecli/tenting.go:23`, `worktreebuild.go:139`).
- **R2-F4** (fixed, option b). `sessionPath` computes the resolved value for a launch (`checkTenterStart`) alone.
  A revival's line keeps the pane shell's `"$PATH"`, so `ARevivalTakesNothingFromTheStartingProcesssPath` stays.
  D6's Bound gains the line saying a revived session reaches fnm's Node only after a later launch.
  The callers of `RevivalWrap` (`reedcli`, `battencli`) and of `RevivalWrapRequiringTenter` (`loomcli/brokerrun.go`) are host lym processes.
- **R2-F5** (fixed). Four criteria are rewritten:
  - D6: rows of `TestTentAccount`, plus one `TestConfinement_Line` row.
  - D2: extends `TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount` and admits no new test. Its body runs a program the code writes in `$TMPDIR`, so a write through a tent setting's variable takes no Go build.
  - D4 and D13: they name the start's resolution.
  - D5: its `env.keep` criterion is dropped under R2-F1.
- **R2-F6** (fixed). D4 says both creation sites check the value's components beneath the cache root without following links, and that `createGoCachesAhead` skips the creation and leaves the refusal to the resolution.
  The Bound is replaced.
- **R2-F7** (fixed differently, see the frontmatter). D10 recognises the `ErrLayerDropped` line; its D10 criterion gains a second row.
  Verified against tenter v0.13.0's `approval.Check` in its module source.
  The record cites tenter's function and refusal by name, not by a path in tenter's repository, since the gate checks each cited path against this repository.
- **R2-F8** (fixed). D5 gains the Rust Bound and the Open-risks line is dropped.
- The added entries told the next fixer to drop the Open-risks question lines on note `trial-step3-rerun-cs-sbone` and on Q13, so both are dropped.
  The support log's ledger marks Q12 and Q13 resolved.

## Self-check

The changes in this section are part of the change set above.

| Lens | Severity | Finding | Disposition |
|---|---|---|---|
| fix-consistency | MEDIUM | D4 Bound refused any linked subdirectory, while only value components are checked | fixed: the Bound covers a value's component, and a link planted deeper takes writes within the grants |
| fix-consistency | LOW | `TestTentAccount`'s policies declare no `agent_cache` | fixed: the D13 criterion has every resolving test policy declare it |
| fix-consistency | LOW | the support log's Turn 3 lines describe `env.keep` and the `CARGO_HOME` line as current | fixed: a "Superseded in review round 2" note is added to each |
| fix-claims | LOW | the Rust Bound did not hold for a revival | fixed: it names the start's `PATH`, the pane shell's for a revival |
| fix-claims | LOW | `test_cache` with `NoCarry` also runs `-count=1` | fixed: the Bound names `test_cache` without `NoCarry` |
| fix-proposal | MEDIUM | the link walk had no start, which would refuse a machine with a linked `/home` | fixed: the check covers components beneath `~/.cache/lym-agent/` only |
| fix-proposal | MEDIUM | the layer-dropped way forward dropped re-approval, which D10's Bound allows | fixed: the approval way forward is kept beside the new one |
| fix-proposal | LOW | the precedence drop also reaches a gate tier's own env | fixed: D5 states that the tent setting wins over a tier env entry too |
| fix-way-forward | MEDIUM | the link refusal named no way forward of its own | fixed: it names the link and its removal from a host shell, and says re-approval does not clear it |
| fix-way-forward | LOW | the D2 test's copied hub has no language row | fixed: the criterion stages one |
| fix-way-forward | LOW | `TestTentAccount`'s session case takes no `PATH` seam | fixed: the criterion names threading the seam through `startTentSession` |

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None reached this round.
