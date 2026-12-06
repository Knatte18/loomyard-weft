---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "autonomy-kind-run-post.md holds no sentence that says never to relay, so it is unchanged. The two never-relay sentences of autonomy-kind-run-notice.md, which the same operator frame fills in, were reworded instead, at the self-check's finding."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The case asserts that both fields survive the journal rotation and refold, but not that the sweep still moves the post: message 1 there is held by a strand, so it is no fallback candidate, and the sweep belongs to the store, not the pool the test folds. The fields' effect on the sweep is held by TestScheduler_FallbackMovesAStaleProgramHeldPost."
  - id: F9
    disposition: fixed-differently
    reason: "The post help's Long text may not pass 2000 bytes, which restoring all three lines and keeping the new sentence exceeded. The clause on --wait-reply and the relay's slack-button sentence are restored; the --reply 12 example is not, since the text above it already gives that command. The new sentence and two neighbouring ones are shortened to fit."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

# Fixer-report, code round 1

## Changes

Each commit names its findings.

- F1, F2, F3, F4, F10 (`d9527ce8c`, with a follow-up doc fix `c0a29ed4e`):
  - `dispatch` takes the forward's run from the item's tags and falls back to the item's slug for every item, so the `item.ID == 0` special case is gone.
  - `handRunLine` takes a `tags` function; the run-notice and gate-hold wirings pass `runNoticeTags` and `gateHoldTags`, the chase wiring passes nil. The module's forward carries the topic of the direct post.
  - `Deps.Runs` answers `(slugs, known)`. `lastListedRunSlugs` answers unknown until a listing has succeeded. `settleForwards` calls it once per tick, only when a forward exists, and `settleForward` skips the run-gone check for an unknown listing.
  - `relay` drops a reply that creel refuses with a daemon refusal: it logs, records the refusal as the why and removes the forward's entry. Any other error is returned as before.
  - Tests:
    - `TestModule_RelaysAQuestionThroughTheOrch` gained a section for an unknown listing keeping an open forward and a known listing without the run settling it.
    - It also gained a section for a refused reply, using a store-backed creel stand-in that answers a daemon refusal, which asserts the tick returns nil and the drop is recorded once.
    - It asserts that a run post with no run tag is forwarded with the run of its asker's strand.
    - `TestHubDobbyDeps_RunMailsCarryTheRunsAutonomy` asserts that the run-notice and gate-hold forwards carry the tags of the dobby's own posts.
  - Red-checked, each by breaking the code and running the one test, which failed:
    - `TestModule_RelaysAQuestionThroughTheOrch`, for F1 with the old `item.ID == 0` condition: "the forward of an untagged run post carries run \"\"".
    - Same test, for F3 with the run-gone check ignoring `known`: "question is not open after a tick with an unknown run listing".
    - Same test, for F4 with the refusal branch always returning the error: `Tick()` returned the refusal.
    - `TestHubDobbyDeps_RunMailsCarryTheRunsAutonomy`, for F2 with no tags set: the forwards carried topic "".
- F5 (`b8af1f052`): the run-notice rules no longer name a level the quote carries. No other kind stencil referred to one.
- F6 (`4096e6039`, `737014e34`): the operator and held frames state that the frame's instruction wins over a conflicting rule. The question rules and the run-notice rules no longer say never to relay.
- F7 (`4b4e7edc4`, `99e55b9d8`): `TestHubDobbyDeps_PrimeTickEnsuresRelay` builds a beam's deps and asserts its tick returns no error while the presence is slack and no relay runs.
  The beam's tick runs before the prime's, since the prime's tick records a failed start that no later tick retries; run after it, the assertion passed with the code broken.
  Red-checked: with the beam's tick also calling the relay start, the test failed with the spawn-under-test error on the beam's tick.
- F8 (`306ca9afd`): `TestJournal_Retention` gives message 1 a fallback and a mark and asserts both on the writer's pool and on the refolded journal.
  Red-checked: with `Fallback` and `MarkedAt` dropped from `carryRecords`, the refolded journal showed an empty fallback and a zero mark.
- F9 (`9e5595fe5`, then the gate repair below): the help lines of `lym creel post` the change deleted are back except the `--reply 12` example, and the new sentence stays.
  The restored text took the `Long` page over the 2000-byte cap that `TestCLIForm_EveryCommand` holds, so the example is dropped and the `--expect-reply`, run-post and `--interrupt` sentences are shortened.
  `TestCLIForm_EveryCommand` passes at tier 1.
- F11 (`ea62c72fb`): `MarkHeld` journals no new mark while the message's last mark is younger than a quarter of the fallback bound, and journals every mark when the bound is zero.
  `TestScheduler_FallbackMovesAStaleProgramHeldPost` counts the journaled marks against the marks asked for, and its before-the-bound assertion allows for the older mark left standing.
  Red-checked: with the skip disabled, the count equalled the marks asked for and the test failed.
  The production tick is at most a minute apart under its idle backoff, well inside the three quarters of the five-minute bound that a mark now guarantees.
- F12 (`58923b458`): the settle row of `TestDaemon_Protocol` makes one successful call; `TestStore_SettleUnanswered` holds the reason and repeat-refusal assertions.
  No red-check: the row's assertions were cut, none added or changed.
- F13 (`622eb6b9b`): the `orchroute` package doc no longer counts the conditions.

No test checks for a loosened limit, so no commit carries a `Loosened-Check` trailer.

## Self-check

Four lens forks ran; each returned a report, saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

- fix-consistency, LOW, `Item.Tags` doc stale: fixed (`c0a29ed4e`).
- fix-consistency, LOW, run-notice's two never-relay sentences left beside the reworded question rule: fixed (`737014e34`), counted under F6.
- fix-code-correctness, LOW, the skip in `MarkHeld` shrinks the tick margin to three quarters of the bound: disputed, premise false. The dobby ticks at least once per `notice_probe_s`, 30 seconds by default, with an idle backoff capped at one minute (`internal/autonomyengine/paths.go:19`), against the 225 seconds the margin leaves.
- fix-code-correctness, LOW, every daemon refusal of a relayed reply is dropped: disputed, every fix worse. Returning the refusal again blocks the mailbox and the tick record, which is the defect F4 names, and the original stays with creel's fallback after the drop.
- fix-proposal: no findings; two edge cases it named are the two disputed items above and a stale-listing behaviour that predates the fix.
- fix-affected-set: no findings.

## Disputed

Both entries are fork findings of the self-check, answered above under Self-check; no finding of the review is disputed.

## Deferred

Nothing is deferred.

## Rulings

No ruling reached this round.
