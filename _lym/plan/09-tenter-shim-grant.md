# Card 9 — tenter-shim-grant

**Create:**
- `plan:internal/tenting#PlaceholderGitShimDir` -> `const PlaceholderGitShimDir = "git_shim_dir"`
- `plan:internal/tenting#EnsureGitShimDir` -> `func EnsureGitShimDir(lymBinary string) (string, error)`
- `plan:internal/tenting#gitShimScript` -> `func gitShimScript(lymBinary string) string`
- `plan:internal/tenting_test#TestForAgent_FillsTheGitShimDir` -> `func TestForAgent_FillsTheGitShimDir(t *testing.T)`

**Edit:**
- `go.mod`
- `go.sum`
- `internal/tenting/agentpolicy/grants.yaml`
- `internal/tenting#forAgent`
- `docs/overview.md`

**Uses:**
- `internal/tenting_test#TestAgentPolicy_MatchesTenterLymAgentTestData`
- `internal/tenting#PlaceholderGitDir`
- `plan:internal/tenting#GitShimDir`
- `plan:internal/tenting#GitShimRoot`
- `plan:internal/tenting#GitShimScriptHeader`
- `plan:internal/tenting#GitShimDirEnv`
- `internal/tenting#Inside`
- `plan:internal/lymdirs#GitShimDirName`

**After:**
- `1-git-shim-paths`
- `8-gitshim-run`

**Intent:**
D1's grant and directory: the shipped agent policy gains the placeholder `git_shim_dir` granted `[read, exec]`, which the tent's write grants never cover, and unconfined lym writes the shim directory before every start the policy fills it for.

**tenter.** Per the decision record's added entry "The shim grant comes through tenter's lym-agent test data", `TestAgentPolicy_MatchesTenterLymAgentTestData` stays an exact equality:
`go.mod` requires the tenter release whose `cli/testdata/lym-agent/grants.yaml` declares `git_shim_dir` `{kind: dir}` and grants it `[read, exec]`, the tag the parent records in the decision record, and `go.sum` follows with `go mod tidy`.
`internal/tenting/agentpolicy/grants.yaml` gains the same placeholder and grant, word for word as tenter's data holds them, with a comment saying the directory holds the `git` script of the lym binary that started the session and the tent writes nothing there.
The test then passes unchanged, and a grant that differs from tenter's fails it.
`docs/overview.md`'s passage on the shipped agent policy, which lists what this machine's paths fill its placeholders with, gains `git_shim_dir`, the lym binary's shim directory, granted `[read, exec]`,
and its sentences on what lym creates before a start gain that directory and its `git` script.
Its package-tree line for `internal/tenting/` gains writing that directory.

**The directory.** `forAgent` fills `PlaceholderGitShimDir` when the policy declares it, as it fills the others, where tenterPath is the lym binary that runs tenter, the binary the session's lym is (`AgentConfinement`'s doc):
- outside a tent (`Inside()` false), with `EnsureGitShimDir(tenterPath)`, for every start, revival and code run, so the directory exists before tenter checks the placeholder, which `{kind: dir}` requires (D1: before each tented start and revival);
- inside a tent, where only a code run resolves a confinement and the tent cannot write the shim root, it writes nothing: it fills `GitShimDir(tenterPath)` when that directory exists,
  otherwise the directory `GitShimDirEnv` names when that exists, which is the session's own shim directory whatever state home the caller's environment now names,
  and otherwise `GitShimRoot()`.
  A code run needs no shim of its own (card 10 takes every shim directory off its PATH), so a lym the agent built or runs with `go run` still runs its code runs.
`EnsureGitShimDir`, in `internal/tenting/gitshim.go`, makes `GitShimDir(lymBinary)` with mode 0755 under the shim root and makes sure it holds one script `git`, `gitShimScript(lymBinary)`:
`GitShimScriptHeader`, then `exec '<lymBinary>' gitshim "$@"`, the binary shell-quoted.
An existing script with that content is left unchanged; one that differs, or none, is written to a temporary sibling in the directory, made 0755 and renamed over `git`, so no session reads it half-written (D1).
A failure is an error naming the directory, way forward: make the per-user lym state directory writable; the start then does not run, since the policy names the directory.
The script calls `lym gitshim`, which card 8 adds; nothing puts the directory on PATH until card 10, so a session started between the two never runs it.
Bound: a binary removed while a session it started still runs leaves that session's `git` failing until a revival; a deploy that replaces the binary at the same path keeps the script valid (D1).

**Test.** `TestForAgent_FillsTheGitShimDir`, tier0, in `tenting_test`, sets `XDG_STATE_HOME` with `t.Setenv`, which `TestForAgent`'s `t.Parallel()` forbids, so it is a test of its own and does not run in parallel.
Over a policy that declares `git_shim_dir`, it asserts as rows: the placeholder's value is the shim directory of the start's lym binary under the test's state directory, that directory holds the script with the expected content and mode;
a second start leaves the script's modification time unchanged, while a script the row rewrites first is restored;
and, with `LYM_TENTED` set, a start for a binary with no shim directory fills the directory `LYM_GIT_SHIM_DIR` names, or the shim root with that variable empty, and creates nothing.
The other rows run with `LYM_GIT_SHIM_DIR` empty.
The expected script is a literal, the header's two lines included, with the row's literal binary path.
It adds about 0.1 seconds to a tier0 run.

**ImpactSummary:** The tenter requirement moves to the release that carries the shim grant, and the shipped policy gains one placeholder and grant; `forAgent` fills it only for a policy that declares it, so `TestForAgent`'s rows and every policy fixture without it, the shuttleengine line tests' included, start as before.

**Commit:** 9: Grant and write the git shim directory for each tented start
