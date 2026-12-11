## Goal

````markdown
Two fixes from the `gitexec-hardening` Finalize halts:
the gate prebuilt store keeps a binary a live gate run uses, and the spent halt names only the fixer's own commits.

## Prebuilt store prunes a live run's binary

### What was seen

A `lym gate test --wait --gate finalize` run of `gitexec-hardening` stalled for about ten hours in its tier2 run while the machine was hibernated.
Meanwhile gates in other worktrees stored a new prebuilt `lym`, and the store pruned the run's own binary,
so 54 tests failed, mostly with:

```
lymbin: the prebuilt lym binary is missing or not executable: <hub>/_bolt/.lym/gate/prebuilt/lym-88ea759189eac9d8
fork/exec <hub>/_bolt/.lym/gate/prebuilt/lym-88ea759189eac9d8: no such file or directory
```

Finalize judged the broken run as a real gate failure (`the verify's failed tests cannot run alone, so it is judged without a rerun`),
ended the fixer with `end=spent spent=2 cap=2` and halted `blocked`.

`storePrebuilt` (`internal/gaterun/prebuild.go`) marks a binary used once, when the run takes it,
and `pruneStore` deletes every entry but the caller's own once it is older than `prebuiltRetention` (2h),
without knowing which binaries live runs still hold.
A suspend or hibernate makes a live run's binary look old.
The deletion is not logged.

### What to build

- Keep a stored binary while a live run uses it, such as by a hold file or lease per run that the prune reads,
  or by re-marking the binary as used while the run lives.
- Report a vanished prebuilt binary as a failure of the gate itself, so Finalize reruns the gate and spends no fixer attempt on it.

## Spent halt names commits the fixer never made

### What was seen

Finalize halted three times with `the fixer spent every attempt of Finalize and the landing gate still fails`,
each naming a `fixer commits: <baseline>..<head>` range.
The second and third entries started no fixer, yet the range had grown to include a parent merge made after the first halt.

`endSpent` (`internal/landingshed/finalize.go`) names the range from the attempt record's baseline to the current HEAD,
so parent merges and any commit made on the task branch after the fixer ended are listed as the fixer's.

### What to build

- Record the head where the fixer's last turn ended and name the range up to it,
  or name no range on an entry that ran no fixer.
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - farm-cache-trim-ignores-holds (class scope, severity MEDIUM, open in rounds 1)
  - fixer-head-missed-on-unchecked-turn (class design, severity MEDIUM, open in rounds 1)
  - no-test-pins-hold-or-lost-line-emission (class scope, severity MEDIUM, open in rounds 1)
  - prebuilt-lost-line-reads-call-unjudged (class design, severity MEDIUM, open in rounds 1)
  - prune-unlinks-hold-file-under-lock (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
