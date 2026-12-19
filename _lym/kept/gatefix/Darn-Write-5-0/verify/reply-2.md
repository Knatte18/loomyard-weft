No code changed: the reported failure was not in the code.

The guard pass failed because no peer could take its `tier0` run: the farm on septim ran a different lym build from this hub's.

- `lym gate test --gate darn-guards`: my first run failed with the same message; a later run, on farm septim, passed (`tier0` 111 of 111, `tier1` 3 of 3).
- `lym gate test --gate darn-write`: passed; `tier1`, vet and guard `tier0` were carried from an earlier pass of this tree, and `tier5` ran (36 passed, 1 skipped on the farm and then run on this machine).
- `lym loom lint-comments --base a4c89e3b15782c07cb10ee0f48092cd8a3480a0a`: no findings.

Left unfixed: nothing.
The worktree is clean.
