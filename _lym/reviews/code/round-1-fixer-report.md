---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The review proposed running `lym fabric commit` as the session's own strand. The `darn` writer role's sandboxed-role guard refuses that verb (internal/fabriccli/roleguard.go, sandboxedRoleRefusal), so the subtest runs it with LYM_STRAND_NAME set to a driver-role name, which the guard passes, and the hub's raised keep-warm cap now covers the driver role too. The review's own unverified point, that the harness could run the verb with the committer installed, held: the built binary installs it."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The sentence reads `The PATTERN-strand-broker background and its PATTERN.md entry name the new operation.` instead of the proposed `PATTERN-strand-broker, its background and its PATTERN.md entry ...`, because the background file is pattern/PATTERN-strand-broker.md itself, so the proposed text listed one file twice. The edit is in the change description, which sits under _lym and is not committed by this round; `lym loom validate-description` accepts it."
---

## Changes

- **F1** — `internal/fabricengine/tentrecords.go`, `commitOwnRecordsOnHost`: a failed resolve of `LYM_WORKTREE` now returns `"", true, err`, so every caller skips the in-process commit and returns the error.
  Commit `24ff63366`.
- **F2** — `internal/creelcli/smoke_broker_gitshim_test.go`: new subtest `ALymVerbsRecordsCommitLandsOnTheRecordsBranch`.
  It writes a file under the pair's records worktree `_lym/`, runs `lym fabric commit` tented, and asserts that the records branch moved, that the file is on it, that the code tip is unchanged and that the daemon served one `records-commit`.
  Commits `aa63319a9`, `1daf8a949` and `838f0b395`.
  Red-check: I disabled the records switch in `internal/strandbroker/handler.go` (`gitFacts`) and ran the test through `lym gate test --tier 2 ./internal/creelcli -- -run TestSmokeTentedGitReachesTheHostThroughTheShim/ALymVerbsRecordsCommit`.
  The subtest ran on the local machine and failed (`records-commit outcome=1`, the host made no records commit).
  I restored the line, and `git diff` of `handler.go` was empty before every commit.
  The same tier-2 run passes with the fix.
  I made the later driver-name edit after that red-check; it changes only the strand name the verb runs under, not an assertion.
- **F3** — `internal/strandbroker/decidegit.go`: `refuseEmbedded` takes the operation; a records commit's refusal names the records commit and the way forward of removing the repository or gitlink from the records worktree, and the doc comment covers both callers.
  `internal/fabricengine/hostgitrequest.go`: a moved records branch gets the way forward `run the lym verb again`.
  Commit `b3dfa7256`.
- **F4** — `pattern/PATTERN-tent-git-writes.md`: the Placement and rules rule now says a records commit acts in the records worktree of the caller's own pair, and points at `The own records commits`.
  Commit `9407257da`.
- **F5** — `docs/overview.md`: the `internal/strandbroker/` line now reads `stage, commit, reset or records commit`.
  Commit `79d079c5f`.
- **F6** — `_lym/landing/summary.md`: What changes list reworded as above; not committed, since it lies under `_lym`.

Gate: `lym gate test --guards ./internal/fabricengine ./internal/strandbroker ./internal/creelcli` passed tier0, its vet step, the guard step and tier1 on the commits before the self-check edits.
Tier 2 skipped the smoke test on the farm machine for the missing Landlock ABI and ran it here, where it passed.

## Self-check

- fix-code-correctness, LOW: the empty strand name made the smoke subtest's broker call fall back to the 5 s default keep-warm cap — fixed as proposed (driver-role name, driver added to `loadedCapFor`).
- fix-code-consistency, LOW: `internal/strandbroker/doc.go:15` leaves out the records commit — disputed, premise false (see Disputed).
- fix-proposal, LOW: F6's proposed text lists the background file twice — fixed differently (see F6).

All three forks returned a report; their reports are saved as `round-1-fixer-report.lens-<lens>.md`.

## Disputed

- **Self-check, fix-code-consistency LOW** — ground `premise false`.
  `internal/strandbroker/doc.go:15-16` reads "git runs one typed stage, commit or reset in the caller's own worktree, or one records commit in the records worktree of the caller's own pair", so it already covers the records commit.

## Deferred

None.

## Rulings

None.
