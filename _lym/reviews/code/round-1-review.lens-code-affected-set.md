```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, find what calls, reads, asserts or documents it, and report every member the diff leaves wrong.

**Affected set per change**
- `HostGit.Wrap` became `HostGit.Runner`. The only caller, `webstercli/reset.go:141`, is updated. Covered.
- `websterengine.NewWrappedGit` now takes a `*gitexec.Runner`. Its only caller is `webstercli/reset.go:141`. The `gitwrap.go` header still says "started through a wrapper", which is still roughly true. Covered.
- `gitrepo.Repo.wrap` became `wrapped`, and `NewThroughRunner` was added. `NewConfined` still has its integration-test caller (`gitrepo/ownbranch_integration_test.go:51`), and `gitrepo/doc.go:105` is updated. The new field's comment at `gitrepo.go:68-69` is now inaccurate (F3).
- `tenting.ForHostGit` now reads env.keep, and `Confinement.KeptEnv` is new. Readers are `fabricengine/hostgit.go:186` and the `tenting.go` package doc. The header and type doc of `grantssections.go` were not updated (F4). `TestForHostGit` does not assert the read; that question belongs to the test-economy lens.
- `openHostGitAt` now starts the runner in place of the check start. It is reached by `OpenHostGit` (`hostmerge.go:121`, `webstercli/reset.go:134`), by `OpenHostRecordsGit` and by `OpenHostGitFor` (`strandbroker/handler.go:171-175`). `PATTERN-tent-git-writes` "Host execution" requires that a missing or unapproved policy refuses naming the copy and `lym tenter approve`. The new code breaks that rule when freeze is active (F1).
- `CheckHostGit` still uses `checkHostGitStart`. It is a pre-launch check, not a host step. Unchanged and correct.
- The `fabricengine/doc.go` and `hostgitrequest.go` comments were checked against `openHostGitAt`. Consistent, apart from the refusal under freeze (F1).
- The `gitexec/doc.go` Runner paragraph overstates what the environment filter guarantees (F2).
- Under `PATTERN-lym-files`, the spool files sit in the host stage dir, which the "bar host stage dirs in lym-host" exception covers. Under `PATTERN-tent-git-writes`, the host opens spool files without following links (`fsx.OpenBelow`). `PATTERN-child-processes` holds: the runner logs through `logger` and is waited on in `Close`/`endedShell`. No declared PATTERN changes exist to check.
- Commit messages carry no `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailers. Commit bad4b2fc0 states why it departs from the decision record's "PID 2" (tenter's init is multithreaded, so the runner is never PID 2). That reason is consistent with how tenter v0.10.0's `runProgramAsInit` forks the program.

**Findings**

**F1 — BLOCKING, design**
- Location: `internal/fabricengine/hostgit.go:143-144`, together with `internal/gitexec/runner.go` `endedShell` (the `r.frozen && exitCode == freezeRefusedStatus` case).
- Summary: for every kind but a stage or a commit, a missing or unapproved host git policy no longer gets the policy refusal that `PATTERN-tent-git-writes` requires whenever freeze is active.
- How it happens:
  - tenter's refusal status is `refusedStatus = 125` (`tenting/tenting.go:165`), the same value as `freezeRefusedStatus = 125` (`gitexec/freeze.go:28`).
  - Under the freeze verb, `endedShell` therefore returns `*FreezeRefusedError` with `Args` nil.
  - `asRefusal` maps only a `*GitError` with exit code 125. The open fails with "git : not run, `lym tenter freeze` refused it", not `tenting.HostGitRefusal`.
  - Before the diff, the open's check start was `CheckLine`, which does not run under freeze. A refused policy there mapped to `HostGitRefusal` through `checkHostGitStartUnder`.
- Evidence: `pattern/PATTERN-tent-git-writes.md:105`, `hostgit.go:367-374`, `freeze.go:103-118`.
- Tests miss it because under `go test` the lym binary is the test binary, so the git runs without the freeze verb.

**F2 — LOW, consistency**
- Location: `internal/gitexec/doc.go`, the added line "Each git gets only the extra variables a start of the wrapper would pass on."
- Summary: this holds only when `NewRunner` is given a non-nil `keptEnv`. With nil, every entry passes (`runner.go` `NewRunner` doc: "nil passes on every entry").

**F3 — LOW, consistency**
- Location: `internal/gitrepo/gitrepo.go:68-69`, which says the field "takes gitexec.RunWrapped's arguments and keeps its contract".
- Summary: `NewThroughRunner` sets it to `Runner.Run`, whose contract differs:
  - extraEnv is filtered through keptEnv;
  - every variable name must be a shell variable name;
  - a broken shell fails every later run.

  `runner.go` `Run` lists these as "differences" from RunWrapped's contract.

**F4 — LOW, consistency**
- Location: `internal/tenting/grantssections.go:1` and `:24`.
- Summary: the file header ("the sections of a grants file that an agent's start acts on") and the `grantsSections` doc ("what an agent's start reads") are stale. `ForHostGit` now reads env.keep from the host git policy, which is not an agent's start (`tenting/hostgit.go` ForHostGit, around lines 93-96).

**Tool calls**
1. grep across `internal`/`cmd`/`docs` for stale per-start wording: comments describing per-git tenter starts are not in the manifest.
2. grep of `pattern/`, `PATTERN.md` and `docs` for host git, RunWrapped and env.keep mentions: the rule documents were not read in the manifest.
3. grep of `PATTERN-tent-git-writes`, `PATTERN-lym-files`, `PATTERN-fabric-boundary`, `docs/overview.md` and the commit trailers: to find the rule lines that touch host git confinement.
4. Read of `pattern/PATTERN-tent-git-writes.md:93-124`: the Host execution rule text was not in context.
5. grep for callers and docs of `NewWrappedGit`, `KeptEnv`, `NewThroughRunner` and `NewRunner`: the complete caller set was not in context.
6. Read of `internal/tenting/grantssections.go`: only the diff hunk of the changed file was in context.

No throwaway repositories created.
