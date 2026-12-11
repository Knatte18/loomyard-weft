```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency lens over the fix set — siblings, docs and tests, plus a rerun of the set searches for F1, F3 and F4.

Findings whose set I left unchecked: none. I reran the searches for F1 (engine task-write paths), F3 ("asks" wording) and F4 ("starting runs").

- F1 rerun: the engine paths that call `store.UpsertTask`, `UpsertTasksBatch`, `MergeTasks` or `promoteTo` are front.go:63, board.go:418, board.go:444, board.go:656, recordupsert.go:57, raddlefile.go:183 and siblings.go:180. Every path the review named now reports. `FileFrontTask` (front.go:63) drops its report, which matches the review's focus note that it writes lym-generated bodies.
- F3 and F4 reruns: no code, help, skill or package-doc text still says the body "asks its run", and none still says "starting runs on another hub". The only hits are research records, which the fix did not touch: docs/research/README.md:278 and docs/research/typescript-hub-trial.md:13.

**MEDIUM — reopen through `set-status` stays silent, but the new docs say a reopened task warns.**
- Changed text: internal/boardengine/doc.go, section "Steps outside a run": "the task is new, its body changed or it did not warn before, as a note made a task or a reopened task does not." The same wording is in `addedStepsWarnings`' doc and in the summary.md bullet "as a note made a task, a reopened task … does not".
- Evidence: `Board.SetStatus` (board.go:287-292) and `SetStatusReleasingProject`, which the page's release, draft and undraft use, run `boardCriticalSection` directly and never compute a report. The CLI `set-status` output has no warning either.
- Effect: a reopen warns only through an `upsert` that sets status. The usual reopen, `lym board set-status`, gives no warning, so the docs claim more than the code does.
- Fix options: narrow the wording to "a task an upsert reopens", or route `SetStatus` through `writeReporting` and surface the warning.

**LOW — the web server's package doc was not updated.**
- Changed text: internal/boardserve/server.go `serveWrite`, which now adds a `"warning"` key to a landed write's answer.
- Evidence: the "# Writes" section of internal/boardserve/doc.go (lines 23-29) describes how writes are answered (409 and 422 refusals) and still says nothing about a landed write carrying a warning.

**LOW — the page shows the warning styled as an error.**
- Changed text: internal/boardengine/board.html `send()`, which sets `state.messages[slug] = answer.warning`.
- Evidence: `writeControls` (board.html:694-695) renders `state.messages` with `class: 'error'`. A write that landed therefore looks like a refused one. The `.notice` class (board.html:47) is the warn-styled class.

**LOW — summary.md misplaces the siblings relative to `WriteReport`.**
- Changed text: "and `UpsertTasksBatch`, `MergeTasks` and `UpsertTaskWithRecord` in a new `WriteReport` beside the siblings".
- Evidence: siblings.go defines `WriteReport{Siblings, StepsWarning}`, so the siblings are inside the report, not beside it.

Throwaway repositories created: none.

Tool calls:
1. Grep for the F3 and F4 wording across Go, md and html: the review's F3 and F4 sets reach files outside my context.
2. Grep for the engine's store write calls: reruns the F1 set search, since the full call-site list was not in context.
3. Grep for warning use in boardcli and boardserve tests and docs: the test and doc siblings of the changed CLI and server answers were not in context.
4. Read boardserve/doc.go lines 10-32 and the doc.go mentions of `UpsertTaskWithRecord` and `FileRaddle`: the server's write doc and those engine doc sections were not in context.
