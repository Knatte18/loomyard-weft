```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I looked for everything the diff's changes force outside the lines it touches.

**Affected sets**

1. **An idle store now drops its pack index** (`releaseIdle`, `dropHeld`, `indexed=false`).
   - Every `readGoGit` caller goes through `syncPacks`, which rebuilds the index when `indexed` is false. Covered.
   - `indexBuilds` and `reindexCount` are read only by tests. A build after a drop is not counted as a reindex, so the `reindexCount == 1/0` assertions hold. `HandlesShareOneObjectStore` reads twice well within 30 s. Covered.
   - The idle step of `TestGoGit_StandaloneRepo` still holds. Its "dropped its cached objects" wording is still true. Covered.
   - `PATTERN-gitrepo-client-boundary.md:55-61` is updated, and `gogit.go`'s constant, field and `readGoGit` comments are updated. Covered.
   - The `objectStore` type doc, the `gogit.go` header and the opening of the `doc.go` paragraph are **not covered** (findings 2 and 3).
2. **New export `ReleaseObjectMemory`.**
   - Its one production caller is `detachfront.go:512`. That path serves both `gate test` (`cli.go:138`) and `card-verify` (`cardverify.go:168`). Covered.
   - `internal/gatecli` already imported `gitrepo` in `scope.go`, `report.go`, `green.go` and `farmattempt.go`, so there is no new package edge. The boundary guard scans only `internal/gitrepo` runner calls. Covered.
   - `gatecli/doc.go`'s "Capped call" section says nothing about memory, so nothing in it is stale. Covered.
   - `detachfront.go` is 984 lines, under the 1000-line limit. Covered.
3. **`startHeapReport` renamed to `heapReport`, `measureStartHeap` renamed to `measureHeap`.** No old name is left in `.go`, `.md` or `.yaml` files. The JSON keys are unchanged. Covered.
4. **New file `<trace>.heap.json` in the logs directory.**
   - `TraceFilesFor` (loom and batten looparm) matches only `.log` names, so it does not pick the file up as a trace. Covered.
   - `pairteardown/archive.go:188` takes every regular file of the logs directory, so the report goes along with the traces. Covered.
   - The retention sweep (`exitsweep.go:26`, `cleanupcli/segments.go:160`) is **not covered** (finding 1).
5. **SIGUSR1 handling on commands marked `WaitingProcessAnnotation`.** All annotated commands get it through the root pre-run. The annotation's own doc is **not covered** (finding 4).
6. **Study marked acted-on.** The preamble and the index entry changed together. The outcome opens with none of the barred status words, and the body is untouched, as `PATTERN-research-preamble` asks. Covered.
7. **Rubric items.** No stencil changed, no PATTERN change is declared, and no commit carries a `Pattern-Departure:` trailer or needs one that I found.

**Findings**

1. **MEDIUM, design, `cmd/lym/heapsignal_unix.go:45`.** Heap reports are never removed by trace retention.
   - The report is named `trace-…-<pid>.log.heap.json`. `traceFilePattern` ends in `\.log$` (`internal/logger/retention.go:22`), and `planSweep` skips every name that does not match (`retention.go:115`).
   - Both the exit sweep (`cmd/lym/exitsweep.go:26`) and `lym cleanup` (`internal/cleanupcli/segments.go:160`) therefore delete the trace and leave its heap report. Reports pile up in long-lived logs directories, such as the prime's, with no bound.
   - Fix: have the sweep treat the suffixed file as part of its trace group, while `TraceFilesFor` keeps leaving it out.
2. **LOW, consistency, `internal/gitrepo/gogit.go:217`.** The `objectStore` doc contradicts the change.
   - It still says "Decoding a large repository's pack indexes costs seconds of CPU".
   - The diff removed that same "seconds" claim from the `idleRelease` comment and from `PATTERN-gitrepo-client-boundary.md:56`. The change description puts the cost at about a tenth of a second on the 1.34M-object records repository.
   - Fix: drop "seconds of" here too.
3. **LOW, consistency, `internal/gitrepo/gogit.go:3` and `internal/gitrepo/doc.go:61`.** Both still state the old lifetime of the index.
   - `gogit.go:3` says "a pack index is decoded once per process and pack set". `doc.go:61` says "a long-lived process decodes a repository's pack indexes once per pack set".
   - Both are now false after each idle drop, and each contradicts the lines the diff added below it (`gogit.go:6`, `doc.go:63-64`).
   - The PATTERN file got the qualifier "while it reads"; these two did not. Fix: add the same qualifier.
4. **NIT, consistency, `internal/clihelp/annotations.go:18-21`.** The `WaitingProcessAnnotation` doc describes only the smaller heap growth. The annotation now also decides whether SIGUSR1 writes a heap report or keeps its default action, which ends the process. Fix: one added sentence.

**Tool calls (3)**

- A search for the old names, `gitrepo` importers and descriptions of the pack index. My context lacked a repository-wide check of the renames and of the import edge.
- A search for trace-directory readers, PATTERN log rules and `gatecli/doc.go` mentions. The trace-reader part failed on a regex error; the rest answered.
- A rerun of the trace-directory reader search, with file lengths, the "Capped call" section and `annotations.go`. My context lacked the sweep's callers and the annotation's doc.

No throwaway repository was created.
