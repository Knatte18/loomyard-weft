---
dispositions:
  - id: R2F1
    disposition: fixed-differently
    reason: "Applied as proposed, with three departures. (1) The generation pin names family 4's tier0 test, which takes in TestAdoptPaneGenerationLocked_RefusesAnUnprobeableRecordedSession and gains a call assertion before the extraction. The proposed bullet named a test that asserts no tmux calls and is not one of D5's per-verb-family tests. (2) The verdict claim reads unidentifiable in that test and live in calleefailures_test.go and spawn_test.go. 'Absent', from the proposal, is reached by no test that uses answerGenerations: generation_test.go:166-169 scripts only a live and an unprobeable session. (3) The reclaim's removal from D2 is framed as the one exception to D2's first rule, giving the reason the Constraints' no-new-answers rule leaves it no sequence pin. D5 now exempts pruneWindowGroups from the per-verb-family call assertion. The unverified live-row question is settled: the existing test already maps a session to a live answer (generation_test.go:166-169), so a live row adds no new scripted answer."
  - id: R2F2
    disposition: fixed
  - id: R2F3
    disposition: fixed
  - id: R2F4
    disposition: fixed-differently
    reason: "Added the tmux(1) pin and the proposed sites. Also added destroy-unattached to the boot-write sentence, and sites for the status-format pins (windowsize.go), the bar options (barstate.go), the bindings options (bindings.go) and the -s tmux.conf claim (tmuxconf.go bootGuardArgv). Without these, the site list and the write list named different sets."
---

# Round 2 fixer-report — decision-record.md

## Changes

All edits are to `_lym/discussion/decision-record.md`.

- **R2F1 (fixed differently):**
  - D2's candidate list drops the dead-holder reclaim. `pruneWindowGroups`'s line says it makes no tmux call and gets a table only.
  - The pin rule now reads "already script, or the fake's default empty answer to an unscripted verb".
  - The `pruneWindowGroups` and reclaim pin bullets are deleted.
  - The strand-window target bullet names its `list-panes -s` and strands-marker `list-windows` calls, reached through the fake's `@0` listing and default answer.
  - The generation bullet names family 4's tier0 test, which takes in `TestAdoptPaneGenerationLocked_RefusesAnUnprobeableRecordedSession` and gains a call-order assertion before the extraction. Its verdict claim is corrected to unidentifiable and live.
  - A new D2 paragraph makes `reclaimDeadNameLocked` the one exception to D2's first rule, held by D5 family 1's kept flow. D5 family 1 folds in `TestAddStrand_ReclaimsADeadHoldersName`.
  - The tmuxrec rationale is replaced as proposed.
  - The acceptance bullet adds the pane-listing path.
  - Open risks loses its one entry, which D2 now settles. The section stays, since the record format requires it, and reads "None."
  - D5's per-verb-family sentence exempts `pruneWindowGroups`.
- **R2F2:**
  - D7 gains the three critical faults.
  - D6 Recovery's orphan bullet adds the resume-refusal, down and remedy steps, and the deletion of `TestSmokeOrphanSession`. From the self-check it also gains "on a hub and key of its own (D4)".
  - D6's CLI lifecycle item adds the sibling-alive down on a hub of its own.
- **R2F3:**
  - D6's serial list adds the logger output and verbosity that `logcapture.Capture` and `CaptureVerbose` repoint. It also adds the durable sink directory, confirmed reset through `logger.SetDurableSinkDir` at `placewindowchild_integration_test.go:129`.
  - D5 adds the serial rule for the tier0 per-verb-family test that takes in `TestEnsureShellWindow`.
- **R2F4 (fixed differently):** D4 gains the tmux(1) pin, checked against the installed man page's KEY BINDINGS and OPTIONS text, and a full site list matching the boot-write sentence.

No test was added or changed, so no red-check applies.

## Self-check

- fix-consistency, MEDIUM, the reclaim exclusion contradicts D2's first rule: fixed (framed as the one exception, with the reason).
- fix-consistency, LOW, the generation pin is not tied to D5's per-verb-family set: fixed (the pin names family 4's tier0 test). Merged with fix-proposal 1.
- fix-consistency, LOW, D5's call-assertion sentence still covers `pruneWindowGroups`: fixed.
- fix-consistency, LOW, D4's site list and write list differ: fixed. Merged with fix-proposal 3.
- fix-claims, MEDIUM, "absent" verdict unsupported: fixed (unidentifiable and live, citing the callers).
- fix-proposal, MEDIUM, the generation test asserts no calls and is not a per-verb-family test: fixed (merged above).
- fix-proposal, MEDIUM, the orphan subtest names no own hub and key: fixed.
- fix-proposal, LOW, D4 sites: fixed (merged above).
- fix-way-forward: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.

## Note

The record holds the parent's entry "Deletion goes by the redundancy report, one card per package" twice. That entry is the parent's, so it was left as it is.
