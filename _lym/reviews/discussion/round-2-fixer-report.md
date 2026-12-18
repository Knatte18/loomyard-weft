---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1, fixed as proposed: in `_lym/discussion/decision-record.md`, D9's part 4 now keeps `status: open` and rewrites the outcome to name this task for the template recommendation, `git-lookups-in-process` for the git lookups and `batten-fabric-test-restructure` for the restructure.
  D9's rationale says the status turns `acted-on` only when the last open recommendation is acted on, which is no part of this task.
  D6 item 4 says "final outcome update".
  The second D9 Review criterion says both still read `status: open` after part 4 and name all three entries.
  In `_lym/discussion/support-log.md`, Q7 now answers "Not by this task".
  Checked: both board entries exist (`lym board list`), and `docs/research/README.md` keeps studies acted on in part at `open`.
- F2, fixed as proposed: D7's command and both D7-based criteria (D7, and the D2 `internal/battencli` one) now name `--host local`.
  D7 reads figures from `lym gate report --slug <the part's slug>`, and an entry counts only when its `host` is this machine and its `measured` time falls between the call and the read.
  Both criteria now state each run's `host` beside its `measured` time.
  Checked: `internal/gatecli/report.go:311-314` keeps the newest record per package and tier, and the `--host` and `--slug` flags are in the help output.
- F3, fixed as proposed: D7's paragraph on a missed target now takes each test's git calls from one census run on the after tree, using the study's Method command.
  The D7 criterion asks for each test's fixture git count from that census run.
  Checked: the census flags exist at `internal/testkit/costkit/costkit.go:25-28,79-81`.
  Self-check forks confirmed that `lym gate test` passes arguments after `--` to the test binary.
  Still unverified: an actual census run under today's `lym gate test`; this round ran none.
- Self-check fix: Q7's round tag in the support log now reads "(D9, changed in review rounds 1 and 2)".

## Self-check

- fix-consistency, LOW, Q7 round tag still names only round 1: fixed (tag now names rounds 1 and 2).
- fix-claims: no findings.
- fix-proposal: no findings.
- fix-way-forward: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
