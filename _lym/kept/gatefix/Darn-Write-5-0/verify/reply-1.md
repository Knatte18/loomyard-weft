Fixed: `TestDispatchLayers/default_layer_is_written_from_a_run_of_a_hub_that_owns_this_hub_as_a_sandbox` (both reported lines).

Cause: the test fixture marked the prime with an empty `.git` directory.
A permitted session goes on to list the repository's worktrees, which needs `HEAD`, `objects` and `refs`.
The fixture now creates them; no assertion or product code changed.

`lym gate test --gate darn-write` passed (exit 0), `lym loom lint-comments` passed, and the fix is committed.

Left: nothing.
