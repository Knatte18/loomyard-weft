```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the F1 fix (kept directory added to `runStateExemptRels`, plus the kept file in the existing exempt test).

No findings.

- `runStateExemptRels` gained one more anchor-relative pathspec, `shedrun.KeptDirRel()`, which has the same form as `shedrun.UsageDirRel()`. Its only caller is `fabricengine.Clean(l, runStateExemptRels()...)` at `internal/preflight/preflight.go:90`. `Clean` passes the list to `exemptPathspec` under `l.AnchorRel`, and the signature is unchanged, so the caller still holds.
- Concrete input: `KeepLandingReport(shedrun.KeptDir(l), "row", 1, "fixer", ...)` writes `_lym/kept/<KeptLandingFixerDirName>/row-e1-fixer-1.md`. That path sits under `KeptDirRel()`, so the exempt pathspec covers it.
- In the test, the kept write is checked, and the fixer already ran the red-check. With the line removed, `TestCheckResolved_LymOwnStateIsExempt` failed for both anchors. With the line restored it passed, and the final diff showed only the intended change.
- The unscoped `fabricengine.Clean(l)` assertion still sees the kept file as dirty, so the pass cannot come from a gitignore.
- The later assertion still holds: `_lym/plan/plan.md` lies outside the kept directory, so the check still refuses it.

Calls made: none beyond the context.
