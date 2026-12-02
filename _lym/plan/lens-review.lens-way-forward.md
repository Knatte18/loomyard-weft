```yaml
lens: way-forward
outcome: reported
```

Way-forward lens review of the plan's refusal, stop and recovery steps.

- **MEDIUM — Card 9 (D6 listing), `ListLanded`:** "a row that does not decode is an error naming the tag" fails the whole `lym report landed` call. Every listing then fails for good, with no way forward that can succeed, because D7 keeps archive tags forever and a tagged tree never changes.
  - Evidence: `plan:internal/reportengine#ListLanded` Intent, together with D7 "No code deletes an `archive/<slug>/*` tag".
  - Precedent: `selectRuns` and `readLoomRecords` (`internal/reportengine/runs.go:155`, `:270`) record an undecodable record as a per-tag `Finding` and go on.
  - Fix: list that tag with the decode error as its reason (or as a finding), and keep listing the other runs.
- **MEDIUM — Card 7 (D5), `indexRowBase`:** a failed `boardengine.OpenHub` or `GetTask` read, or a failed `driftengine.ReadRecords`, fails `writeIndexRow`, and with it Finalize's landing. This happens after the parent-side merge already landed locally.
  - Before this plan, Finalize never read the board on this path. A persistent board read failure now stops the landing with a raw error that names no way forward.
  - Evidence: `plan:internal/loomcli#indexRowBase` Intent and the `writeIndexRow` text "a failure fails the call".
  - Fix: read the board fields tolerantly (empty handle and title, logged), or name the way forward in the error.
- **LOW — Overview Shared Decisions and Card 7:** both say a failed landing record, settle or index row write "fails the Finalize call, so the driver re-steps it". A plain, unmarked error is recorded as a failed stop, which waits for `lym loom resume`; the driver does not re-step it.
  - Evidence: `internal/shedengine/failedstop.go:16-27`. The `Transient` class is empty unless the error is marked, and only marked errors are waited out (as `mergeUnlocked` does with `MarkTransient`, `internal/landingshed/finalize.go:465`).
  - Recovery still works: a resume re-enters `landHeld`, then `settleLanding("")`, then `pushParent`. The error text should name `lym loom resume`, or the stated mechanism should be corrected.
- **LOW — Card 3 (D3), `keepParentAsks`:** "A failed copy fails the update, so nothing is written live either."
  - A persistent copy failure, such as an unwritable `_lym/kept/asks` or a directory blocking the copy path, makes every ask record, answer, expire and settle fail. The error is wrapped as `burler: …: <io error>` and names no way forward.
  - Callers keep failing: `parentReviewAwaitVerb` and `parentReviewAnswerVerb` (`internal/loomcli/parentreview.go:212`, `:242`), `agreementGate` (`internal/driftengine/judgeparent.go:143`) and `(*parentAsker).settle` (`internal/shedadapters/parentseat.go:263`). Before this plan none of them could fail on a tracked copy.
  - The card's own blocked-copy test row confirms the stop but plans no next step. The error should name the kept path to clear.
- **LOW — Card 3, the seed path:** the card does not say what happens when the live record is absent and the tracked `asks.json` copy does not decode. `updateParentAsks` would then fail every read and write of the asks, with no stated way forward.
  - Evidence: `plan:internal/burlerengine#updateParentAsks` Intent ("it decodes the copy …"); no undecodable-copy branch is planned.
- **LOW — Card 9, rule 4 (failed rename):** the card says "a failed rename after the removal leaves dir absent". It does not say whether the `.extract` sibling, which then holds the whole extract, is kept, or what the error names.
  - If the sibling is removed, the extract is lost. If it is kept, the next run is refused as a leftover sibling, and the operator removes the sibling and re-runs, which progresses.
  - The error should name the sibling path and that way forward. The acceptance criterion "leaves no sibling behind" applies only to failures before the rename.
  - Evidence: Card 9 Intent rule 4, and the D6 criterion on an extract that fails part-way.
- **LOW — Card 9, rule 4 (leftover-sibling refusal):** its way forward is "remove the sibling by its path", but the card does not require the message to carry that path. The sibling's name (`<dir>.extract`) is derived inside the verb, so the operator cannot follow the step unless the message names it.
- **LOW — Card 9 (extract into a missing parent directory):** when `<dir>`'s parent does not exist, `os.Mkdir` of the sibling fails with a raw error and no named way forward, for example "pass a directory whose parent exists". No refusal for it is planned.

Per refusal, the next step and whether it progresses:
- Non-empty `<dir>`: pass an empty or new directory. Progresses.
- Symlink or non-directory `<dir>`: pass a new or empty real directory. Progresses.
- `<dir>` is the current directory or holds it: pass a new directory or one outside it. Progresses.
- Slug with no archive tag: `lym report landed` lists the slugs it has. Progresses.
- Foreign `--tag`: `lym report landed --slug <slug>` lists the run's tags. Progresses.
- `--extract` or `--tag` without `--slug`: pass `--slug`. Progresses.
- Leftover sibling: remove the sibling. Progresses only if the message names its path.
- Killed extract: the leftover sibling is refused on the next run, and removing it progresses.
- Card 4 copy failures: logged, never a stop. Nothing to check.
- Card 7 settle or row failure: failed stop, then `lym loom resume` re-enters the held-landing path. Progresses, though the mechanism is misstated.
- Card 3 copy failure: no next step named. Does not progress while the copy path stays blocked.
- Card 9 undecodable index row: no next step can succeed. Does not progress.

Further tool calls:
- grep of `internal/shedengine` and `internal/sheddriver` for how an unmarked producer error is handled, because my context did not show the driver's treatment of a non-transient error.
- Read of `internal/shedengine/failedstop.go:1-45`, to confirm that an unmarked error is recorded as a failed stop rather than re-stepped.
