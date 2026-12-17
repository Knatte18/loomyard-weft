# Cut the git calls of loomcli tests through a pure loom core and in-process reads

`loomcli-test-restructure` · Task · enhancement, loom, testkit, gate · running · Discussion-Bouncer

Decision record: [Sketch](decision-loomcli-test-restructure.md)

`internal/loomcli`'s tests run about 21 700 git calls at tier 2 and 19 400 at tier 1,
by the package costs `lym gate report` prints.
Folding its tier1 tests into broad family tests over hub templates (2e40ce8b3) left those counts high.
Earlier single-run cuts of test packages have not held.

## Aim

Cut the git calls of `internal/loomcli`'s tests by restructuring the package, the way `internal/fabricengine` was cut:

1. Rules move into a pure core, `internal/loomcore`, as functions over a snapshot of what loom has read,
   each with table-driven tests that run no git.
   The CLI keeps the reads and the side effects and calls the core for each decision
   (as in 3fbf277ca through 7a38ba6ea, and 836cd4121, for fabric).
2. Reads of refs, HEAD, branches, worktrees and config run in process through `internal/dotgit` and `internal/gitrepo`'s go-git reads,
   in place of a git process, as fabric's shared snapshot reader does (13a9cfabe).
3. The remaining CLI tests are broad flow tests that drive only the exported verbs,
   and a test that asserts a rule a core row decides is deleted.
   The builder call-site cap in `internal/loomcli/builderbudget_test.go` drops to the count left.

No test is replaced by a recording, snapshot or replay of git, a hub or a repository (PATTERN-test-stand-ins).

## Discussion settles

- Which rules, read or decided in `internal/loomcli` today, move into `internal/loomcore`, grouped into tasks of one family each.
- Which git reads move in process, and which must stay git processes.
- Where the git calls come from now: a count per test family, taken through the package's cost line, decides the order of the tasks.
- The target for the package at each tier in git calls, processes and sleep seconds, never in wall seconds,
  held by the cost ratchet once reached.
- What the split's tasks are, with their `depends_on`, so no two parallel tasks change the same files.

## Done when

The decision record holds the plan; the tasks it splits into build it.
