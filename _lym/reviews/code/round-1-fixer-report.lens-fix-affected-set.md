```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens over F1–F3, rerunning each finding's search.

Findings left unchecked: none.

no findings

What the searches covered:
- **F1:** the only unthrottled `Warn` for a failed refusal post was the one in `tellRefusal`, and it is now throttled. `internal/orchcli/notify.go` has no `Warn` on that path.
- **F2:** the one listing test and the summary's Tests section both describe two listings and one stamped line. I found no other test of the listing refusal.
- **F3:** the "every tick" claim about the listing is gone from both places in `_lym/landing/summary.md`, and the twin in `internal/beamcli/doc.go` is corrected. The remaining "tick-by-tick read adds no repeat mails" does not claim that every tick lists.

Outside the change set, not findings:
- `notifyPrime` (`internal/orchcli/notify.go:268`) still logs at `Info` on every call while no orch strand is recorded. This predates the fix and the fix does not worsen it.
- `internal/dobbyengine/doc.go:51` says "Each tick lists the runs", although only scheduling ticks do. The fix does not touch it.

Tool calls:
1. Grepped for tick-frequency wording across Go, docs and the landing summary; my context held no repo-wide search for it.
2. Grepped for refusal and stamp sites and callers; my context showed only the `beamcli` subset.
3. Read the `Notify*` functions in `internal/orchcli/notify.go`, the callee of `post`; it was not in context.
4. Read spans of `internal/dobbyengine/doc.go` and located the `Notify*` definitions, because call 1's output was filtered and call 3's was truncated.
5. Read `notifyPrime` and grepped for log calls in `notify.go` and `orchroute`; call 3's truncation cut them.
