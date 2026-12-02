```yaml
lens: bound-breaker
outcome: reported
```

**bound-breaker lens: findings against the record's claims and bounds**

1. **BLOCKING — Constraints (version skew) and D3.** The record says D3's stub keeps an older build's run a degradation rather than a failed load. That is false.
   - An older build checks `profiles.yaml` through `configreg.checkProfiles`, which calls `PrepareRunSettings` on every recipe block.
   - `PrepareRunSettings` refuses any module that is not registered: `module %q is not registered` (`internal/configreg/runsettings.go`).
   - After D4 rewrites the profile blocks to hold `motif` and `jacquard`, the older build fails on its profiles load and on every profile resolution. The same happens for board `run_settings` that D4 carried to `jacquard.implementer`.
   - So an older build on another machine that pulls `_bolt` halts runs. That is issue #362's failure class, which the record says it avoids.
   - The fix is either to state this honestly and hand it to `config-version-skew` or the ordering risk, or to design for it.
2. **MEDIUM — D5 against D4: a stray old name halts the newer build.** D5 extends the old-name refusal to `run_settings` writes and recipe references, and that refusal sits in `PrepareRunSettings`.
   - `PrepareRunSettings` is also the read-side check for profile blocks (`checkProfiles`), and it is the run-settings path that seeds a child.
   - Counterexample: an older build on another machine writes a profile block or an entry's `run_settings` with `tapestry.implementer` after the newer machine's walk.
   - The newer build only reconciles on a binary change, so its profiles load or run seed refuses until someone reconciles by hand.
   - D5's bound covers only the default and worktree layers. It says nothing about `profiles.yaml` or `run_settings` reads, which are not file layers.
3. **MEDIUM — D1 contradicts D2 on the flat old names.** D1 moves the `discussion_*` flat old names from `loom`'s move table to `motif`. D2 says `loom`'s own table runs first, so that `loom.discussion_max_bounces` reaches `motif.discussion.max_bounces`.
   - Once D1 has removed those names, `loom`'s table no longer moves them.
   - The cross-module entry `loom.discussion → motif.discussion` does not match the key `discussion_max_bounces`.
   - `motif`'s own table runs on `motif.yaml`, not `loom.yaml`. So a flat key in `loom.yaml` is never moved, and the acceptance walk test (flat `plan_max_bounces` only for tapestry) would not catch it for loom.
   - The record must say either that `loom` keeps the flat entries or that the cross table covers them.
4. **MEDIUM — D4's claim that `ReinterpretJacquardBlocks` "keeps deriving".** `jacquardSettings` clones the `tapestry` recipe block and deletes only `loom.discussion`.
   - After D4, discussion settings sit under module `motif` in that block, so the unchanged code copies `motif` into every profile's `jacquard` recipe block. That is Discussion config in a recipe with no Discussion row.
   - On a hub that has not yet applied the marker, the record also does not state the order between the once-per-hub reinterpretation and the every-reconcile block move.
5. **LOW — D5's bound "ignored until a reconcile moves it".** It holds as written, but nothing triggers that reconcile.
   - `hubreconcile.Ensure` runs only on a binary change. A `discussion:` value that an older build writes into `_bolt`'s `loom.yaml` stays ignored, warning in every process, until the operator reconciles or the next build arrives.
   - The record should name that, or have a trigger.
6. **LOW — D2 "new path wins".** If an older build sets `tapestry.implementer` in a worktree file after the newer build wrote `jacquard.implementer`, the next reconcile silently drops the operator's later value. This is acceptable, but the record leaves it unsaid.

**Held:**
- The scope claim that no key is `CategoryMachine`: only none and guard categories appear in `tapestry.go` and `config.go`.
- The header-only stub counts as a present base, per the PATTERN strictness text.
- A second walk is idempotent over the stub, since it holds no key.
- An older build ignores `jacquard.yaml` and `motif.yaml`, since an unregistered module's file is never read.
- An older build's walk leaves `run_settings` alone, since `MoveSettings` loops only over registered modules.
- The PATTERN line is 276 characters, under the 280 cap.

**Not attacked:** D3's removal of tracked worktree files inside the reconcile commit is plan-level.

**Tool calls:**
- Read `jacquardSettings` in `internal/runprofile/reinterpret.go`, plus a grep for unknown-module refusals: the context had only the head of `ReinterpretJacquardBlocks`, not how it derives the block.
- Read `PrepareRunSettings` and `checkProfiles` in `internal/configreg/runsettings.go`: the context had only symbol names, not whether an unregistered module is refused on read.
