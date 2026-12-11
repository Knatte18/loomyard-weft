```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer carried out as proposed (F4, F5, F7, and the parts of F2 it kept).

no findings

- **F4** (early return for an empty or lone `exit` line): neither line starts a program, so skipping the check and the wrap opens no escape. A config that does not load still errors first, which agrees with the `RevivalWrap` doc.
- **F5** (marker assertions on the `Resume` and `--if-absent` relaunch paths): both failed in tier 2 with the replay path broken. The temporary rewrite on the shared engine is cleared by `t.Cleanup`. The three callers' wiring stays unpinned, which the finding's own `fix` did not ask to cover.
- **F7**: a punctuation change only.
- **F2, kept part** (filter applied to the unwrapped line): `inner + tail` keeps the argument's quoting intact for the `--remote-control` regex. A stored line `Unwrap` cannot read is still wrapped whole, so it stays confined.

No further tool calls, and no throwaway repository was created.
