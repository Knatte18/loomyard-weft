---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed row reads through readDobbyRuns with a recording pusher reachable only through a non-nil runActs, which readDobbyRuns cannot take; the review's fallback of swapping to dobbyRunViews would not run readDobbyRuns at all. The new row lists the owned run through readDobbyRuns itself and fails when the acts != nil guard is removed (nil acts then dereference), which the guard is the only thing preventing."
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
---

## Changes

Three groups, by shared files, plus two follow-up commits from the self-check.

- `4e932ce01` fixes F1, F2, F3, F5, F6, F7 and F8, which share `dobbyreads.go`, the battencli integration test and `listing.go` or `passes_test.go`.
  - F1: `Listing` carries `PID` and `StartTicks`; `recordListing` stamps `os.Getpid()` and `d.startTicks`; `ReadListing` returns the `Listing`;
    `DobbyViewReader.runs` takes the state record and draws from the listing only when both match, else reads the run files.
    The doc comments of `Listing`, `recordListing` and `runs` say so.
  - F2: a `ReadOnlyListingOfARunOwnedHereStartsNone` row in `TestDobbyRuns_StartsThePusherOfOnlyAPairThisMachineOwns` lists through `readDobbyRuns` and asserts the run is listed and no pusher started.
    The table's other rows also assert the run is listed.
  - F3: `dobbyRunViews` judges a run again after a successful settle when its verdict waited on the code tip, and a failed read keeps the first judgment.
    No test drives that branch: no stand-in exists that puts a run's verdict on the code-tip wait through the run listing, so the commit message names the gap.
  - F5: the commit carries a `Root-Cause:` trailer.
  - F6, F7: `TestDobbyViewReader_DrawsALiveDobbysRunsFromItsListing` now seeds one batten run and holds the listed run's driver lock.
    It expects the run-file run from a dobby that is not live, a stamp of another process, a stamp of an earlier start, an undecodable record and an absent record.
    It expects `PassInFlight: true` for the held lock.
  - F8: `TestDrivePasses_RecordsTheListingItRead` asserts the stamp, that a removed record stays removed over an unchanged tick, and that a failed write is retried over unchanged runs.
- `12ae26bf6` fixes F4: the unseen-change line returns to the re-read bullet in `internal/dobbyengine/doc.go`.
- `096efe4c4` fixes F9: `beam/listing.json` joins `beam/state.json` in `pattern/PATTERN-lym-files.md`.
- `e1fd68196` and `d61c80ab3` follow from the self-check: the `internal/battencli/cli.go` header and the `doc.go` listing bullet now state that the record is drawn only while the live dobby wrote it.

A gate finding then flagged the doc comments of `DobbyViewReader.runs`, `Listing` and `recordListing` for wrapped breaks.
Each is rewritten as one sentence per line, none past 120 characters; the text is otherwise unchanged.

A later verify run failed `internal/gatecli` `TestFarmRunPassIsCarried`.
This branch changes nothing under `internal/gatecli`, and the test passes alone at tier 1, so I made no change for it.
The failed run took 21.9s on a loaded machine, which points to a timing flake of the farm test.

Red-checks, each by breaking the code, running the test through `lym gate test --tier 1` and restoring it:

- Removing the `acts != nil` guard: `TestDobbyRuns_StartsThePusherOfOnlyAPairThisMachineOwns/ReadOnlyListingOfARunOwnedHereStartsNone` failed.
- Removing the PID and StartTicks comparison: `TestDobbyViewReader_DrawsALiveDobbysRunsFromItsListing` failed at the other-process and earlier-start steps.
- Making the unchanged-listing skip never fire: `TestDrivePasses_RecordsTheListingItRead` failed at `passes_test.go:595`.
- Discarding the result of the driver-lock probe: `TestDobbyViewReader_DrawsALiveDobbysRunsFromItsListing` failed on the live-half `cmp.Diff`.
- The undecodable and absent-record steps of F7, the retry step of F8 and the stamp assertion of F8 were not red-checked on their own.

After the last code change the gate ran `./internal/dobbyengine` and `./internal/battencli` whole at tier 1: every test passed.
The two follow-up commits changed comments only and were checked with `go build`.

## Self-check

Four forks returned; their reports are saved beside this one as `round-1-fixer-report.lens-<lens>.md`.

- fix-consistency, LOW: `cli.go` header stale — fixed in `e1fd68196`.
- fix-consistency, LOW: `doc.go` bullet omits the stamp — fixed in `d61c80ab3`.
- fix-code-correctness, LOW: the read-only row's pusher assertion cannot fail — disputed, every fix worse (below).
- fix-proposal, LOW: same finding as the previous line, merged — disputed.
- fix-code-correctness, LOW: F3 re-judge leaves `NoSlot`, `ChildDriverLockHeld` and `PairKept` as first read — disputed, premise false (below).
- fix-code-correctness, LOW: a listing with PID 0 matches a state record with PID 0 — disputed, premise false (below).
- fix-affected-set: no findings.

## Disputed

These are fork findings from the self-check, not findings of the review.

- Read-only row's pusher assertion, ground `every fix worse`:
  the row's `started` check is vacuous because the recording stand-in cannot reach `readDobbyRuns`, but a regression that passes real acts there needs a production seam only a test would use.
  Evidence: `internal/battencli/dobbyreads.go:278` fixes `readDobbyRuns`'s call to `dobbyRunViews` with nil acts, and `internal/battencli/dobbyreads.go:460` is the one guard, which the row pins.
- F3 re-judge leaves derived fields, ground `premise false`:
  the settle only fetches, pushes or fast-forwards git refs, so it changes the code-tip inputs of the verdict and no record the parked state or pair kept state derive from.
  Evidence: `internal/battencli/codetipsettle.go:113`.
- PID 0 match, ground `premise false`:
  every writer of the record stamps `os.Getpid()`, which is never 0, so a record with PID 0 has no writer.
  Evidence: `internal/dobbyengine/listing.go:47`.

## Deferred

Nothing.

## Rulings

None.
