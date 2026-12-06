```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: rerun the set searches behind F2, F3 and F6 and check the fix covers every site.

**Findings**

- LOW: the F6 fix missed `internal/gateslot/doc.go:106`.
  - Changed text: `PrebuiltDir` in `internal/gateslot/pool.go:140` and `FarmPrebuiltDirName` in `internal/lymdirs/dirs.go:401` now name the source index entries.
  - The package doc at `internal/gateslot/doc.go:106` still describes the hub's store only as "a name derived from the binary's content".
  - It is the same description of the same hub store, and it now omits the index entries that the `PrebuiltDir` doc names.
  - The search was `grep -rn -i "by content hash|content-addressed|derived from the binary's content|prebuilt.*content"` over `internal` and `docs`.

**Checked, no gap**

- F2: every `.Stamp` reference left in Go code is `LymBuild.Stamp` (`prebuild.go:139`, `sourcekey.go:72`) or the `prebuild_integration_test.go:82` test field. No `Attempt.Stamp` use remains.
- F3: the only repository hits for the "reads `git status` once" claim are `docs/research/README.md:453` and `report.md:9`, and both are reworded. No other doc or Go file carries it. `_lym/landing/summary.md` sits outside this grep's scope, and the fixer edited it directly.
- F6's remaining hits are not stale in a way the finding covers:
  - `prebuild.go:4` already says the store indexes by source.
  - `septim-farm-study.md:151` and `gate-fixed-cost-2026-11-27/report.md:127` are dated study records.

**Unchecked:** F1, F4 and F5 are not set-premise findings, so I ran no search for them.

**Throwaway repositories:** none created.

**Tool calls (3)**
1. `grep` for `.Stamp` references in Go code, to confirm no `Attempt.Stamp` use remains; my context shows only the edits.
2. `grep` for the `git status` once and farm stamp claims across md and go, to confirm no other site carries the claim.
3. `grep` for the content-hash store descriptions, to find the other places that describe the prebuilt stores.
