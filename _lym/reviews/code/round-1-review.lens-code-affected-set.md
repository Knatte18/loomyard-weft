```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: everything outside the diff's own lines that its changes force. I found nothing that blocks the change; there is one LOW finding below.

**Per change, the set I found:**

1. **`splitShellSegments` no longer splits a here-document body into segments unless the opening line may run shell code** (`shellwords.go:398-425`). It now also tracks `((` for arithmetic shifts.
   - **Callers:** the only reader in `burlerengine` is `runsMutatingGit` (`cluster.go:246`). Its `cd` directory, variable and created-repository tracking all run in that one loop.
     - A data body's `cd`, `NAME=value` or `git init` no longer moves the directory, sets a variable or records a repository. That matches the shell, since such a body runs nothing, so it is covered.
   - **Separate parser:** `internal/shuttleengine/bashlookup` has its own `splitShellSegments` and is not affected.
   - **Assignment persistence:** `compound = true` is kept when a here-document opens, so every statement that assignments stop persisting at a here-document is still true:
     - `shellwords.go:37`
     - `cluster.go:169`
     - `doc.go:301`
     - `contracts/stencils/burler/burler-fix-self-check.md:63-65`
     - `contracts/stencils/burler/burler-cluster-fan.md:23`

     All covered.
   - **Existing test "assignment in a here-document body"** (`cluster_test.go:936`): it still passes, but for a different reason.
     - Before, the body's `d=/tmp/r` segment made the audit forget `d`, so `$d` stayed unexpanded and the call was counted.
     - Now the body is skipped. `d=/srv/target` persists because it stands before the here-document, and the call is counted for writing outside the fork's repositories.
     - The test still holds what its name says, so it is covered. No test drives an assignment inside a body that is run (for example `bash <<E\nd=/tmp/r\nE`), so the `compound` line's effect on that path is unpinned. This is the LOW finding below.
2. **New `shellCodeRunners`, `hereDocument`, `mayRunShellCode`, `endOfHereDocumentBodies`**: they are package-private and only `splitShellSegments` uses them. Nothing else to update; covered.
3. **Doc prose:** `cluster.go:152`, `doc.go:288-290` and `shellwords.go:278-280` state the new rule. No other doc describes the fork audit's handling of bodies:
   - `docs/overview.md` and the stencils don't mention it.
   - `docs/research` mentions heredocs only in the context of the edit guard.

   Covered.
4. **Repository rules:**
   - `PATTERN-file-length`: `shellwords.go` is 565 lines, so it passes.
   - `PATTERN-shell-guard-table` and `PATTERN-sole-parsers` don't apply: the audit reads finished transcripts and guards nothing, and shell text is not a listed on-disk format.
   - The directive declares no PATTERN changes, so there is nothing to check under "Declared PATTERN changes landed".
   - No stencil changed, so "Stencil wording" doesn't apply.
5. **Commit message** (`da1e773`): the `Root-Cause:` trailer names the defect where it starts (the splitter turned body lines into segments). There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed because no test was loosened. Covered.

**Findings:**

- **LOW, consistency** — `internal/burlerengine/shellwords.go:398`. The comment "A shell that runs a here-document's body is another shell, so nothing the body assigns is kept" is wrong when a body is run in the same shell, as with `eval`/`source` (for example `source /dev/stdin <<E`). The code is still safe: `compound` makes later assignments stop persisting, and `runsUnseenShellCode` clears the variables. No test pins how an assignment in a run body is handled.
  - Evidence: `shellwords.go:398-401` and `shellwords.go:153-159`.
  - This overlaps the prose and correctness lenses; it's reported here because the comment is the one statement in the diff about what the kept `compound` line does to variable tracking.

**Tool calls:**
1. A grep for "here-document" and "heredoc" across `burlerengine`, the stencils, the specs, the docs and the pattern files, to find docs that describe how bodies are read. My context lacked a repository-wide search.
2. A grep for files that name the fork audit (`gitcheck-`, git-mutating, `mutatingGitCommands`), to find stencils and other callers outside the package.
3. A grep of the two burler stencils, `forkaudit.go` and the other `burlerengine` tests for here-document wording.
4. A grep of `pattern/PATTERN-sole-parsers.md` and `internal/shellguard`, to settle whether the shell-guard or sole-parser rules apply. My context had their PATTERN.md one-liners but not the background files.

I created no throwaway repositories.
