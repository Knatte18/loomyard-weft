```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F1–F3 fixes cover every stale "drains for another slot count" site, not only the ones the review named.

**Finding (LOW), consistency, unfixed twin of F1/F2.**
- Changed text: none. The site the fix missed is `internal/farmserve/scheduler.go:79`.
- Summary: `drainRefusal` still says the server drains "since a farm server of another handshake version or slot count starts". That is the old exact-match rule F1 and F2 corrected elsewhere.
- Evidence: `internal/farmserve/handoff.go:170` says a handoff joins "when the handoff names no slot count or no more slots than the server offers". `farmserve/doc.go:32` says the server drains only for a handshake mismatch or "more slots than the server offers". A run refused while draining after a smaller-count start can't happen, but the text is a user-facing refusal and should read "or of more slots".
- Caveat: the review did not name this site, and a test may assert the string. I did not check that.

**Checked, no gap:**
- F1/F2: after the fix, `farmwire/doc.go:114`, `farmserve/serve.go:316`, `handoff.go:3` and `farmserve/doc.go:32` agree.
- F3: no other place says `gate.farm.slots` or the slots key sets what the farm offers.
  - `farmwire/pairing.go:33` and `cmd/lymfarm/main.go:46` describe the `-slots` flag of the server's own start, which is accurate.
  - `gatecli/pair.go:284` is the `pair` line, which the review accepted.
  - `docs/gate-farm.md:190-199` already states the new rule.
- F4: I did not search it, since it is a single line and not a set.

Tool calls:
1. grep across `*.go` and `*.md` for the stale drain and "offers" phrasings. I needed it because my context held only the sites the review named.
2. Read `scheduler.go:72-83`, to see the context of the stale `drainRefusal` hit.
