```yaml
lens: interactions
outcome: reported
```

Task: review how the record's decisions interact with one another, through the interactions lens.

**Findings**

1. **BLOCKING: D4 × D5 × Constraints (migration).** The documented migration leaves the farm without a pin, so D4 and D7 never work.
   - The migration Constraint has Neve's listener update the old farm through the old update frames (D5). Those frames carry no pin.
   - D4 writes the farm's pin only in `lym gate farm start`. A farm restarted by an update does not run its start script again, and a gate call starts the farm's server only when it is not running.
   - The new farm therefore holds no pin, verifies nothing, and refuses every release (D5). Builds still match, so Neve's runs go on, but the farm never stores or offers a release, and OSL46 is never updated.
   - Fix: send the pin with the old-frames update, or have the farm take the pin some other way after an update.

2. **MEDIUM: D6 install order × `selfexec`.** The listener can restart itself before the install finishes.
   - The listener is itself a `selfexec` caller (`gatecli/farm`). Once step 2 renames `lym`, its poll can re-exec it before step 3 (the plugin mirror) or step 4 (the release record) has run.
   - After the restart, this machine's `lymfarm` hash equals the release's, so D6's "hash differs" check fails. The plugin and the record are never written.
   - Without the record, D4 (push) and D5 ("holds a verified release") treat the machine as unsigned.
   - Fix: write the plugin and the record before renaming `lym`, or hold back the re-exec until the lock is released.

3. **MEDIUM: D1 × D4 and D5 (what "holds a verified release" means).** D1 keeps the binaries only as the installed files.
   - After a hand deploy on a receiver (the migration step), or on Neve running a dev build where `selfexec.FarmBinary` is `.dev-bin/lymfarm`, the installed files no longer match the manifest's hashes.
   - D4 would push binaries that do not match the manifest. D5 would count a dev or hand-built listener as holding a verified release, which contradicts D5's own bound for dev builds.
   - Fix: say that "holds a verified release" means the manifest verifies and the files at `selfexec.LymBinary` and `FarmBinary` hash to the manifest's values.

4. **MEDIUM: D4 × D3 (one farm pin, several starters).** The farm's pin goes to whichever machine ran `gate farm start` last.
   - If OSL46's pin differs from Neve's key, or OSL46 has no pin, its start replaces or clears the farm's pin. The release the farm already stores then no longer verifies.
   - The record does not say whether a start from an unlinked machine writes nothing or clears the pin, or what happens to a stored release that no longer verifies.

5. **LOW: D4 × D7 (ordering).** The two contradict each other on when the farm offers a release. D4 says the farm swaps "then offers"; D7 says it offers "as soon as it has stored it, before its own server swap". Pick one.

6. **MEDIUM: Acceptance criterion 1 × the bug-entry rule (D1, D5).** The red-first test cannot compile on the merge base.
   - The test has one listener "holding a verified release", which needs `lymrelease` (new).
   - The spec requires that the test reach the bug "through code the merge base already has".
   - Fix: two listeners with different unsigned `lymfarm` binaries, asserting the second connection does not swap the farm.

7. **LOW: Acceptance × D7.** No criterion covers `tools/deploy` starting the hubs' listeners after a signed deploy. The broad test covers push and install only.

Outside this lens, noted only: `lym gate farm start`'s start script installs the starting hub's `lymfarm` on the farm, and `farmlisten/bootstrap.go` fetches it by hash. Either may swap the farm's server without D5's check. The existing-paths lens should confirm this.

**Pairs checked**
- D1 × D6 (release dir and installed files): broken (3)
- D1 × D4 (what is pushed): broken (3)
- D2 × D6 (static `lym` probe): held
- D3 × D4 (pin source for the farm): broken (4)
- D3 × D6 (receiver verifies against its pin or own key): held
- D4 × D5 (only a verified release changes the farm, migration included): broken (1)
- D4 × D7 (offer order): broken (5)
- D5 × D6 (hand build at equal serial reinstalls through "at least"): held
- D5 bound × D1 (dev build on the key machine): broken (3)
- D6 × `selfexec` restart (install order): broken (2)
- D6 lock × two hubs' listeners: held
- D6 refused serial × D4 re-offer: held
- D7 × D3 (deploy starts listeners on the key machine): held
- Acceptance criterion 1 × D1 and D5: broken (6)
- Acceptance × D7: gap (7)
- Constraint `PATTERN-gate-farm` × D4 (pin written over SSH, release over `farmwire`): held

Tool calls: none.
