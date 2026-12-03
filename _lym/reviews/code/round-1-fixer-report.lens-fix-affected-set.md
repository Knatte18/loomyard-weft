```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: I reran the finding searches for F1 (language-literal branches) and for the stale "Go directory" wording (F14–F17).

**Findings**

1. **LOW**, F1: `internal/farmserve/provision.go:358`, `if name == farmwire.LanguageGo {` in `machine.state`.
   - This is a branch on a language literal outside the language tables, the pattern F1 targets.
   - The review did not name it, and the fix left it.
   - It fills the frozen `GoVersions` Hello field, so it may be a legitimate Go-only wire legacy. A new language would not need to touch it.
   - If F1 is read strictly, this branch is the one place left outside a table.

**Checked, no gap**
- F1, other literals: the only other `farmwire.Language*` uses outside tests are the two language tables, the `Toolchain.Language` values built in `language.go`, and the test kit's default.
- F1, scoper: `gateslot.ScoperDotnet` also appears in `gatecli/run.go:279`, `scope.go:240` and `253`, and `tiers.go:223`. These are scoper behaviour for local runs, not farm-language choice, and the review did not name them.
- F14–F17: my grep for `Go directory`, `-go-dir`, `go command's`, `resends modules`, `<dir>/go` and `left in the Go` over the Go and markdown files in `internal`, `cmd` and `docs` finds no stale farm wording.
  - The remaining hits are in unrelated code (`buildcache`, `planparser`, `testcover`) and in research reports.

**Left unchecked**
- F2: callers of `CallerToolchain` and `runToolchain`. The vet and test gates passed, so they compile.
- F3, F10 and F11: no set premise.
- F12, F13, F6 and F7: I did not rerun their searches.

**Tool calls**
1. A grep for language literals and `ScoperDotnet` in non-test Go files, to rerun F1's search.
2. A grep for stale Go-directory and modules wording across Go and markdown files, to rerun the F14–F17 searches.

I created no throwaway repositories.
