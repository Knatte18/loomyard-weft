```yaml
lens: guard-reach
outcome: reported
```

Task: the guard-reach lens, scoped to this amendment, which is card 6 recording the moved test as a Delete plus a Create.

**Per guard, reachable or not:**

- **The amendment's own change:** it adds no guard, refusal or branch. It only retypes target groups in `_lym/plan/06-retire-board-server.md:50` and `:54-55`. The old Move entry `internal/boardserve/owneronly_windows_test.go` is now a Delete, and `internal/hubview/owneronly_windows_test.go` is a new Create. Nothing to trace.
- **The gate branch the amendment relies on:** the branch that skips a delete-only directory (`internal/planparser/targetdirs.go:103`, which sets `DeleteOnly` at `:49` and `:54`) can be reached. Every target card 6 lists under `internal/boardserve` now sits in its Delete group (card lines 40-50), so `CardTargetDirs` marks that directory delete-only and `CardPackages` leaves it out. This is existing gate code, not something a card adds, so it is context only.
- **The windows-only test `TestHardenFileGrantsOnlyTheOwner`:** it is gated by a build tag (`internal/hubview/owneronly_windows_test.go:1`) and by `tiergate.Require(t, 0)`. It is a test, not a guard, so it is outside this lens.
- **Card 6's refusals** (`refuseRunAgent`, `refuseBoardVerb`, `lym board serve` refused as an unknown subcommand): the amendment did not change them. They belong to the settled remainder, which this round does not review.

**Findings:** none.

**Tool calls:** none made; my inherited context already held the amended card and `CardTargetDirs`.

**Throwaway repositories created:** none.
