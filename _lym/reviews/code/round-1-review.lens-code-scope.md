```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I mapped each change in the diff to a goal point of the decision record, and each goal point to the changes that build it.

**Decisions** (taken from the `## Goal` of `_lym/discussion/decision-record.md`; the record has no `Added after Discussion` entries):

- **G1.** Carry the post-save render warning in the write reports, for example `WriteReport` and `PromoteResult`.
- **G2.** Print that warning under the board CLI's existing `warning` key for a `lym board` caller that reads JSON.
- **G3.** Give the warning to Go callers such as the web server.
- **G4.** The goal frames the work as changing "every write method's return path". This bounds G1 to G3: the goal names every write, not a subset.

**Changes → decision:**

- **C1.** `board.go:97-104` and `137-365`: `renderFailedWarning` const, `boardCriticalSectionRollingBack` returns the warning as a third value, and `boardCriticalSection` drops it. → G1.
- **C2.** `siblings.go:120-205`, `board.go:672-720` and `recordupsert.go:50-511`: the `RenderWarning` field on `WriteReport`, `UpsertResult` and `PromoteResult`. `writeReporting` and `UpsertTaskWithRecord` fill it, and `UpsertTaskReporting` and `PromoteTo` copy it. → G1.
- **C3.** `board.go:474-481`: `SetDeps` returns `WriteReport` instead of `[]Sibling`. → G1 and G2.
- **C4.** `boardcli/cli.go`: promote, upsert (both paths), upsert-batch, merge and set-deps join the warning into `warning`, and their Long help names it. → G2.
- **C5.** `boardserve/write.go:139` and `194`: create, edit and promote join the warning into their answer. → G3.
- **C6.** `runsettings.go:44` adapts to the new signature, and `siblings_test.go:37-40` adapts to `SetDeps`'s report. → Forced by C1 and C3.
- **C7.** The doc lines in `boardengine/doc.go`, `boardcli/doc.go` and `boardserve/doc.go`. → Forced by C2, C4 and C5.
- **C8.** Tests: `TestRenderFailureAfterTheSaveKeepsTheWrite` gains new assertions, and `TestCLI` gains the step `RenderFailureWarning`. → Forced by C2 and C4.

No change lacks a trace. No unrequested scope.

**Decision → changes:**

- **G1** is built by C1, C2 and C3, but only for writes routed through `writeReporting` or `UpsertTaskWithRecord`.
- **G2** is built by C4, but only for upsert, upsert-batch, merge, promote and set-deps.
- **G3** is built by C5, but only for create, edit and promote.
- **G4** is partly built: see F1.

**Findings**

**F1**
- severity: MEDIUM
- class: scope
- location: `internal/boardengine/board.go:100-104`, `boardCriticalSection`
- summary: The goal asks for the warning on "every write method's return path". The diff carries it only on writes that already returned a report. Every write through `boardCriticalSection` drops it on purpose:
  - `SetStatus` (`board.go:333`), `SetRunStatus` (`424`), `RemoveTask` (`436`) and `Prune` (`743`)
  - `rename.go:39`, `intake.go:103`, `queue.go:127`, `sketch.go:87` and `decision.go:49`
  - `beamend.go:11`, `projectrelease.go:21` and `raddlefile.go:107` and `362`

  So the CLI verbs set-status, remove, rename and prune still print no `warning`. The web server's release, draft and undraft (`boardserve/write.go:141`, `setStatus`) still give their Go caller nothing. That leaves the gap the goal names: "Go callers such as the web server get nothing".

  The change description's "Scope: writes that return a report" (`_lym/landing/summary.md`) narrows the goal. No ruling or `Added after Discussion` entry records that narrowing.
- evidence:
  - the decision record's `## Goal`, paragraph 1
  - `board.go:100-104`
  - the `boardCriticalSection` call sites found by grep, listed above
  - `boardserve/write.go:141` and `197-240`
  - `summary.md`, "Design decisions"
- fix: Carry the render warning on the remaining write methods and print it under `warning` on their CLI verbs and web-server answers. If the parent accepts the narrower set, defer this finding to the parent so it can rule on that.

**F2**
- severity: LOW
- class: scope
- location: `internal/boardengine/front.go:62`, `FileFrontTask`
- summary: `FileFrontTask` routes through `writeReporting` but discards its report (`result, _, err`), so the render warning never reaches the front-task caller. This is one more write that G1 and G3 leave without the warning. Unlike F1's writes, it already holds the report in hand.
- evidence: `front.go:62` and `76-79`, which return only `Task` and `error`.
- fix: Return the report's `RenderWarning` from `FileFrontTask` to its caller, or name the exclusion in its doc comment.

Tool calls: none. Every file and line cited above was already in the inherited context.

Throwaway repositories created: none.
