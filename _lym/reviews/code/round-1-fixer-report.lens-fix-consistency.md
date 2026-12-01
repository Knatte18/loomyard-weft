```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix change set for agreement with sibling docs and cross-references (fix-consistency lens).

**Finding 1: LOW.** The new `EndRecord` is missing from the lists that name every end function.
- Changed text: `internal/runproc/end.go` adds the exported `EndRecord`, and the header comment of `end.go` was updated to list it.
- Stale siblings:
  - `internal/runproc/doc.go:31` says "End, EndSparing, EndRole and EndSubject are the only ways an owner's registered processes are ended".
  - `internal/runproc/doc.go:45` documents `EndRole` as "End for one role", with no counterpart for `EndRecord`.
  - `internal/runproc/doc.go:58` lists "End, EndSparing, EndRole, EndSubject and EndProcess" as the functions that signal nothing on Windows.
  - `pattern/PATTERN-child-processes.md:34`, `:37`, `:45` and `:59` all carry the same closed list of end verbs. Line 34 is the rule headline, and line 59 says review checks that each end goes through one of them.
- Impact: the capture start now ends through `runproc.EndRecord`. That is outside the rule's closed list, so a reader checking by that rule reads it as a violation. `doc.go` also still says `EndRole` is the one-part end, which hides `EndRecord`.
- Fix: add `EndRecord` to those lists and give it one line next to `EndRole`.

**Finding 2: LOW.** The capture verb's description changed in `driftcli/cli.go`, but its sibling description may not have.
- The grep for "reads running" found no other doc that restates the capture contract, so the cli help text may be the only copy.
- I did not open `internal/driftcli/doc.go`, which the grep skipped because it matches on "returns once its record reads running" only in `cli.go`. If `doc.go` describes `capture`'s return values, it lacks the new `queued` state. This is unverified.

**Checked and consistent:**
- `loom-status-spec.md:72` now lists `gate-parent`. The only other place naming the cause trio is `shedadapters/multillm.go:277`, and that one already names `gate-parent`.
- The `end` seam's change from `func()` to `func(pid int)` has one test caller, which was updated. The `ends…` predicate helpers all moved to `func(Record) bool`.
- The `PATTERN-daemon-wakeups.md` bullet names the verb's keep-warm cap, which matches the `QueueCap` wiring in `startMainCapture`.

Throwaway repositories created: none.

Tool calls (1 of 6):
1. One `grep` for the stuck-cause trio, the `EndRole` mentions in `runproc/doc.go`, patterns and contracts, and the "reads running" capture description. My context held none of the sibling docs.
