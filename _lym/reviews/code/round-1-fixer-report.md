---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Two steps of the proposed test would not hold. A cherry-pick of x makes a new commit, so x stays out of HEAD and the wanted true fails. Asking HEAD and then its parent both answer true, so a cache that ignored the sha would pass. The test asks HEAD (true), then the side commit (false), then fast-forwards HEAD onto it and asks again (true)."
  - id: F3
    disposition: deferred
    reason: "No profile could be taken from this session. The running overview has no pprof hook, /proc/sys/kernel/perf_event_paranoid is 4 so perf cannot record it, and an after figure needs the new binary deployed and run against live runs. The unmeasured claim is removed from the summary, which now states that no profile was taken and names the per-call reads left alone."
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
---

# Fixer report, code round 1

## Changes

- F1: `TestOriginCodeTipReadsAgainOnceARefMoves`, with rows `MovedRecordsTip` and `MovedOriginCodeTip`.
- F2 (fixed differently): `TestHeadContainsWalksAgainForAnotherShaOrAMovedHead`.
  Not made: the proposed cherry-pick and the HEAD-then-parent ask, for the reasons in the frontmatter.
- F3 (deferred): `_lym/landing/summary.md` only.
- F4: a limited first-parent row in `TestReportReads`, and a limited search over a copy of the repository without A's loose object.
  The unverified fact holds: the fixture's objects are loose, since the removal succeeds in the passing run.
- F5: `gitrepo.Repo.CommitContains` walks from a given commit, `HeadContains` calls it with HEAD's,
  and `fabricengine.HeadContains` reads HEAD once.
- F6: the `OriginCodeTip` doc comment states the kept reading.
- F7: the fix key's fallback, a doc change in the `keptCodeTips` comment, `doc.go` and the summary.
  The unverified fact: `RepoWiredNames` returns `([]string, error)`.
  The anchor is derived from the tree of the transition commit, which is known only after the history walk,
  so it cannot join the key before the lookup.
- F8: the `TestOriginCodeTip` row `ATipWithNoCodeBranchRefFromOriginIsMissing`.
- F9: the summary names the new failure.
- Gate repair: rewrote the flagged comment lines in `originreads.go` and `blobread.go` as shorter sentences, one per line.

No existing assertion was loosened.
Nothing was pushed.

## Verification

- `lym gate test --tier 1 ./internal/fabricengine ./internal/gitrepo`: 1804 passed, 0 failed, 144 skipped; the new tests and rows passed.
- `lym gate test ./cmd/lym ./internal/fabricengine ./internal/gitrepo ./internal/battencli ./internal/pairteardown`:
  tier0, 2475 passed, 0 failed, 546 skipped.
- After those runs, only comment lines changed in code, by the self-check and the gate repair.
  `go build ./internal/fabricengine` and `go build ./internal/gitrepo` passed after the gate repair.
  No test ran after it.
- `lym loom validate-description` passes.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, summary "never stale" and intro claims left unqualified: fixed as proposed.
- fix-consistency, LOW, `doc.go` "function of the commits" left unqualified: fixed as proposed.
- fix-proposal, LOW, `doc.go` added sentence contradicts the one before it: fixed as proposed (same defect as the line above).
- fix-affected-set, MEDIUM, summary "never stale" bullet: fixed as proposed (same defect as the fix-consistency summary line).
  It left F3 unchecked, having no set of per-frame reads to measure without a profile.

## Disputed

None.

## Deferred

- F3: the profile before and after the change, and the measured figures in the summary.
  It needs someone who can profile a deployed `lym batten overview` with several runs in flight:
  either `perf` with the permission to attach, or a profiling hook built into the binary.
  Whether `LoadConfig`, `RecordsRepoRoot` or the ref opens in `OriginCodeTip` are worth caching waits on that measurement.

## Rulings

None.
