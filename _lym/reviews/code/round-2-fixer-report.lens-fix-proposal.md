```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge F1's proposed change (key a filer only when its run profile is `driver`) for concrete cases where it is wrong or breaks something.

**MEDIUM: the narrowing also removes the existing `batch` wait for ordinary runs.**

- **Changed text:** `internal/beamcli/dobbytriage.go#filingRunsInFlight` (the new `if !driver { continue }`), and the "A note of any other run follows its cadence alone" sentence in `docs/overview.md`.
- **What breaks:** at the merge base, a run's note waited for its run under `batch`, the default cadence.
  - `waitsForItsRun` required `Cadence == TriageCadenceBatch && FilingRunInFlight`, with no profile test.
  - `docs/overview.md:2395` at the base read: "Under `batch`, such a note waits while that run is in flight".
  - Commit `7fbb265ff` (2026-12-13, "Send triage batches after a quiet period and after the filing run ends") added that wait deliberately.
- **Concrete case:** on a `batch` hub with `triage_quiet_min` 5, an ordinary `tapestry` run files notes at 10:00, 10:20 and 11:00. The base sent them on one line after the run ended. The fixed code sends three lines while the run is still going.
- **Ruling:** `arbiter-r1-06091a` argues only from `immediate` ("an ordinary run's note goes to triage at once under immediate"). Its next sentence says "Only a filer task whose run profile is driver ... sets FiledByRun and FilerInFlight", with no cadence limit. The fix follows that literally.
- **What exists now:** the description says "under `batch` it no longer waits for an ordinary run". No reinterpretation flags `batch`.
- **Suggested handling:** keep the code as ruled, and tell the parent once that the ruling also drops the `batch` wait that was already on main. The other option is to keep the `batch` wait for every run and narrow only `immediate`, but that goes against the word "Only", so it is the parent's call.

I found no other case where the proposal is wrong. Reading the profile from the board entry, with the recipe default as fallback, is what the ruling permits.

Tool calls:
1. `git show` and `git log` on the merge base (`triage.go`, `dobbytriage.go`, `docs/overview.md`): my context held only the changed forms, not the base behaviour of the wait.

I created no throwaway repositories.
