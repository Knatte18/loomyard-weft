```yaml
lens: fix-proposal
outcome: reported
```

No findings for the fix itself. One stale line remains in a file the fix touched.

Task: challenge the proposals the fixer carried out for F1 (the only finding, fixed as proposed).

- **LOW** — `internal/gatecli/doc.go:274`: "A landing gate a `--diff` call, a `gate.tiers.<tier>.diff_only` tier or a low-risk change narrows is not one of them."
  - The F1 fix removed `gateslot.DiffCall` and every `--diff` call from the landing path, so no landing gate is narrowed by a `--diff` call any more.
  - The sentence counts it among the narrowings that lack the gate-whole cover. It is stale and a reader would notice. The fix reworded line 245's equivalent sentence to name `--tier0-base` alone, but missed this twin.
  - Evidence: grep for `--diff` near "landing" finds this as the only remaining mention. Lines 261 and 264 describe the `--diff` flag's own behaviour and still hold, since the flag stays.
  - Suggested change: name `--tier0-base` there, as line 245 now does.

I also searched `internal`, `cmd`, `pattern`, `docs` and `contracts` for `DiffCall`, `PassesOnTree`, "brought no parent commits", "another verify" and "another call's pass". The only hits are `finalize.go:1156` and `finalize_preverify.go:190,196`. They describe the pre-verify skip, which `fz.mergedUpToDate` still drives and which F1 says to keep, so they stay correct.

Tool calls (2 of 6):
1. `grep` over `internal`, `cmd`, `pattern`, `docs` and `contracts` for stale references to the removed path. My context held only the edited files, not the rest of the repository.
2. `Read` of `internal/gatecli/doc.go` lines 255–280, for the context around line 274. The fixer's earlier grep had shown only matching lines.

No throwaway repositories created.
