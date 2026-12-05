```yaml
lens: fix-consistency
outcome: reported
```

No findings.

Every sibling of the changed text agrees with it:
- **Drain wording:** the doc comments in `farmwire/messages.go`, `farmwire/doc.go`, `farmserve/handoff.go`, `farmserve/doc.go`, `farmserve/serve.go` and `gatecli/farmdoc.go` already name "version or slot count". The start's notice in `handoff.go:86` does too.
- **Updated text:** `drainRefusal`, the `cmd/lymfarm/main.go` doc and the `docs/gate-farm.md` slot-count and local re-run text agree with `answerHandoff`'s slot-count drain.
- **Remaining stale-text search:** a search for "keeps its count" or "next start" turned up nothing relevant.

Throwaway repositories created: none.

Tool calls:
1. `grep` for "handshake version" drain wording across the Go and doc files, to find twins of the changed text; my context held only the changed files.
2. `grep` over the listener, gatecli and handoff packages plus `docs` and the README, to cover twins outside the changed files.
3. `Read` of `internal/farmserve/handoff.go` lines 80–94, because the fixer never read that file.
4. `Read` of `internal/farmserve/handoff.go` lines 168–187, for the same reason.
