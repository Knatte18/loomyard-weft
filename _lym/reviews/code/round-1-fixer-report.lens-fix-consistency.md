Task: check the F1/F2 change set (the `readHubBaseFile` early return and the `_lym/landing/summary.md` edits) for agreement with its surroundings.

no findings

- The new early return in `readHubBaseFile` (`!m.HubWide && absent && !seedDefaults`) is the same condition as the first `if` in `decideHubBaseFile`. The read order now matches the decision.
- The `ReconcileHubWideAt` doc comment ("An absent per-worktree default is seeded only under opts.SeedDefaults … Without opts.SeedDefaults it stays absent") agrees with the new early return.
- The summary's "What changed" bullet on the shell test (an unreadable template base fails both runs) still holds, because that subtest uses `profiles`, which is hub-wide.
- No stale copy of the removed "fails the run" bullet or the CPU-profile figures remains in the docs I searched. A grep of `docs/research` and `internal/configsync/*.md` found only unrelated 19.8 values.

Calls made:
1. `sed` of `internal/configsync/configsync.go` lines 500-531, `hubbase.go` lines 1-60, and a grep of `doc.go`. My context lacked the `ReconcileHubWideAt` doc comment and the decision's early-return text. `doc.go` does not exist.
2. A grep of `docs/research` and the package's `.md` files for stale references to the removed claims. My context did not cover those files.

No throwaway repositories created.
