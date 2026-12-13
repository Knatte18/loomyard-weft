# Card 2 — gitexec-real-git

**Create:**
- `plan:internal/gitexec#RealGit` -> `func RealGit() (string, error)`
- `plan:internal/gitexec_test#TestRealGit_SkipsEveryShimDirectory` -> `func TestRealGit_SkipsEveryShimDirectory(t *testing.T)`
- `plan:internal/gitexec_test#TestRun_NeverStartsAShimDirectorysGit` -> `func TestRun_NeverStartsAShimDirectorysGit(t *testing.T)`

**Edit:**
- `internal/gitexec#probeGitVersion`
- `internal/gitexec#listConfig`
- `internal/gitexec#configuredURL`
- `internal/gitexec#gitCommandLine`
- `internal/gitexec/doc.go`

**Uses:**
- `plan:internal/tenting#GitShimRoot`
- `plan:internal/tenting#UnderGitShimRoot`

**After:**
- `1-git-shim-paths`

**Intent:**
D2: the one real-git resolver, which `gitexec`'s spawns and the shim (card 7) share, so no git lym starts inside a tent reaches the shim.

`RealGit`, in a new file `internal/gitexec/realgit.go`, answers the first `git` on PATH outside the shim root:
it walks `filepath.SplitList(os.Getenv("PATH"))` in order, skips an empty entry and every entry `tenting.UnderGitShimRoot` reports under `tenting.GitShimRoot()`, whichever binary keys it,
and answers `exec.LookPath(filepath.Join(entry, "git"))` for the first entry where that finds an executable file.
It reads PATH on every call, since a test or a session may change it; the walk is a few stats.
With none found it answers an error naming the PATH it read and the shim root, way forward: put a directory holding git on PATH.
A state directory that does not resolve skips no entry, so outside every hub git resolves as `exec.LookPath("git")` does.
A lym that an agent builds or runs with `go run` inside the session skips the session's shim the same way (D2).

Every git spawn of the package resolves its program through `RealGit`:
`probeGitVersion` (the `--version` probe), `listConfig` (the config listing), `configuredURL` (the `remote get-url` read) and `gitCommandLine`, whose unfrozen answer is the resolved path in place of `"git"`.
Its frozen answer runs `lym tenter freeze -- <resolved path> <args>`, so the frozen git is the same binary.
A resolver error fails the spawn before it starts, as a failed lym-binary lookup does today.
Outside a tent no PATH holds a shim directory (D1 puts it only in a tented session's environment), so every spawn there starts the git it starts today.
Raw git spawns outside `gitexec`, such as test kits, are untouched: they run reads or run outside every tent (D2).

`doc.go`'s Tented starts section rewrites "A process inside a tent runs git itself" to say a process inside a tent runs the real git itself, the first `git` on PATH outside the shim root, which every spawn of the package resolves through `RealGit`, so it never reaches the shim, and the Repository config section's sentence on the unconfined spawns names the same resolution (the decision record's Review criterion).

`TestRealGit_SkipsEveryShimDirectory`, tier0, in `gitexec_test`, sets `XDG_STATE_HOME` and PATH with `t.Setenv`, so it does not run in parallel.
It writes executable files named `git` into temp directories, starts none of them, and asserts by row:
with binary A's shim directory first on PATH and a plain directory after it, `RealGit` answers the plain directory's `git`;
with binary B's shim directory, under the same root, first, the same;
with a symlink into the shim root first, the same;
with only shim directories on PATH, an error naming the shim root.
It adds about 0.1 seconds to a tier0 run.

`TestRun_NeverStartsAShimDirectorysGit`, tier1, in `gitexec_test`, sets `XDG_STATE_HOME` and PATH with `t.Setenv`, so it does not run in parallel; it holds the spawn sites, which the resolver's rows do not reach.
A shim directory under the shim root holds a `git` that writes a marker file and exits 1, first on PATH before the real git's directory.
In a scratch repository whose `origin` is a local repository, it runs `gitexec.Run` of `status` (the main run, after the `--version` probe and the config listing) and of `ls-remote origin` (which reads origin's URL through `configuredURL`), asserts both succeed, and asserts the marker file was never written.
A spawn site left on the literal `git` starts the recorder and fails the row.
It adds nothing to a tier0 run.

**ImpactSummary:** Four spawn sites take their program from `RealGit`, which outside a tent answers the git `exec` found before; the freeze line names that path in place of `git`, and only doc text changes besides.

**Commit:** 2: Resolve the real git outside the shim root for every gitexec spawn
