# Build loomcli's await hub start state into its hub template

`internal/loomcli`'s await hub tests set up the same start state after every copy of their hub template.
Each copy seeded two board entries, set their run statuses and the plan-ahead mark, and wrote and committed the run's status file.
Six tests in `aheadawait_integration_test.go`, `parkedrun_integration_test.go` and `integration_parkedresume_test.go` copy that hub.
That setup now runs once per test binary, in the template's build, and each test copies the finished hub.

## What changes

- `pushedPairHubRegistration` becomes `awaitHubRegistration`, key `loomcli-await-hub`.
  It was copied only by `newAwaitHub`.
  Its build still pushes the prime branch to origin.
  It then files the run's and the dependency's board entries with their statuses and the plan-ahead mark, which pushes the board,
  and writes and commits the run's status file.
- `newAwaitHub` copies that template and opens the copy's board and the template pair's location.
  It writes nothing.
- `readsBoard` takes a `testing.TB` so the template's build can open the board with it.

No test, assertion or step changes.

## Design decisions

- Under a test binary a board write starts no detached board pusher, so the board writes are safe in a template build.
  The last write, the plan-ahead mark, pushes the board, so the board sits at its upstream tip as a template build requires.
- `internal/hubforge` is unchanged.
- Every other hub copy in the package already starts from a registered template.
  The tests that still add pairs or config to their copy are each the only copier of that start state.
  Moving the setup of a single copier into a template does not save git work.
  Those tests stay as they are.

## To check by hand

- Before figures, from the package's latest recorded test costs:
  the tests that spawn processes without tmux ran 7906 processes and 7899 git calls, with 38.5 s user and 23.3 s system CPU on neve.
  The tests that also drive tmux ran 9598 processes and 9527 git calls, with 56.3 s user and 16.2 s system CPU on septim.
  No after figures were taken, so this description claims no saving.
  Compare the package's next recorded costs against these.
- Check that each of the six `newAwaitHub` callers still sees the same board entries, statuses and committed status file as before.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
