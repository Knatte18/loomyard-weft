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
---

## Changes

- **F2, F3** (commit `414e3c9a6`, `internal/fabricengine/snapshotrecords.go`):
  `RecordsArchiveTags` returns the local tags alone only when `errors.Is(urlErr, gitrepo.ErrRemoteNotConfigured)`, and returns any other `RemoteURL` error wrapped as `read the origin of <root>`.
  After `slices.Compact`, `slices.DeleteFunc(..., repo.SHAExists)` drops held commits, and the fetch runs only when commits remain; the per-tag `Log` loop is unchanged.
  The doc says only the commits the repository lacks are fetched and that a failed read of origin's config is returned.
- **F1, F5** (commit `c2685684a`):
  every text the fix listed now drops the read-only or writes-nothing claim and says the verb reads the archive tags the records repository or its origin holds, fetching the commits only origin holds:
  `internal/reportcli/cli.go` (group Short and Long, convergence help), `fixers.go`, `raddle.go`, `cost.go`, `digest.go`, `timing.go`, `doc.go` (package line and the closing writes sentence), `internal/reportengine/doc.go` (package line), and `internal/gatecli/report.go` (file header and the help's closing line).
  `docs/overview.md`'s report module entries drop "read-only" except on `replies`, which opens no snapshot.
  F5 merges the two `reportengine/doc.go` lines into the proposed single claim.
- **F4** (commit `b185c7ba0`): `pattern/PATTERN-pair-remote.md` names "the run reports and the gate report's fixer tally" instead of the two verbs.
- **Self-check fixes** (commit `33483a6ad`): `internal/gatecli/doc.go`'s gate report paragraph states the origin fetch and no longer says the verb changes nothing;
  `internal/reportengine/source.go`'s `Open` doc names a failed read of origin's config among its errors.

Gate: `lym gate test ./internal/fabricengine ./internal/reportcli ./internal/reportengine ./internal/gatecli`, tier0, 1259 passed, 0 failed, 68 skipped.
Later changes were comment-only; `lym loom lint-comments` and `go vet` on the touched packages pass.
No test was added or changed, so nothing was red-checked.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.
- fix-consistency, LOW, `internal/gatecli/doc.go:880` still says the gate report changes nothing: fixed.
- fix-consistency, LOW, `Open`'s doc in `internal/reportengine/source.go` omits a failed origin-config read: fixed.
  The help texts' phrase "the commits only origin holds" names exactly the commits the repository lacks, so it already matches F3 and stays.

## Disputed

None.

## Deferred

None.

## Rulings

None.
