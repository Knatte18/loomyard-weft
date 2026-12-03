```yaml
lens: code-tests
outcome: reported
```

Task: review the tests of this diff under the code-tests lens.

**Critical behaviours and the tests that pin them**

1. **Recorded-issue filter.** Issues an import or a fold already recorded stay out of the intake listing. A break would re-take a recorded issue and write a duplicate board entry. Pinned by `TestHubIntakeDeps_ReadsTheBoard`: `internal/beamcli/dobbyintake_integration_test.go:157-170` expects #7 (import) and #8 (fold into `inherits-full`) left out, and #9 and #10 kept.
2. **Trust verdict carried through the filter.** An outsider issue must stay marked untrusted. Pinned by the same test: `wantListed` holds `{Number: 9, Untrusted: true}` beside `{Number: 10}`, at `:167`.
3. **Order of the listing kept.** `unrecordedIssues` promises "in the order of reads". Pinned: `cmp.Diff` on an ordered slice, at `:167-170`.
4. **Bug-note selection.** Only open notes labelled bug are listed, so the triage never acts on a done note, a non-bug note or a bug task. Pinned at `:131-141`: `fixed-bug`, `idea-note` and `bug-task` are absent from `want`.
5. **Each bug note's autonomy level.** The level comes from the prime, from the note's `run_settings`, or reads as unread. A wrong level lets the triage act at full autonomy where it must not. Pinned at `:131-136`: `inherits-full` is Full, `on-bug` is On, `bad-level` is Off with `LevelUnread`.
6. **Outsider mark on an imported note.** Pinned at `:135`: `outsider-bug` has `OutsiderText: true`.
7. **Prime level read.** Pinned at `:122-124`.
8. **Entry creation times.** `EntriesCreated` names every entry, and each note's `Created` matches it. Pinned at `:143-155`.
9. **GitHub read before the board load.** The diff changes this order in `internal/beamcli/dobbyintake.go:80-84`, and no test pins it. It is no finding: the change description claims no fix here, and the return value is unchanged except under a concurrent import.

**Findings**

- **LOW · consistency** — `internal/beamcli/dobbyintake_integration_test.go:137`. The comment says the ignored `Handle` field is "checked against EntriesCreated below". `EntriesCreated` returns only slug→time (`internal/beamcli/dobbyintake.go:50-58`), and the loop at `:151-155` checks only `Created`. Nothing checks `Handle`, which `bugNotes` copies from `task.Handle` (`dobbyintake.go:128`).
  - Fix: assert each note's `Handle` is non-empty and distinct, or reword the comment so it claims only `Created`.

No narrow-test findings: the diff adds one broad test, and no existing test covers `bugNotes`, `hubIntakeDeps` or `unrecordedIssues` (search over `internal` test files). No new assertion on static prose, and no expected value comes from the code under test; `Created` is compared across two separate seams, not recomputed.

Out of my lens, noted only: the test hand-writes `hubissues.IssueRead` values at `:157-162`.

Tool calls: none, since the inherited context held everything this lens needed. No throwaway repositories created.
