---
round: 2
exclude_lenses: []
focus:
  - "In decision-record.md, the Decision that lets the new archive-tag delete past the destructive guard: is the stated bound true of how cmd/lym/destructiveguard_test.go applies its allowlist (destructiveGuardAllowlist holds scankit.Entry rows), and do its Rationale, its acceptance criterion and the PATTERN-fabric-boundary background change describe the same exemption the code would have?"
  - "The Decision that drops local archive-tag copies: trace every read it makes and every keep condition against a failed or empty origin listing, a store with no origin remote, a concurrent removal of another slug between its compaction and its pending-teardown record (internal/fabricengine/runners.go, remoteteardown.go, pendingteardown.go), and a failed record write. Which of these can delete the only copy of a run's records, and is each remaining window stated as a bound?"
  - "The keep condition for a slug that still has a records branch on origin, in both the origin expiry and the local drop: does it hold when the branch was made under another machine's or an older fabric.branch_prefix, a machine-category config key?"
  - "The origin expiry's dating and day rules: what happens to the other tags, the attempt's outcome and the next retry when one by-SHA fetch or one log read fails, given that RecordsArchiveTags in internal/fabricengine/snapshotrecords.go errors the whole listing on one such failure?"
  - "After origin deletes an expired tag, follow every existing reader of a machine's local copy of it, including countCommitsOriginLacks and tagsOriginLacksByTree in internal/fabricengine/clone.go, the existing-hub refusal in internal/fabriccore, and lym report. Does each behave as the record says?"
  - "Every git behaviour the delete push rests on (per-ref results of one leased multi-ref delete, a delete of a tag already gone, how the push round parses each result line in internal/gitrepo/pushround.go, which lock the round runs under, how many refs one git push can carry): is each stated with its observed result and pin, and does the record match the code?"
  - "Acceptance criteria against the Decisions: does each rule that guards the last copy of a run's records have a stated home and a broad test at a named tier, and can each named test hold what it is asked to pin?"
---

Every lens found something at MEDIUM or worse in round 1, so none is excluded.
The entries cover the text a fix round is likely to change.
