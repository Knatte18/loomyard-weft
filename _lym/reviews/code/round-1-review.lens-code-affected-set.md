```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Per change, the affected set I found, and whether it is covered**

1. **`arbiterInFlightFrom` now reads a marker with no strand as alive (`internal/battencli/inflight.go`).**
   - Covered: its callers, the `ArbiterInFlight` and `TacklerInFlight` closures (`wire.go:1329-1360`), need no edit.
   - Covered: the consumer, `arbiterHolds` (`notice.go:381-398`), still bounds by deadline plus `noticeReportWait`, and its doc says "live arbiter … within its deadline".
   - Covered: the `ChildArbiter.Alive` doc (`deps.go:119`) was updated.
   - Covered: `TestArbiterInFlightFrom` gained a row. `notice_test.go` fakes the seam, so it is unaffected.
   - Covered: the `ArbiterInFlight` field doc (`deps.go:234`, "held while a live arbiter may still settle") stays accurate.
   - Covered: the tackler share. Tackler markers are written only with `run.StrandGUID()` (`tackler.go:298`, `tackler.go:375`), so their behaviour is unchanged.
   - Not covered: the `battencli` package doc (`cli.go:173-174`) still says the notice "is held while the child's arbiter is live: the row reads the child's in-flight arbiter marker against the pair's reed directory". A strandless marker now holds without reading the directory, and while no arbiter strand is live yet.
   - Not covered: the `TacklerInFlight` closure comment (`wire.go:1344-1345`) is still accurate for tacklers. The `ArbiterInFlight` closure comment (`wire.go:1328`) is accurate as a summary.
   - Docs: nothing found in `docs/`, `PATTERN.md` or `pattern/` that describes this hold.
2. **`arbiterInFlightFrom` and `readTacklerAsArbiterMarker` move from `wire.go` to `inflight.go`.**
   - Covered: the ratchet entry is lowered to 1790, which matches `wc -l` (`filelength_test.go:10`).
   - Covered: the new file is 51 lines, under the cap.
   - Covered: `inflight.go` has a file header, as the shared directory needs.
   - Covered: no stale references remain. Grep found the symbols only in `inflight.go`, `wire.go` (call sites) and `wire_test.go`.
   - `wire.go`'s file header does not mention the moved readers, so it needs no edit.
3. **`shedarbiter` `writeMarker` and `removeMarker` logging.**
   - Covered: every raw `WriteArbiterMarker` and `RemoveArbiterMarker` call in non-test code outside `loomengine` now sits inside these two helpers (grep: `call.go:251`, `call.go:260` only).
   - Not covered: the package doc (`shedarbiter/doc.go:21`) says "Every write and removal of the marker is logged with its attempt, strand and deadline, and why it was made". The removal log carries only run and why (`call.go:263`).
4. **`sheddriver.RunnerShuttle.Start` logs its return.**
   - Covered: the callers (arbiter `call.go:351`, tackler `tackler.go:276`, others through the `AgentShuttle` seam) are unchanged in signature and behaviour.
   - Covered: `Spec.Role` exists (`spec.go:129`).
   - Covered: `sheddriver` already imports `logger` in several files.
   - Nothing in `sheddriver/doc.go` describes start logging.
5. **Commit messages.**
   - Covered: no `Pattern-Departure:` or `Loosened-Check:` trailers.
   - Covered: the `Root-Cause:` trailer on `7f82aff36` names the `arbiterInFlightFrom` matching rule that the diff changes.
   - Covered: no PATTERN changes are declared, and none are needed.
   - The commit message's claim that `wire.go` stays under its line ratchet holds.

**Findings**

- **F1.** LOW, class `consistency`, `internal/battencli/cli.go:173-174`.
  The package doc still says the notice hold reads the marker against the pair's reed directory while the arbiter is live. A strandless marker now holds without reading the directory, before any strand is live, and the diff leaves this doc stale.
  Evidence: `internal/battencli/cli.go:173-174` against `internal/battencli/inflight.go:28-29`.
- **F2.** LOW, class `consistency`, `internal/shedarbiter/doc.go:21`.
  The package doc claims every marker write and removal is logged with attempt, strand and deadline. `removeMarker` logs only the run and why.
  Evidence: `internal/shedarbiter/doc.go:21` against `internal/shedarbiter/call.go:263`.

**Tool calls**

- Grepped `*.md` files and Go comments for descriptions of the marker hold and read `cli.go:168-180`. The context lacked the docs that describe the changed hold.
- Listed the repo and grepped `docs/` for arbiter notice docs, and read `shedarbiter/doc.go:1-40`. The context lacked the docs tree and the package doc beyond the diff hunk.
- Grepped `docs/overview.md`, the `battenshed`/`battencli` "live arbiter" wording, and `sheddriver/doc.go`. The context lacked other prose that describes liveness or start logging.

I created no throwaway repositories.
