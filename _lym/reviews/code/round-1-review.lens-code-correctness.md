```yaml
lens: code-correctness
outcome: reported
```

Task: check the correctness of the code this diff changes, reporting only.

**List: branch, case run, result**

- `docsLinkScan`, with the data-dir early return removed (`internal/lymcwd/docslink_test.go`):
  - A file at `docs/research/t/x/data/a.md` with a broken link was skipped before and is now extracted, resolved and reported. Correct.
  - A file with no links runs the loop zero times and `scanned` still counts it. Correct.
  - On the real tree no `data/` directory remains. My link sweep of `docs/research` found one unresolved target, in `docs/research/one-instruction-per-job.md` to `pattern/PATTERN-one-job-text.md`. That file is unchanged and was never exempt, so this diff does not cause it. I did not check whether the link sits in a fence. Correct.
- `docsLinkIsResearchData` and the `slices` import, both removed: no `slices.` use is left in the file, and `go vet` passes. Correct.
- Removed subtest of `TestEnforcement_MarkdownLinks`: it pinned only the removed branch, and the `writeTree` helper still has users. Correct.
- `allowedLinkCalls` with three entries removed: no Go file under `docs/research` calls `os.Symlink` or `os.Link`, so nothing newly breaks and no removed entry is still needed. Correct.
- `enforcementAllowlist` with five entries removed: no Go file under `docs/research` holds `os.Getwd` or `--show-toplevel`. Correct.
- `allowedNonHermetic` with one entry removed: its directory holds no test file any more. The kept `reed/typing-lag` package had no entry before either. Correct.
- `TestPlan_BodyFillsTheShippedStencil`: slugs `a b` and `ToolsDirRel` `tools/retro` render `tools/retro/retro.sh .scratch/retro a b`, which is the new expected text. `report_dir` is still a used marker, in section 4 of the template. Correct.
- Retro template, `retro.sh .scratch/retro <slugs>`:
  - The relative path is used from the caller's root, and the script never changes the main shell's directory. `mkdir -p` works through the `.scratch` link. Correct.
  - With no transcript, it exits 1 after writing `figures.md`, and the template covers a failed script. Correct.
- Retro template, `tokencount.sh -out .scratch/retro/tokencount.md <slugs>`:
  - The later `-out` overrides the launcher's own, and the path resolves at the repository root. Correct.
  - `os.Create` makes no parent directory, so this call needs `retro.sh` to have made it. `retro.sh` runs first and makes it before any per-run work. The old report-directory path had the same dependence, so this is no regression. Correct.

**Findings:** none.

I ran no tests. `go vet` passed for `internal/lymcwd`, `internal/fslink`, `internal/retroengine` and `cmd/lym`. I created no throwaway repository.

**Tool calls**

1. `go vet` on the changed packages, with greps of `docslink_test.go`, `tools/tokencount/main.go`, link and cwd calls under `docs/research`, and `scankit.go`. My context lacked the compile result, how `-out` opens its file, and the walk's skip rules.
2. A sweep for unresolved relative links under `docs/research`. My context lacked whether the widened scan meets broken links.
