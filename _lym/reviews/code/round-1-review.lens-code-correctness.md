```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes through concrete inputs and traced the results.

**Functions, branches and cases:**
- **`finish`, the new `Parked` block** (`internal/loomshed/raddlefile.go:582-591`):
  - Tasks shape with no task parked: `Parked` gets `[part-a part-b]` and returns nil, and the notice has no clause. Correct.
  - Beam shape with `part-b` parked: the release skips `part-b`, `Parked` returns `[part-b]`, and the notice names it. Correct.
  - Empty `proposal.Parts`: `Parked` gets an empty slice and returns nil. Correct.
- **`finish` when `Parked` fails:** `halt` returns Stuck with Halt, the reason "read the parks over the filed tasks" and the `lym loom resume` way forward. Correct.
  - At that point the filing has landed, `PartsReleasedHash` is set and `NoticeSent` is false.
  - On resume, `AlreadyFiled` skips the filing, `CreateBeam` is idempotent, the release is skipped because the hash matches, `Parked` runs again, and the notice is sent once. Nothing is refiled or re-released, and no state is left inconsistent. Correct.
  - A cancelled context is caught first by `halt`'s `cancelErr`. Correct.
- **`finish` when `Parked` succeeds and `Notify` fails:** it halts. On resume the parks are read again, so the line reflects the parks as they stand at the retry. Correct.
- **`raddleFiledNotice`:**
  - With `parked` nil, it renders "...; every filed task is released; each starts once..." with no "bar" clause. Correct.
  - With `parked` `[part-b]`, it renders "...released, bar those under a park, each released once its park lifts: part-b; each starts...". Correct.
  - With `landed` non-empty, the landed suffix still follows. Correct.
- **Live `Parked` wiring** (`internal/loomcli/raddlewiring.go:271-288`):
  - When `openHubBoard` or `ListTasksFull` fails, the error is returned and `finish` halts. Correct.
  - With a missing board file, `ListTasksFull` returns nil, nil and `Parked` reports no park. Correct, since a filing cannot stand without the board.
  - The slugs come back in input order. Correct.
  - For a task under a parked project, `Of` walks the project chain and reports it parked, the same test `ReleaseRaddleParts` (`internal/boardengine/raddlefile.go:331-349`) and `unparkedParts` (`:230-239`) use. Correct for the tasks the filing itself left unreleased.
  - A filed task parked after its release, or one that landed before the notice, is reported parked. Wrong: see finding 1.
- **Test fixture `Parked`** (`internal/loomshed/raddlefile_test.go:134-136`): it filters the slugs it is given by `f.parked` and keeps their order. Correct.
- **shedrecipe fixture and envkit `Parked` stubs:** each returns nil, nil. Correct.

**Findings:**

1. **LOW, class `design`.** At `internal/loomcli/raddlewiring.go:271-288` (`Parked`), the park test alone says which tasks the notice calls unreleased. So a filed task that was released and then parked before the notice is named as held back, though it stands released. A task that is done while its own or its project's park stands is named the same way.
   - The window between filing and notice is short in the tasks shape. A beam's `CreateBeam` runs a child `lym`, and a halt followed by `lym loom resume` stretches the window to however long the operator takes. A park set in that window, on a task or its project, falls into this case.
   - Evidence:
     - `Parks.Of` judges the park alone and never the task's status (`internal/boardengine/park.go:29-50`).
     - `checkParkChanges` lets the operator or an orch park any entry, released or not (`park.go:56-81`).
     - The notice clause claims "each released once its park lifts" (`internal/loomshed/raddlefile.go:627-629`).
     - `ReleaseRaddleParts` itself leaves only draft tasks untouched under a park (`boardengine/raddlefile.go:337-343`).
   - Fix: name only the slugs that are under a park and still unreleased. That means a draft task with a zero `Released` stamp, which is the condition `releaseUnparkedRaddleParts` uses at `boardengine/raddlefile.go:261`.

No other findings: every error path the diff adds halts with the resume way forward, and no state is left inconsistent.

Tool calls: none. I created no throwaway repository.
