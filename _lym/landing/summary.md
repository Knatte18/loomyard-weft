# Record a green tented rerun of sandbox trial step 3 on cs

Adds the research report `docs/research/trial-step3-rer-c9a015-decisions.md`, a third rerun of step 3 of the third sandbox trial on `cs`.
The second rerun was red on `cs` because the tent denied the loopback bind vstest needs, so no .NET test ran there.
With local TCP allowed, the tented run committed, ran its .NET tests inside the tent and landed as `a751c9b`:
the diff-scope calls passed 90 of 90 tests, and the whole-tree calls 147 of 147 and 3 of 3.
`cs` keeps tenting on.

The second rerun's report, its index entry and the sandbox study's outcome and index entry now point to this result.

The report's status stays open, and it names what still needs a decision:

- The shipped policy change did not reach the hubs' approved `grants.yaml` files.
  `cs` still denied local TCP until the file was edited by hand and the operator approved the edit;
  `lyt` and `sbone` were set the same way.
- Tented sessions still overran the `session_bytes` budget.
- The run's tented test calls each printed a notice that a read-only grant names a missing `.claude` directory,
  in a worktree that holds none.
- Whether `cs`, `sbone` and `lyt` all stay tented.

The rerun does not cover a tented test run that an agent calls itself, or a repeat run.

To check by hand:

- The installed `lym` binary was replaced during the run's drift verify step by a build of `ede59689a`,
  which also has the change that allows local TCP (`e9d520791`).
  The earlier build's commit, `0bcba8d75`, was read at the run's start and cannot be verified now.
  The first bullet of `## Setup` in `docs/research/trial-step3-rer-c9a015-decisions.md` records both builds.

## Merge danger

**Door:** two-way
**Blast radius:** docs
