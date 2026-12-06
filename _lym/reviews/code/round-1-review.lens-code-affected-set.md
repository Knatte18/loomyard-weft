```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**Per change, the affected set and whether it is covered**

- **`openGreen` signature (`root` → `startTree`).** Callers are `run.go:131`, `green_integration_test.go:48,56` and `farmroute_integration_linux_test.go:364`. Covered: all are updated.
- **`stillGreen` → `stillOnTree`, which drops the after-run clean check.**
  - The behaviour is stated in `gatecli/doc.go:515` and the bound at `:528`. Covered: both are updated in the diff.
  - `pattern/PATTERN-gate-slot.md:37` says a tier is skipped "only over a clean tree". Covered: that is still true, since the start is still judged clean. No PATTERN text claims a clean check at record time.
  - No other reference to `stillGreen` remains.
- **`PrebuildLym` signature (positional → `LymBuild`).**
  - Callers: `gatecli/tierrun.go:746`, `gatecli/copies.go:68` and `gaterun/attempt.go:107` (`prebuildLym`). Covered: all are updated.
  - `cmd/testtiming/prebuild.go:27` has its own unrelated `prebuildLym`. Not affected.
- **Store gains `source-<16hex>` index entries.**
  - `pruneStore` treats them as ordinary entries, pruned by mtime. Covered.
  - The farm's trim (`farmserve/trim.go:130`, `fileItems` over the prebuilt dir) counts them as small file items. Covered.
  - `gaterun/doc.go` is updated. Covered.
  - `gateslot/pool.go:139-140` (the `PrebuiltDir` doc) and `lymdirs/dirs.go:401` (`FarmPrebuiltDirName` doc) still describe the store only as keyed by content. Not updated, though still literally true: NIT, below.
- **Farm `attempt.Stamp` (`farmserve/runner.go:207`).** The `Attempt` struct gains `Stamp` (`attempt.go:47`). Covered. The farm's `Identity()` still runs its own `git status`, which bears on the outcome text below.
- **Detached runner hands the front's `tree.json` to the call.**
  - Writers of `tree.json` are `detachfront.go:824` (`writeNewRun`) and `detachfixer.go:252,329` (`rewriteTreeIdentity` before the fixer re-run). `runRequest` reads the file afresh on each call, so the re-run gets the fixer's identity. Covered.
  - The runner paragraph of the `gatecli` doc (`doc.go` around 856) says the runner runs "as a `--wait` call does". Still accurate.
- **Research report preamble and index entry.** Both are updated in the same change, as PATTERN-research-preamble requires; status stays `open` and the outcome opens with "open". Covered in form; the wording is a finding below.
- **Declared PATTERN changes.** None are declared and none are landed. No finding.
- **Commit messages and departures.** There are no `Pattern-Departure:` trailers, and none is needed for the changes traced. No finding from this rubric item.

**Findings**

1. **MEDIUM, consistency.** Location: `docs/research/README.md:453` and `docs/research/speed/test-time-remeasure-2026-12-06/report.md:9`. The outcome says "a call reads `git status` once". A farm-routed call still runs a second one through `worktreeTree.Identity()` → `gitrepo.HasUncommittedChanges` (`status --porcelain`), on top of `readStartTree`'s `DirtyPaths`. The statement is untrue for farm calls. The same claim appears in the change description ("A call reads `git status` once") and in commit `efde5c1cc`. Evidence: `internal/gatecli/farmattempt.go:112-122`, `farmattempt.go:485`, `internal/gitrepo/treestream.go:90-91`.
2. **NIT, consistency.** Location: `internal/gateslot/pool.go:139-140`, plus `internal/lymdirs/dirs.go:401`. The docs of both prebuilt stores describe them only as keyed by the binary's content. They now also hold `source-` index entries that hand back a build without running `go build`, so the docs are incomplete. Evidence: `pool.go:140` ("keeps its build there under a name derived from the binary's content"), `dirs.go:401` ("keeps prebuilt `lym` binaries by content hash").

**Tool calls**
1. Grepped for `stillGreen`/`openGreen` callers and for docs describing the store or `PrebuildLym`: the context lacked a repository-wide search for them.
2. Read the `gateslot` `PrebuiltDir` doc, the farmserve doc's prebuilt mentions, and the green-record mentions in `pattern/` and `docs/`: they were not in the context.
3. Read the green-record text of `PATTERN-gate-slot.md` and the farm trim's `cacheItems`, to check whether the record-time clean rule or the trim of the farm store is affected.

I created no throwaway repositories.
