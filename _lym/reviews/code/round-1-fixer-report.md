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
    disposition: fixed
---

## Changes

- F1 (`cf2503ea3`): a failed or pending teardown now names the re-run first and the hand push of the archive tag as its fallback.
  `before` became `followedByHandPush` in `internal/fabriccore/teardownjob.go`.
  The sandbox suite step follows the new order.
  - The unverified fact: `OwedTagPushes` and `SettleGonePair` push an owed tag on a removal or discard re-run.
    I did not establish that a cleanup re-run lists a slug whose branch is gone from origin, so the fallback stays for every job kind.
  - Red check: with the fallback dropped from the code, `TestFailedTeardownSteps/RecordsArchive` and `/TaskArchiveOfADiscard` failed on the missing fallback text (tier 0).
    The break was restored and `git diff` was empty.
- F2 (`d45d3c66e`, `d7cdbeff0`): the leftover task branch refusal names `lym fabric cleanup --apply --remote` first and the raw delete for a branch the sweep keeps.
  The second commit comes from the self-check.
- F3 (`285cbc2ae`): the orch role excepts a `git push` that a refusal or notice names as the orch's step.
  `internal/orchengine` tests passed, so the unverified pin on the wording or size does not exist in a test that ran.
- F4 (`99e572ec0`): the pattern bullet covers runpusher and a module that passes the text on.
- F5 (`65b2009a0`): the refusal spec states the raw push exception.
- F6 (`564b6963d`): the delete command in the unlanded branch refusal is in backticks.

One `lym gate test --guards` call over `internal/fabriccore`, `internal/fabricengine` and `internal/orchengine` passed for F1 to F6 together, before their commits, rather than one call per commit.
A comment in `teardownjob.go` was reworded for the comment lint after that call.
A second call over `internal/fabricengine` passed for the self-check change.
The changed texts in `internal/fabricengine` have no test that asserts them.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW, F2 text sends the reader to a hub-wide sweep without saying so: fixed as proposed.
  The text now says the sweep covers the rest of the hub's leftover branches and names the dry run `lym fabric cleanup --remote`.

Two remarks from the forks are outside this fix and unchanged:

- `contracts/orchrole/role-beams.md:184` tells the orch to push a code tag by hand from the prime, and the new exception in `orch-role.md` covers only a push that a refusal or notice names.
- The `git push origin --delete` texts name no directory to run in, as before this fix.

## Disputed

## Deferred

## Handed to the parent

## Rulings
