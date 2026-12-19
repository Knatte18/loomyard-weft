# Count which git commands lym and its tests run, and which can batch

`git-call-census` · Task · research, gate, git · running · Code-Burler-Review

## Question

Which git commands make up the 5000 to 9500 git processes per tier that `lym gate report`'s `package_costs` shows
for `internal/loomcli`, `internal/battencli`, `internal/boardengine`, `internal/fabricengine`, `internal/fabriccli` and `internal/gatecli`,
and which of them can one process serve?

## Method

- Run each package's tier 1 tests once through `lym gate test` with git's own trace (`GIT_TRACE` to a file under the worktree's `.scratch/`)
  and tally the traces by subcommand and by calling lym function, in Go or with standard shell tools, never Python.
- Split the calls into production calls the tests exercise and calls the test setup makes.
- For each of the top calls, name a cheaper form:
  one `git for-each-ref` or `git cat-file --batch` in place of many `rev-parse` or `show` calls,
  a long-lived `cat-file --batch` process per repository, plumbing in place of porcelain, or a call that can be dropped.

## Output

A report under `docs/research/` with the tally, the proposed changes ranked by calls saved,
and for each a note on whether it changes lym's production behaviour.
Each proposal the operator takes becomes a task of its own.
