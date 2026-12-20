```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each output, comment and behaviour the diff changes, find what reads, asserts or describes it, and say whether the diff leaves any of it wrong.

**List, per change:**

1. **`loop.detail` and the interrupt-hook cause wording in `deadLoopStop`** (`internal/shedverbs/loopwait.go:747-758`). When the status file has moved, the detail now names the status file's step as in flight, plus a clause saying where the child started.
   - `internal/shedverbs/loopwait_test.go:712-721` (`StatusMovedByTheChild_StepFilesStillNamed`): updated to the new wording. Covered.
   - `loopwait_test.go:722-738` (rows where only the history moved, or the producer is now empty): `moved` is false in both, so they keep "step A" with no clause. Still correct.
   - `internal/shedverbs/loop_unix_integration_test.go:174` asserts `"; step A was in flight under trace "`. The fixture seeds the status at A (line 70), and the helper child does not move it, so `moved` is false and the assertion still holds. Covered.
   - `internal/shedverbs/doc.go:133` says loop.detail "names the loop log, the in-flight child, how the loop ended and an excerpt of the child's stderr". It is still true at that level of detail. Covered.
   - Stencils and specs: no file under `contracts/` quotes the detail wording. `shed-template-driver-guide.md:84-85` and `shed-template-driver.md:109` key on `interrupt_policy`, not on the detail. No change needed.
   - `docs/research/loom/adopt-build-revision-2026-11-16/report.md` names `loop-exited` halts without quoting the detail. No change needed.
2. **Other readers of the same "step in flight" notion in `loopExitStop`** (`loopwait.go:843-924`), none of which the diff touches:
   - The `AfterInterrupt` producer and `InterruptPolicyFor` come from the status file's `CurrentProducer` (`loopwait.go:845, 880`). They now agree with the detail's step in flight, where before they disagreed.
   - `first_producer` is `rec.CurrentProducer` (`loopwait.go:865`), which matches the new "started at" clause.
   - `status_moved` still uses `inFlightAt`, which compares producer and history length (`loopwait.go:878`). Its meaning is unchanged, and the test pins it at `loopwait_test.go:902-905`.
   - The stderr excerpt, trace copy, interrupted record and `OnStepOrphaned` still key on the pid record's child and trace id. That is correct, because the trace belongs to the same child.
3. **The doc comment of `deadLoopStop`** (`loopwait.go:724-727`): it is self-contained, and the dropped lines ("A moved status file therefore still names the child that was in flight") no longer appear anywhere else. Covered.
4. **Rubric checks:**
   - Commit messages and departures: commit 23669e36 has no `Pattern-Departure:` trailer, and nothing needs one.
   - Root cause: the `Root-Cause:` trailer names the defect the diff removes (`deadLoopStop` naming the pid record's start producer).
   - Declared PATTERN changes: the directive declares none, and the diff touches no `PATTERN.md` or `pattern/` file.
   - Repository rules: the change stays inside `shedverbs`, which `PATTERN-shed-driver` gives the stop chain to. No other entry is touched.
   - Stencil wording: no stencil is changed.

**Findings:** none. The diff leaves no member of the affected set wrong.

Throwaway repositories created: none.

Tool calls:
1. Grep across the repository for "was in flight" and "status file now reads", to find every reader of the detail wording outside the manifest.
2. Grep of contracts, internal, docs and pattern for loop-exited, the detail wording and first_producer, to find the docs and stencils that describe them.
3. Read of `internal/shedverbs/doc.go:110-144`, the package doc's description of loop.detail, which the manifest did not cover.
4. Grep for stencils and specs that mention the interrupted rule, interrupt_policy or in flight, plus `loopenvelope.go`'s first_producer, which the manifest did not cover.
5. Grep of the driver stencils and read of the `loopObject` declaration, to check which fields the driver rules read.
6. Grep of the shedverbs test-support files, to confirm whether the integration fixture's child moves the status file, which the manifest showed only as the seed.
