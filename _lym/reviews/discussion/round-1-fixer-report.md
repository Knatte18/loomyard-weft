---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "D5 drops the one-time drain and keeps an `AUTONOMY` client while the taken-over record holds an entry, as proposed, but names no period of reading after the last entry is gone. The same fix has the module write no tick record at `autonomy/tick.json`, and an older binary's `orchroute` sends a run's post to `AUTONOMY` only while that record is fresh (internal/orchroute/runpost.go:129-130), so no new run post reaches the mailbox after the upgrade. D5 instead says the relay reads only replies to taken-over originals and posts already waiting, and marks only taken-over originals, since the module keeps signing as `AUTONOMY`."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
  - id: F24
    disposition: fixed
  - id: F26
    disposition: fixed
  - id: F27
    disposition: fixed
  - id: F28
    disposition: fixed
  - id: F29
    disposition: fixed
  - id: F30
    disposition: fixed
  - id: F31
    disposition: fixed
---

# Round 1 fixer report — Discussion of `autonomy-full-module`

I checked each finding's premise against the code it cites before making the change: `chaseStall`, `MarkHeld`, `repliedMessageLocked`, `TriageRecord`, `checkTaskCreation`, `triageReleases`, `RuleBudget`, `ApplyAutonomy`, `carryAutonomyLevels`, `carryAutonomyRenames`, `acceptHeld`, `stripStamp`, the `queue-move`, `set-other-key`, `set-capacity` and `tidy-remove-note` rows, the glossary's `task` line, the template defaults and the intake owed line.
Every premise held.
F25 is class `decision` and stays with the parent, so this report leaves it out.
The round changes only the decision record and the support log, so there was no test to add and no gate to run.

## Changes

- F1 (fixed differently, see frontmatter): D5's takeover keeps an `AUTONOMY` client while the taken-over record holds an entry, moves `Offered` and `Pending` to the module, and writes no tick record at the old path. The D5 criterion adds a reply that arrives after the first tick.
- F2: D8's Triage bullet lists what the payload and the record carry, refuses while any record is unconcluded, and concludes an older build's agent. The D8 `dobbyengine` criterion covers both cases.
- F3: D8 states the verb's caller, cell and per-note bound and what it can still let through. The `boardcli` criterion adds the caller and cell refusals.
- F4: D8 and D4 read the prompt's writes and the release per listed note and for the bundled-fixes project, as `triageReleases` does.
- F5: D10 runs the fold on each walked worktree's beam.yaml and skips leftover cells, and notes that only `task-from-note` takes an override today. The criterion adds a beam worktree's cell.
- F6: D2's `knock-off` bullet states today's behaviour and keeps it at every level. Constraints is corrected to match.
- F7: D2's arbiter bullet states the Bouncer's clean accept, the arbiter's cases, the decided deferred case (open at every level) and the kept continue. The rationale and the D2, D3 criterion are reworded to match.
- F8: D10 names a drift-module reinterpretation, a profiles one and a carry, each run once behind a marker, and says why.
- F9: D10 separates the every-walk rename from the new markerless local carry, and has the notice flag the prime's local file.
- F10: D2 lists the changes a hub at `halts` gets with no key set. Constraints adds `beam.orch_wake_batched`, and D10's notice names the changes.
- F11: D2 makes `drift.judge_interactive` decide at both levels, keeps the halt on an unanswered ask, and asks for the template comment to be corrected. Constraints adds the key, and D10's notice names `true` layers.
- F12: D7 states the three outcomes, the restart case and that there is no sweep line at `halts`. D6's drop sentence and the module flow test are corrected.
- F13: D8's Intake bullet moves the failed and waiting memory to the module, passes failed issues to the verb, mails waiting issues once, and returns the owed line. The flow test covers both cases.
- F14: D8 adds the read-only `lym board release-offers` verb that prints the facts `planOffers` and `offerDrafts` read, with `revised` as the re-offer key. D7's read bound allows the re-read.
- F15: D8's Tidy bullet mails the orch what was removed and skipped, and sends timeouts and unreadable lists to the orch.
- F16: removal entries carry `revised`, the cell is read per note, and the agent's reading is named as the bound. The flow test adds a changed note.
- F17: D6 names the children's caller name, how the board and the event record read it, and the corrected bound.
- F18: D3 states that the accept refusal goes, what bounds it, and the arbiter prompt's replacement rule. D10's notice lists dropped run-stop cells under their own heading.
- F19: D5 holds a `settle: operator` halt and posts nothing. The criterion drops the `[operator] held` line.
- F20: D4 closes `orch` on the `halts` cells of `note-to-task`, `release-draft`, `intake` and `tidy-remove-note`. D8's `halts` line follows the cell, D10 drops `task-from-note@halts: orch`, and the notice names each dropped override.
- F21: D4 states the instruction on hand-on and failure mails, and that at `full` the orch takes a note only on such a mail.
- F22: D1's rationale names the three widened rows and their bound, and says an unread level answers `orch` with no override. D10's notice names the widening, including for a hub with no level set.
- F23: the D2, D9 criterion takes the idle stall through nudge, piecer and chase, checks the knock-off on a gate or dead-driver stall, and ties the idle knock-off to `stall-watch-fixes`.
- F24: adds `Review:` bullets for `docs/overview.md`, the template comments, the stencils and the PATTERN files, and gives every asked test a tier.
- F26: drops the first Open risks line and marks Q10 resolved in the support log.
- F27: D3's rule keeps the own cell of a settling step D4 lists.
- F28: D2's stall-chain bullet limits the `lym tender` bound to hold and revive, and names what bounds the `lym loom` verbs.
- F29: D4 makes `code` the enforcement of `tidy-remove-note`.
- F30: D12 adds the `task` line without the module, and keeps it as it is should the parent settle F25 the other way.
- F31: D10's last bullet keeps `off` in the run relay's stamp strip.

