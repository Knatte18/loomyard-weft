```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

I reran the search for every site that sets the core limit or starts a runner. The fix covers all of them.

- **`LimitCoreDumps` callers:** there are two, `internal/farmserve/namespace_linux.go:221` (passes `opts.StandIns`) and `cmd/lymfarm/main.go:128` (passes `opts.NonRoot`, set once the test-root branch has run). The `!linux` stub in `namespace_other.go:19` takes the same `bool` signature.
- **Runner starts in tests:** the only direct start is `runner_integration_linux_test.go:69`, and it now passes `NonRootRunnerFlag`. The server-driven runner tests (run session, namespace, RAM root) start runners through the server's launch path, which already adds the flag in non-root mode (`launch.go:118`).
- **Stale text:** a search of `.go` and `.md` files outside `.lym` for "keeps 0" and "already 0" found none left. `doc.go` and `summary.md` carry the new wording.

Calls made:
1. `grep` for `LimitCoreDumps(`, `RunnerMode` and `-stand-ins` across the repository. The first run was too broad and its output was truncated.
2. `grep -l` for "already 0", "keeps 0", "hard limit" and `LimitCoreDumps` across `.md` and `.go` files. I wanted every doc that might still state the old fallback.
3. A narrowed `grep` for `LimitCoreDumps(` and `RunnerMode` in `internal/farmserve`, `cmd/lymfarm` and `internal/gatecli`. I wanted the exact call and start sites.
