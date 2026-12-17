# Card 9 — module-tree-store-git

**Create:**
- `plan:lymnet/internal/gitstore#Run` -> `func Run(ctx context.Context, dir string, stdin io.Reader, args ...string) (string, error)`
- `plan:lymnet/internal/gitstore#environ` -> `func environ(inherited []string) []string`
- `plan:lymnet/internal/gitstore_test#TestMain` -> `func TestMain(m *testing.M)`
- `plan:lymnet/internal/gitstore_test#TestGitActsOnTheStoreAlone` -> `func TestGitActsOnTheStoreAlone(t *testing.T)`

**After:**
- `4-module-test-main`
- `6-module-spawn`

**Intent:** Package `gitstore` is the module's one way to run git, on the farm's store of tree objects.

`Run` starts `git -C <dir> -c core.hooksPath=<os.DevNull> <args>` through `spawn.Command` and `spawn.Run`, with stdin when given, and returns stdout.
A failure returns an error that names the subcommand and carries git's stderr.
`environ` drops every inherited `GIT_*` variable, so no caller's `GIT_DIR` or `GIT_INDEX_FILE` moves the run to another repository.
It then sets `GIT_CONFIG_NOSYSTEM=1`, `GIT_CONFIG_GLOBAL` to the null device and `GIT_TERMINAL_PROMPT=0`,
so no operator config, hook or prompt reaches the store.
The package comment says it reaches no remote: the store takes its objects from the farm's own connection.

The test is `tier1`, since it starts git, and is not parallel, since it sets an environment variable.
It makes an empty store, sets `GIT_DIR` to a second one, writes a blob from stdin and reads it back from the first,
and asserts that the second holds no object.
It also asserts that a failing subcommand's error holds git's own text.

Its first caller is the farm layer's part.
