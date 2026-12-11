```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change the diff makes, I found what reads, calls or describes it and checked whether the diff leaves it right.

**Per change: the affected set, covered or not**

1. **`ValidateEntrySlug` and `validateSlugIsFileName` (task.go), the `Store.Rename` target check, the `ApplyPatch` slug change and the replay `addEntry` slug check**
   - Callers: `NewTask` (from `UpsertTask`, `UpsertTasksBatch` and the merge upsert), `replay.addEntry` and `loomcli/raddlecontext.go:86`. All covered.
   - `raddlecontext.go:86` runs `ValidateEntrySlug` and then `fabricengine.ValidatePairSlug`. The `slug-invalid` list in `contracts/specs/raddle-proposal-spec.md:123` (length limit, `root`, pair slug rule) still holds, since the pair rule already refuses separators. Covered.
   - Docs: the `doc.go` "Slug rule" section and the rename.go doc lines are updated. Covered.
   - Tests: the `task_test.go`, `rename_test.go` and `replay_test.go` rows. Covered.

2. **`checkRenders` before save (board.go)**
   - Its only caller is `boardCriticalSectionRollingBack`. The function doc line is added. Covered.
   - Whether the "keeps taking writes" line in `doc.go` is consistent with this check is the handler's or correctness lens's question, not raised here.

3. **`followDecisionRecords` and `plainDecisionFile` (decision.go)**
   - Its only caller is board.go. Its doc is updated. Covered.

4. **Replay `removeEntry`, and the replay.go header and `doc.go` replay paragraph**
   - The docs are updated, and the base `doc.go:435` line on the promotion rule agrees with them. Covered.
   - Outside the code, `docs/research/bug-hunt-fabric.md:46` describes this fault. See finding 1.

5. **`applyWrite` signature (`*ViewEntry`, warning, error) and the `serveWrite` 200-with-warning answer**
   - Callers: `serveWrite` only.
   - Client: `board.html` `send()` is guarded for a missing entry. Covered.
   - Tests: the new server_test row. The existing 422 assertions (server_test.go:438 and :457) assert refusals before landing, so they are unaffected. Covered.
   - The write.go:2 header ("board's own checks all run") is still true.
   - The `boardserve` `doc.go` write paragraph is updated. Covered.

6. **New `Options` fields `ReadBound` and `ShutdownBound`, and the `Run` exit order**
   - Constructors: `boardcli/serveopen.go` `serveOptions` and the run_test fixture both set the fields. No other `boardserve.Options` literal exists. Covered.
   - `runServe` (serveopen.go:95-104): `errors.Join` keeps `errors.Is(err, ErrRunning)` working, and the clean exit still returns nil. Covered.
   - The `Run` doc and the `boardserve` `doc.go` Lifecycle paragraph are updated. Covered.
   - `docs/research/bug-hunt-fabric.md:89` notes that `Run` defaults no zero bound. It stays true and is not made wrong.

7. **The five fixed faults as a whole**
   - `docs/research/bug-hunt-fabric.md` files all five (lines 38, 43, 46, 47, 48).
   - Its preamble still reads `status: open` with outcome "open; nothing has yet acted on the study."
   - Its index entry is `docs/research/README.md:60`.
   - The diff touches neither. **Not covered.**

8. **Declared PATTERN changes**: the directive declares none, so there is nothing to check.

9. **Commit messages and departures**: there are no `Pattern-Departure:` or `Loosened-Check:` trailers. Each commit's message matches its own diff hunks. Covered from this lens.

**Findings**

1. **BLOCKING, design.** Location: `docs/research/bug-hunt-fabric.md` (preamble) and `docs/research/README.md:60` (index entry).
   - Summary: the diff acts on the study by fixing the five faults it filed. But it leaves the study's preamble at `status: open` / "nothing has yet acted on the study", and leaves the index entry as it was. That breaks `PATTERN-research-preamble`: "A change that acts on a study, declines it or replaces it updates the report's preamble and its index entry in the same change."
   - Evidence:
     - `pattern/PATTERN-research-preamble.md:18`
     - `docs/research/bug-hunt-fabric.md:3-10` (the preamble) and `:38, :43, :46, :47, :48` (the five faults)
     - `docs/research/README.md:60`
     - the diff stat, which touches no file under `docs/`
   - Fix: update the preamble's `status`/`outcome` to name the faults this change fixed, keep the study open for its other faults, and make the README index entry's outcome agree.

**Tool calls**

1. grep for the old and new doc phrases and the new bound names across Go, md and html: I needed the docs and tests outside the diff that state the changed behaviour.
2. grep of specs and docs for slug-rule and 422 mentions, the 422 assertions in boardserve tests, and the `Run`/`Options` callers: I needed the readers of the changed refusal, answer and `Options` shape.
3. Read of the `bug-hunt-fabric.md` preamble, its fault lines and its README index line: I needed the study that files these bugs.
4. Read of `runServe` error handling, the server_test 422 cases and `beginDrain`: I needed the caller's handling of the `errors.Join` return and the existing 422 assertions.
5. Read of the `raddlecontext.go` `ValidateSlug` site and the preamble rule lines: I needed to check whether the raddle spec's slug list went stale, and the rule's exact text.

I created no throwaway repository.
