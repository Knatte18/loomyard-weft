---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed spot, after line 81, sits inside the bullet for a converged Bouncer that stops after its verdict, so the note read as if it applied to that one case. A late accept comes from any escalation forward. The self-check moved the line to the general paragraph that opens Settling an escalation, which pairs every verb with lym loom resume."
  - id: F4
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- **F1** (commit `cdd4c782e`): fixed as proposed.
  - `Deps.RunState` now also returns the halt key of the stop the run stands at.
  - `pairRunState` reads that key from the newest entry of `status.History` (`HaltFacts.Halt`).
  - `settledStop` drops a stamped review or budget escalation when the run awaits under a non-empty key other than the stamp's `halt`.
    An empty key falls back to the state-only check.
    `escalationStamped` became `escalationStamp`, which returns the stamp.
  - The run-watch halt-line check is unchanged.
  - Updated: the `Deps.RunState` doc, the `settledStop` doc, the `autonomyengine/doc.go` paragraph and the `docs/overview.md` line.
  - Unverified fact, checked: the driver writes `HaltFacts` to the halt's history index, which `haltEntryIndex` gives as the newest entry for a blocked or awaiting stop.
    A precondition halt leaves no entry, but it is never awaiting.
  - `TestModule_DropsAForwardWhoseRunLeftItsStop` gained a `halt` column and two rows:
    `EscalationWhoseRunAwaitsAtAnotherStopIsDropped`, the row the review asked for,
    and `EscalationWhoseRunAwaitsUnderNoHaltKeyGoesOut`, which pins the empty-key fallback.
  - Red-checked: with the comparison broken (`return stampedHalt == "" && halt != ""`), `EscalationWhoseRunAwaitsAtAnotherStopIsDropped` failed with "the orch holds 1 forwards; want 0" and "recorded a drop = false; want true".
- **F2** (commit `0d209b211`): fixed as proposed.
  - `answerSettledAccept` returns false when the newest Bouncer row's latest round holds no escalation, instead of walking on to older rows.
  - Its doc comment now names the latest round of the newest Bouncer row.
  - `circlingFake` did not support per-subdir facts, so it gained `subdirFacts`.
  - Added the `TestCirclingVerb_Refusals` row "accept past a newer Bouncer row whose latest round holds no escalation", which expects "not awaiting".
  - Red-checked: with the old `continue` restored, the row failed with "exit = 0; want 1".
- **F3** (commits `32c58c9fc`, `cc8716a1e`): fixed differently, as the frontmatter states.
  The line added to `contracts/orchrole/role-run-calls.md` now sits under "Settling an escalation", right after the paragraph that pairs every verb with `lym loom resume`.
- **F4**: changed `**Blast radius:** autonomy` to `**Blast radius:** orch` in `_lym/landing/summary.md`.
  `lym loom validate-description` answered ok.
  The file sits under `_lym`, so the loop commits it; I made no commit.
- **Change description** (`_lym/landing/summary.md`, not committed): updated for F1 and F2.
  - The What changes bullets name the stop comparison, the halt key read and the newest-row judgement.
  - The design-decision bullet now says the escalation's own stop is compared, with the empty-key fallback.
  - The Tests bullets name the new rows.

Gate: `lym gate test ./internal/autonomyengine ./internal/beamcli ./internal/loomcli` passed (2287 passed, 0 failed).
`go vet` on the same packages is clean, and `lym loom lint-comments` against the merge base answered ok.
After the red-checks, the restore left `git diff` empty.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings; no set left unchecked.
- fix-proposal, LOW, F2: the run passes a later Bouncer row whose latest round is clean, and a late accept aimed at an older accepted round is now refused.
  Disputed, `every fix worse`.
  `circling accept <slug>` names no round, so the verb cannot tell this case from the review's F2 case.
  Answering ok here would bring back the wrong-row ok that F2 removes.
  The refusal is the safer error, and the summary states it.
- fix-proposal, LOW, F3: the line sat inside one case's bullet.
  Fixed: the line moved to the general paragraph (commit `cc8716a1e`).

## Disputed

None of the review's findings.

## Deferred

None.

## Rulings

None.