The support log also records round 1 under Review rounds.

## Self-check

The rubric was read and four forks spawned; each returned a report.

- fix-consistency MEDIUM, D5's seven-day read is unreachable with no tick record: fixed. The read is limited to taken-over replies and waiting posts (merged with fix-proposal 2 and fix-claims 1).
- fix-consistency LOW, the D12 `halts` line contradicts D3's narrowed rule: fixed. The line excepts giving up and taking over a run.
- fix-consistency LOW, the support log repeats F7's false premise: fixed in Rejected alternatives and Q5.
- fix-consistency LOW, the D1, D10 criterion misses the drift reinterpretation and its marker: fixed.
- fix-consistency LOW, stale plan-writer note and flow-test child list: fixed.
- fix-proposal MEDIUM, the relay's `AUTONOMY` client clashes with the module's sender: fixed. The relay reads and marks only taken-over items, and module mail asks for no reply (merged with fix-way-forward 1 and fix-claims LOW on the fallback sweep).
- fix-proposal MEDIUM, the older-binary seven-day read is unreachable: fixed (merged above).
- fix-proposal MEDIUM, an unconcluded dead record stalls triage silently: fixed. Only a live strand drops the line, and a failed or overdue conclusion goes to the orch.
- fix-way-forward MEDIUM, a message read but left in the `AUTONOMY` mailbox never falls back: fixed (merged above).
- fix-way-forward MEDIUM, tidy timeout and unreadable-list lines give the orch no step: fixed with an instruction.
- fix-way-forward MEDIUM, a leftover closed cell in a local layer blocks config writes: fixed. Cells with a verdict D4 no longer allows are skipped in every file, and the criterion adds a local `release-draft@halts: orch`.
- fix-way-forward LOW, no outcome for a failed mail to the orch: fixed. The notes stay fresh.
- fix-way-forward LOW, D7's read bound contradicts itself: fixed as one listing a minute plus one `lym board get` per offer.
- fix-claims MEDIUM, a scoped child name reads as a run agent: fixed. Children run under the unscoped name.
- fix-claims LOW, the fallback-sweep claim is unverified: fixed (merged above; the sentence is gone).
- fix-claims LOW, the prime's local-file command is unnamed: fixed. The command is `lym config beam --layer local --set autonomy=halts`, run in the prime.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
