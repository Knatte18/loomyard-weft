---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed text for internal/runpusher/doc.go fails the comment lint as a wrapped break, so it is written as two sentences. The same claim in the lym loom pusher long help (internal/loomcli/pusher.go), which the review did not name, is corrected too."
  - id: F5
    disposition: fixed-differently
    reason: "The added teardown sentences say a machine's records store drops its copy at a later compaction, not that each does so then, since the drop runs only with a compaction and keeps some copies. They sit after the sentence on the child deleting the remote branch, so that sentence keeps its referent."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The first option of the fix key is taken, but remoteTagsUnder is not left textually unchanged: its body moved to remoteTagRefsUnder, which also returns the unpeeled object names, and remoteTagsUnder returns the same commits as before. A second listing function would have duplicated the body."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

## What changed

- F1: `dateOriginArchiveTags` fetches missing commits in chunks of `originArchiveCommitFetchBatch` (256), and a failed chunk keeps only its own tags.
  The unverified facts of the fix key: `internal/shuttleengine/claudeengine/command.go:25` states the Windows limit as 32,767 characters,
  and an `ls-remote` of the records origin for `archive/` tags gave 2143 output lines.
  No Windows run was made.
- F2: `_lym/landing/summary.md` reads door `one-way`, blast radius `hub`.
- F3: the compaction's gc lines are back in the compaction bullet of `PATTERN-fabric-boundary`.
- F4: the one-push wording in `PATTERN-pair-remote`, `internal/runpusher/doc.go` and the pusher's long help states the cap.
- F5: `docs/overview.md` names the origin expiry in the dobby's package line, the daily jobs and the teardown paragraph.
- F6: `DeleteRemoteTagsLeased` resolves the push destination once.
  The failed-read message of `resolvePushDestination` now names the branch and remote quoted, so an empty branch reads.
- F7: each delete is leased on the object origin's tag ref holds.
  The PATTERN, `TagLease` and change-description wording says so.
- F8: the `Important` comment and the dobby's recorded-events doc name the archive tag expiry attempt.
- F9: the Guard bullet of the change description no longer mentions an early return.

`lym loom validate-description` passed after the last edit of the description.

Red-check: `TestExpireOriginArchiveTags_DeletesOldTagsOnOriginAndTheirLocalCopies` gained an annotated origin-only tag.
With the lease value broken back to the peeled commit (tier 1), it failed in both hub layouts:
one extra refused tag, and `archive/origin-only-00/1` still on origin.

The gate passed at tier 0 on the changed packages and `cmd/lym`, and at tier 1 on `internal/fabricengine` and `internal/gitrepo`.

## Self-check

- fix-code-correctness, LOW (failed destination read prints a blank branch): fixed with own change to the message in `pushdestination.go`.
- fix-code-consistency, LOW (dobby's recorded-events doc omits the expiry attempt): fixed.
- fix-code-consistency, LOW (`PATTERN-pair-remote` still says the lease is on the commit): fixed.
- fix-proposal, LOW (overview sentences split "That child" from its referent): fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
