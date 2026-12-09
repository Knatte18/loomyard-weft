```yaml
lens: fix-consistency
outcome: reported
```

No findings.

I searched the remaining text for fast-forward claims about the merge-in landing and found none. The searches covered `internal/beamcli` (including tests), `_lym/landing`, `docs`, `contracts`, and every "behind its parent" mention outside `_lym/reviews` and `docs/research`. Those mentions (`contracts/orchrole/role-beams.md:81`, `internal/beamcli/doc.go:128`, `internal/beamcli/doc.go:192`, `internal/beamcli/cli.go:98`, `internal/beamcli/pr.go:238`, `internal/beamcli/mergeparent.go:29`) say nothing of a fast-forward at landing. The `docs/` fast-forward hits concern unrelated pull and adopt logic.

Throwaway repositories created: none.

Tool calls:
1. `grep` for fast-forward variants over `internal/beamcli`, `docs`, `_lym/landing` and the beamcli tests. My context held only the five edited spots, not their twins elsewhere.
2. `grep` for "behind its parent" over the whole tree, to find sibling claims worded differently. My context did not show them.
