```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1–F3 change set.

Sets left unchecked: none.

1. **LOW**
   - **Changed text:** the new failed-lookup behaviour of `PIDInNamespace`, `liveHolder`, `checkResumable` and `sessionHolder`, set against `_lym/landing/summary.md`.
   - **Summary:** the change description does not say that a lookup that could not rule the process out is now a resume warning or a `SessionHolder` error.
   - **Evidence:** the `PIDInNamespace` paragraph says only "it matches `/proc/<pid>/ns/pid` and the last `NSpid` value. It reports false on Windows." No design decision in the file mentions the failure path. The relaunch paths refuse on that warning (`internal/shuttleengine/relaunch.go:61`, `accountrelaunch.go:410`), so it is a behaviour change a reader of the description would expect to see.

I found no other disagreement:
- The callers of the changed signatures are covered.
- The consumers of the new warning and error agree with it (`relaunch.go:61`, `accountrelaunch.go:410`, `stepstop.go:187`).
- The F2 and F3 searches showed no remaining stale twin. `prober.go:38` and `internal/proc/doc.go:38-39` still hold.

Tool calls (no throwaway repository created):
- Repo-wide grep for namespace-pid and leftover-entry prose: my context held only the files the findings named.
- Grep of the holder interfaces, "ruled out" consumers and `internal/proc/doc.go` lines 30-45: I had not read those files.
- Grep of the change description, the two namespace tests and `stepstop.go`'s `SessionHolder` use: none of these was in context.
- `cat _lym/landing/summary.md`: the grep showed only matching lines, and judging an omission needs the whole file.
