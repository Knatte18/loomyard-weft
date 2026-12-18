```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F3, F6, F7 and F9 change sets for sibling sites the fixer left unchanged.

**Sets I left unchecked:** none. I ran one search per finding set. I did not re-run the F1/F2 call-site set or the F5 set.

**Findings**

1. **LOW** — `internal/loomcli/circling.go:65` (`circlingWayInScope`), a twin of the F3 `--in-scope` help text. The refusal way-forward still says "read the brief's decision findings and name only their ids". `RecordInScopeContinue` now also takes a design finding the fixer handed over. The F9 fake expects the substring "name only their ids", which this constant supplies. "Decision findings" is wording a reader would notice. Suggested change: "read the brief's findings the parent rules on and name only their ids".

2. **LOW** — `internal/shedadapters/roundcontext.go:137`, in the `BuildRoundContext` doc. It says "the parent holds its decision-class findings" and still has no mention of handed findings. The new sentence follows on line 138, so the doc is complete but reads as two statements of one rule. This is only a nit.

No other stale site turned up:
- `docs/overview.md:1714`, `internal/loomcli/decisioncmd.go:71`, `bouncerdecision.go:420` and `bouncer.go:1780` say "a finding the record already asks for" without a class, so they are not wrong.
- No old `decision-class findings are` wording is left in non-test code.
- The recipe and spec twins of F7 all carry the new wording. These are darn, sampler, arras, motif (both keys) and hardener (both keys), plus the spec.

**Tool calls**
1. A grep for `--in-scope` beside "decision" in `.go`, `.md` and `.yaml` files. I ran it to rerun F3's set across the repo; my context only held the sites the review named.
2. A grep for `decision-class` with route, escalate, held or parent. I ran it to rerun F6 and F7's doc set.
3. A grep for the old refusal wording and `ErrInScopeFinding`. I ran it to rerun F9's set.
4. A read of `circling.go:65`, `decisioncmd.go:68-72` and `burlerfix.go:1-4`. The earlier greps showed only truncated lines for them.

No throwaway repositories were created.
