# Card 2 — gitexec-real-git

**Create:**
- `plan:internal/gitexec#RealGit` -> `func RealGit() (string, error)`
- `plan:internal/gitexec_test#TestRealGit_SkipsEveryShimDirectory` -> `func TestRealGit_SkipsEveryShimDirectory(t *testing.T)`
- `plan:internal/gitexec_test#TestRun_NeverStartsAShimDirectorysGit` -> `func TestRun_NeverStartsAShimDirectorysGit(t *testing.T)`

**Edit:**
- `internal/gitexec#probeGitVersion`
- `internal/gitexec#listConfig`
- `internal/gitexec#configuredURL`
- `internal/gitexec#runAttempt`
- `internal/gitexec/doc.go`

**Uses:**
- `plan:internal/tenting#GitShimRoot`
- `plan:internal/tenting#IsGitShimDir`
- `plan:internal/tenting#GitShimScriptHeader`

**After:**
- `1-git-shim-paths`

**Intent:**
D2: the one real-git resolver, which `gitexec`'s spawns and the shim (card 8) share, so no git lym starts inside a tent reaches the shim.

`RealGit`, in a new file `internal/gitexec/realgit.go`, answers the first `git` on PATH that is no shim:
it walks `filepath.SplitList(os.Getenv("PATH"))` in order, skips an entry that is not absolute, an empty one included, since `filepath.Join(".", "git")` is the bare name `git`, which `exec.LookPath` searches the whole PATH for, and every entry `tenting.IsGitShimDir` reports against `tenting.GitShimRoot()`, whichever binary keys it,
and answers `exec.LookPath(filepath.Join(entry, "git"))` for the first entry where that finds an executable file.
It reads PATH on every call, since a test or a session may change it; the walk is a few stats and short reads.
With none found it answers an error naming the PATH it read and the shim root, way forward: put a directory holding git on PATH.
A state directory that does not resolve gives an empty root, and a shim is then skipped by its script's header alone, as it is under a root the caller's environment moved;
outside every tent PATH holds no shim, so on a PATH of absolute entries git resolves as `exec.LookPath("git")` does.
A lym that an agent builds or runs with `go run` inside the session skips the session's shim the same way (D2).

Every git the package starts itself, one that a wrapper program starts excepted, resolves through `RealGit`:
`probeGitVersion` (the `--version` probe), `listConfig` (the config listing), `configuredURL` (the `remote get-url` read) and `runAttempt` (every run of git's own argument list).
`runAttempt` calls `RealGit` and passes the resolved path to `gitCommandLine` as the program, where `tent-git-host-runs` has it pass `"git"`.
`gitCommandLine` itself is unchanged: unfrozen it answers the program it was given, and frozen it runs `lym tenter freeze -- <program> <args>`, so the frozen git is the same binary.
A wrapped run passes `gitCommandLine` its wrapper as the program, so the wrapper and its freeze line stay as they are;
inside the wrapper git resolves from the host process's PATH, which holds no shim directory.
A resolver error fails the spawn before it starts, as a failed lym-binary lookup does today.
Outside a tent no PATH holds a shim directory (D1 puts it only in a tented session's environment), so every spawn there starts the git it starts today.
Raw git spawns outside `gitexec`, such as test kits, are untouched: they run reads or run outside every tent (D2).

`doc.go`'s Tented starts section rewrites "A process inside a tent runs git itself" to say a process inside a tent runs the real git itself, the first `git` on PATH that is no shim, which every unwrapped spawn of the package resolves through `RealGit`, so it never reaches the shim, and the Repository config section's sentence on the unconfined spawns names the same resolution (the decision record's Review criterion).

`TestRealGit_SkipsEveryShimDirectory`, tier0, in `gitexec_test`, sets `XDG_STATE_HOME`, an empty `LYM_STATE_HOME` and PATH with `t.Setenv`, so it does not run in parallel.
It writes executable files named `git` into temp directories, starts none of them, and asserts by row:
with binary A's shim directory first on PATH and a plain directory after it, `RealGit` answers the plain directory's `git`;
with binary B's shim directory, under the same root, first, the same;
with a symlink into the shim root first, the same;
with only shim directories on PATH, an error naming the shim root;
with a shim directory first on PATH, written under one state home with a `git` opening with `tenting.GitShimScriptHeader`, and `XDG_STATE_HOME` then set elsewhere, the plain directory's `git`;
with the same directory and `HOME` and `XDG_STATE_HOME` both empty, the same.
The `git` files of the rows before those two open without the header, so they hold the skip by the root.
It adds about 0.1 seconds to a tier0 run.

`TestRun_NeverStartsAShimDirectorysGit`, tier1, in `gitexec_test`, sets `XDG_STATE_HOME` and PATH with `t.Setenv`, so it does not run in parallel; it holds the spawn sites, which the resolver's rows do not reach.
A shim directory under the shim root holds a `git` that writes a marker file and exits 1, first on PATH before the real git's directory.
In a scratch repository whose `origin` is a local repository, it runs `gitexec.Run` of `status` (the main run, after the `--version` probe and the config listing) and of `ls-remote origin` (which reads origin's URL through `configuredURL`), asserts both succeed, and asserts the marker file was never written.
A spawn site left on the literal `git` starts the recorder and fails the row.
It adds nothing to a tier0 run.

**ImpactSummary:** Four spawn sites take their program from `RealGit`, which outside a tent answers the git `exec` found before; an unwrapped run's freeze line names that path in place of `git`, a wrapped run keeps its wrapper, and only doc text changes besides.

**Commit:** 2: Resolve the real git past every shim directory for every gitexec spawn
