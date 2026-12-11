```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I traced what reads, calls or asserts it, to find anything the diff leaves wrong.

**Per change, the affected set and whether it is covered:**

- **`fixedOverrides` gains three keys** (`internal/gitexec/confine.go:24`):
  - The `confinedArgs` doc comment is updated (covered).
  - The Repository config section of `internal/gitexec/doc.go` is updated (covered).
  - The Repository programs rule and its bullet in `pattern/PATTERN-gitrepo-client-boundary.md` are updated (covered).
  - The `PATTERN.md:31` index line for `PATTERN-gitrepo-client-boundary` is not updated (finding 2).
  - Other files that mention fsmonitor (`gitkit`, `hubforge`, `docs/benchmarks`, `docs/research`) are about the hermetic test git config, not `gitexec`'s overrides (no change needed).
  - Behaviour seen through `gitexec`: `gitrepo`'s staged-change checks that run `diff --cached --quiet` are now blind to a staged gitlink change (finding 1).
  - Clean-tree checks through `status --porcelain` (`verifytree/verify.go:358`, `websterengine/gitwrap.go:249`, `gitrepo/treestream.go:91` reached from `gatecli/farmattempt.go:126`) no longer see a modified submodule. The change description says so (acknowledged).
- **`safe.bareRepository=explicit` refuses implicit bare repositories:**
  - The production bare call site `fabricengine/seedlocalbares.go` uses `NewBare` (covered).
  - Calls whose cwd is a common dir (`replay.go:362`, `destroy.go:2505`, `snapshotuncommitted.go:263`) are not affected. git 2.53 accepts a cwd of `.git` and of `.git/worktrees/x`, which the parent's scratch probe confirmed.
  - Clone, fetch, push and `ls-remote` against a local bare repository still work, as the probe showed (covered).
  - `housekeeping.go` stores are checkouts (code worktree and records store), not bare (unaffected).
  - Test fixtures reading bare repositories through `gitexec` or `gitrepo` are updated in `battencli`, `boardengine`, `fabricengine`, `gitrepo`, `loomcli` and `pairteardown`. Any other failing test is the gate's to report.
- **New `gitrepo.NewBare`:**
  - The `gitrepo` package doc is updated (covered).
  - The raw-git guard's token list in `cmd/lym/rawgitmutation_test.go` is extended (covered).
  - No other test guard holds the `"gitrepo.New("` token (covered).
- **Commit messages:** they match the diff and do not overstate the narrowing. No `Pattern-Departure:` trailer is present, and no declared PATTERN changes are listed for this round (nothing to check).

**Findings:**

1. **MEDIUM, design.** Location: `internal/gitrepo/gitrepo.go:296-310` (also `:175`, `:225-231`, `internal/gitrepo/merge.go:101`, `internal/gitrepo/reset.go:111`).
   - Summary: once `-c diff.ignoreSubmodules=all` is set, `git diff --cached --quiet` exits 0 when the only staged change is a gitlink bump. So `StageAllAndCommit` reports nothing committed and leaves the gitlink staged; `Commit(files)` skips the commit. `CommitEmpty` ignores its own "returns ErrIndexNotEmpty when the index is dirty" contract and puts the staged gitlink into its "empty" commit. Merge's staged-change detection and the reset check misread such an index too.
   - Evidence: the parent's scratch probe in `.scratch/bareprobe/work`:
     - with a staged `M  sub`, `-c diff.ignoreSubmodules=all diff --cached --quiet` gives rc=0, against rc=1 without it;
     - `commit` still records the gitlink.
   - Fix: pass `--ignore-submodules=none` on these index-versus-HEAD checks. The command-line flag beats `-c`, and a cached comparison of gitlink SHAs does not enter the submodule's work tree.
2. **LOW, consistency.** Location: `PATTERN.md:31`.
   - Summary: the background rule of `PATTERN-gitrepo-client-boundary` now says git takes a bare repository only when the call names it with `--git-dir`, and stays out of submodules. The index line still summarises only "git runs only lym's hooks, with program-running keys overridden".
   - Evidence: `PATTERN.md:31` and `pattern/PATTERN-gitrepo-client-boundary.md:68` in the diff.

Throwaway repositories created: none. The `.scratch/bareprobe` directory was the parent's, from before the fork.

Tool calls:
1. Ran one grep for fsmonitor mentions in docs and code, other guards holding the `"gitrepo.New("` token, the `PATTERN.md` index line, and the doc comments of `gitrepo`'s commit helpers. My context had not searched for any of these.
