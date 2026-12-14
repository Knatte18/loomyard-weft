# Card 1 — git-shim-paths

**Create:**
- `plan:internal/lymdirs#GitShimDirName` -> `const GitShimDirName = "git-shim"`
- `plan:internal/tenting#GitShimDirEnv` -> `const GitShimDirEnv = "LYM_GIT_SHIM_DIR"`
- `plan:internal/tenting#GitShimRoot` -> `func GitShimRoot() (string, error)`
- `plan:internal/tenting#GitShimDir` -> `func GitShimDir(lymBinary string) (string, error)`
- `plan:internal/tenting#GitShimScriptHeader` -> `const GitShimScriptHeader = "#!/bin/sh\n# lym git shim\n"`
- `plan:internal/tenting#IsGitShimDir` -> `func IsGitShimDir(dir, root string) bool`
- `plan:internal/tenting#StripGitShimDirs` -> `func StripGitShimDirs(pathValue, root string) string`
- `plan:internal/tenting_test#TestGitShimDirs` -> `func TestGitShimDirs(t *testing.T)`

**Extends:**
- `internal/lymdirs/doc.go`
- `pattern/PATTERN-lym-files.md`

**Uses:**
- `internal/lymdirs#BrokerRunDirName`

**Intent:**
D1's shim root and per-binary shim directory, which the tented start, the code-run PATH strip and D2's real-git resolver all read.

`GitShimDirName`, in `internal/lymdirs/dirs.go` beside `BrokerRunDirName`, names the shim root under lym's per-user state directory:
one directory per lym binary, each holding one script `git` that execs that binary's `gitshim` verb.
Its doc comment says where it sits and what it holds, as `BrokerRunDirName`'s does, and that no tent writes it.
`doc.go` gains one sentence for it in the "sits there too" form.
`pattern/PATTERN-lym-files.md`'s list of the directories under the per-user state directory gains a bullet beside `lymdirs.BrokerRunDirName`'s: `lymdirs.GitShimDirName` holds one directory per lym binary, each with that binary's `git` script, which a tent reads and executes and never writes.
`lymdirs` stays stdlib-free, so the path functions live in `internal/tenting`, in a new file `internal/tenting/gitshim.go`:
`tenting` already reaches every caller (`gitexec` imports it, and it imports no `gitexec`), and it may import `internal/standalonestate`, which imports only the standard library.

- `GitShimRoot` answers `<standalonestate.UserStateDir()>/<GitShimDirName>`; it creates nothing.
- `GitShimDir(lymBinary)` answers `<GitShimRoot>/<standalonestate.Hash8(lymBinary)>`, the directory of the binary's absolute path, so one hub's start never repoints another hub's sessions at another lym (D1).
- `GitShimScriptHeader` is the first two lines of every shim's script, by which a shim directory is known whatever root the reading process resolves:
  the root comes from `LYM_STATE_HOME`, `XDG_STATE_HOME` or `HOME`, which a program inside a tent may change for its children.
- `IsGitShimDir(dir, root)` reports whether dir is a shim directory: dir is root or lies below it, or dir's `git` file opens with `GitShimScriptHeader`.
  The root comparison is made after `filepath.Clean` and, where each resolves, `filepath.EvalSymlinks`, so a PATH entry naming a link into the root counts as under it.
  An empty dir is never a shim directory, and an empty root holds none.
- `StripGitShimDirs(pathValue, root)` answers pathValue, split with `filepath.SplitList`, with every entry `IsGitShimDir` reports dropped, joined with `os.PathListSeparator` in the same order.
- `GitShimDirEnv` is the variable a tented session carries naming its shim directory, which the Claude engine's env file reads to keep that directory first on PATH (card 10 sets and reads it).

`TestGitShimDirs`, tier0, in `tenting_test`, sets `XDG_STATE_HOME` and an empty `LYM_STATE_HOME` with `t.Setenv`, so it does not run in parallel.
Rows: `GitShimDir` of two binaries answers two different directories under `GitShimRoot`, and of one binary the same twice;
`StripGitShimDirs` drops the shim directories of two binaries and an entry that is a symlink into the root, and keeps every other entry in its order, an entry that merely shares the root's prefix as a string (`<root>-other`) included;
it also drops a directory outside the root whose `git` file opens with `GitShimScriptHeader`, and keeps one whose `git` is another script.
The expected directories are written from the literal hash of a literal binary path, `standalonestate.Hash8` being a function this card only calls.
It starts no process and adds about 0.1 seconds to a tier0 run.

**ImpactSummary:** One new constant and doc sentence in lymdirs and one new file of functions in tenting; no existing caller changes.

**Commit:** 1: Name the git shim root and its per-binary directories
