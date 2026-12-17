# Report where seven git-heavy test packages' git calls come from

This change adds `docs/research/test-git-call-sources.md` and its index entry.
The report splits the git processes of `internal/battencli`, `internal/fabricengine`, `internal/boardengine`,
`internal/pairteardown`, `internal/fabriccli`, `internal/beamcli` and `internal/landingshed`
into fixture setup and code under test, at each package's heaviest tier, tier2.
It names the builders, code paths and tests behind each side and recommends where to restructure.
It also adds the opt-in census to `internal/testkit/costkit` that produced the counts.

## Findings

- Fixture setup ran 28,497 of the 54,578 git processes, 52 percent.
  It is the larger side in five packages and 40 percent or more in all seven; `internal/beamcli` is the highest, at 74 percent.
- 70 percent of the fixture git is per-test hub building through production verbs:
  `hubforge.AddPair` and `AddPairWith`, which run `fabricengine.Add`, and `NewOneRepoHub`, `CloneSecond` and `ReanchorPair`.
  Template builds are 8 percent, and direct `gitkit` and package-local execs 22 percent.
- `gitexec`'s own lookups, `remote get-url` before each remote command and `config --list` per directory,
  are 20 percent of all git processes, split about evenly between fixture and code.
- A quarter of all git processes are transport children of pushes and fetches to local bares.

## Recommendation

The report recommends one restructure of the shared fixture code:
let tests copy hub templates that already hold the pairs they need, built once per test binary,
in place of building pairs per test.
Its ceiling is 36 percent of the seven packages' git, and it saves only where tests share a template.
Cutting `gitexec`'s lookups is a production change the report leaves to a decision.
It puts a per-package restructure of `internal/battencli` and `internal/fabriccli`, whose code side is the larger, after that.

## Design decisions

- **The census lives in `costkit`, behind test binary flags.**
  `costkit` already receives every git trace2 event of a test binary over its socket,
  so `-costkit.git-census=<file>` writes the `start`, `cmd_name`, `def_repo` and `def_param` events to a file.
  `-costkit.git-census-env=<names>` makes git record the named variables, such as the fixture marker.
  A kit may not import `internal/gitkit`, so the marker's name comes from the command line rather than a constant.
  The flags are parsed when the measurement starts, before the tests run; a run without them is unchanged.
  The census code has no test of its own.
  Each of the seven runs checked it instead: every census held exactly the git count of the run's own cost line.
- **Each package ran once with `-parallel 1`.**
  A hub build sets the fixture marker process-wide, so only a serial run splits fixture from code exactly.
  All seven runs passed on their first call, so none was repeated.
- **Places come from temp directories.**
  A process is placed by the test whose temp directory holds its worktree,
  since the test runner's output carries no timestamps to place it by.
  A process in a bare repository takes the place of the git process that started it.

## Merge danger

**Door:** two-way
**Blast radius:** costkit
