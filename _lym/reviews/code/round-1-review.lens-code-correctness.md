```yaml
lens: code-correctness
outcome: reported
```

My lens was code-correctness: I ran each function and branch the diff adds or changes on concrete inputs.

**Per-branch list**
- `RenderProgress`, nil `st`: returns `none`. Correct.
- `RenderProgress`, a `null` entry for a batch: `ok && bs == nil` is skipped before any dereference. Correct.
- `RenderProgress`, a waiting batch: the `waitsOnParent` branch is unchanged and gets no digest lines. Correct.
- `RenderProgress`, a terminal batch with a nil `Digest`: only the bare status line, with no dereference. Correct, and it matches the unchanged row at `template_test.go:1195-1198`.
- `RenderProgress`, a terminal `done` batch whose digest was filled by record-batch or recover-batch: status line plus three indented lines. Correct.
- `RenderProgress`, a terminal `failed` batch whose digest `failBatch` wrote: prints three `none` lines for lists that were never computed. Wrong (F2).
- `RenderProgress`, a terminal `dead` batch from recover-batch: it goes through `PersistRecoveryTerminal`, so deviations and departures were computed and renames are empty because there was no report. Correct.
- `RenderProgress`, a `stuck` batch from record-batch: the lists were set at `recordbatch.go:635-636`. Correct.
- `RenderProgress`, a batch stuck then recovered to `done`: progress shows only the recovery digest's renames. Incomplete (F1).
- `RenderProgress`, a batch whose scope guard could not run, or whose record has an empty `StartSHA`: prints `none`, the same as computed and empty. Wrong (F3).
- `progressDigestLines`, all-empty digest (`&Digest{}`): three `none` lines. Correct.
- `progressDigestLines`, a rename with an empty `Reason`: renders `Old -> New ()`. Cosmetic (F5).
- `progressDigestLines`, a `Reason` that holds a newline or `"; "`: breaks the block or merges entries. Wrong (F4).
- `joinedOrNone` on nil, empty, one item and two items: `none`, `none`, the item, the items joined by the separator. Correct.
- Error paths: the changed code makes no fallible call, so nothing can be swallowed.

**Findings**

**F1. MEDIUM, design.** `internal/websterengine/render.go:580-581` and `contracts/stencils/webster/webster-template-master.md:71`.
- **Summary:** for a batch that took more than one attempt, the progress lines show only the last attempt's renames. The stencil still says they are that batch's lists and that it "needs no digest of yours".
- **Evidence:** record-batch runs the post-batch pass with `report.Renames` whatever the report's status (`recordbatch.go:582`), so a stuck first attempt's renames are already applied to later cards. `PersistRecoveryTerminal` then replaces the digest with the recovery digest (`recoverbatch.go:826`, `bs.Digest = digest`), whose renames come from the recovery report alone (`recoverbatch.go:775`, `digest.Renames`).
- **Effect:** an earlier session's Master saw both attempts' digests; a resumed Master sees only the recovery's.
- **Not affected:** departures and deviations span `bs.StartSHA..head` for the whole batch, so they are complete.
- **Unconfirmed:** whether the recovery stencil makes the strand re-list the first attempt's renames. `webster-prefix-recovery.md` shows no such rule.

**F2. LOW, design.** `internal/websterengine/render.go:580`.
- **Summary:** a `failed` batch renders `scope guard deviations: none`, `pattern departures: none` and `renames: none`, but those lists were never computed.
- **Evidence:** `failBatch` writes a digest with only `Batch`, `Status`, `HeadSHA` and `Reasons` (`batchfail.go:141-146`).
- **Effect:** the stencil says each line reads `none` "when the digest lists none", so a printed `none` here is false: the lists were never measured. The digest lines are guarded only by `bs.Digest != nil`, not by status.
- **Fix:** render digest lines only for `done` batches, or for digests whose lists were computed.

**F3. LOW, design.** `internal/websterengine/render.go:599-600`.
- **Summary:** `none` cannot be told apart from "not computed", against the summary's design decision that "for deviations, `none` is the scope guard's result the summary must report".
- **Evidence for deviations:** when the scope guard cannot compute its delta, `PostBatchChecks` returns no deviations and only a could-not-run warning (`runplan/postbatch.go:279`, `:429-430`). The warning is not persisted on the digest, so the resumed Master reports "no deviations" where the guard did not run.
- **Evidence for departures:** `BatchDepartures` yields none for an empty `StartSHA` (`runplan/digest.go:57-63`), which renders `pattern departures: none` for an older record.
- **Uncertain:** how often a degraded guard reaches a `done` digest. The comment at `postbatch.go:426-427` says the done-checks have already blocked on the same infrastructure error.

**F4. LOW, design.** `internal/websterengine/render.go:601`.
- **Summary:** a rename's `Old`, `New` or `Reason` can hold a newline, which breaks out of the indented block. A newline followed by text such as `03-x: done` reads as another batch's status line.
- **Evidence:** `ParseReport` validates only that `old` and `new` are non-empty and different, and never checks `reason` (`runplan/report.go:59`, `:103-106`). YAML allows block scalars, so these values can span lines.
- **Also:** a `Reason` that contains `"; "` merges with the separator and splits one rename into what reads as two.
- **Not affected:** departure values are split per line by `departureTrailers` (`gitwrap.go:545`), so they cannot hold a newline.

**F5. NIT, design.** `internal/websterengine/render.go:601`.
- **Summary:** an empty `Reason`, which `ParseReport` allows, renders as `Old -> New ()`.

**Tool calls**
1. `render.go:555-590`: the full `RenderProgress` loop; the diff hunk showed only part of it.
2. `RenderProgress` callers and where `PostBatchChecks` lives: to find other consumers and the scope guard source.
3. `runplan/postbatch.go:274-300` and `:400-440`: the scope guard's could-not-run path; the manifest lacked it.
4. `recordbatch.go`, grep for `PostBatchChecks` and status gates, plus the recovery stencil: to check whether a stuck report's renames are applied.
5. The recovery stencils, grep for rename rules: to check whether a recovery re-lists a prior attempt's renames.
