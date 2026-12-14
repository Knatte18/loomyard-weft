```yaml
lens: interactions
outcome: reported
```

Task: interactions lens. I checked each pair of decisions in the discussion record that acts on the same state, and each criterion and constraint against the decisions it touches.

**Pairs checked**
- D4 offer rule × D6 install condition and crash repair: broken (F1).
- D1 "holds a verified release" × D6 plugin-tree condition: held. The farm never re-offers a machine whose `lymfarm` matches its build, so a skipped plugin does not loop. That same gate is what makes F1 unreachable to repair.
- D1 dev build × D5 dev-hub line × D6 install: broken (F2).
- D3 `trust` × D4 `--repin` × the `PATTERN-gate-farm` constraint: broken (F3).
- D4 repin × D4 stored release and refused records × D6 retry after a failed signature: broken, folded into F3.
- D4 farm refusal record × D4 push rule × Hello serials: broken (F4).
- D5 start script × the one-hand-step migration constraint, with hubs still on the old build: broken (F5).
- D4 rollback drops the release × D5 script that fetches when the farm holds none: held. Only an unreleased hub's start reaches it, and only after the server ends; a linked listener then pushes the release back.
- D6 receiver refused serials × D3 `trust` clearing them: held.
- D4 push rule × D6 after an install (same serial, no push): held.
- D4 farm losing its state × D6 "at least installed" × the D4 push rule: held. An older push is offered and refused by newer receivers, which push the newer release back.
- D1 serial × D6 step 4 writing the receiver's release directory: held.
- D4 old-frames migration × D4 first-linked-listener pin: held.
- D6 machine-wide lock × D7 several hubs on one machine: held.
- D3 tent refusals × D6 listener outside every tent: held.
- D6 failed-probe down reason × D5 down reason: held.
- Red-first criterion × D5: held. Broad tier 1 criterion × D4, D5, D6: held. The `lymrelease` criterion × D1, D6: held.
- `PATTERN-lym-files` constraint × D4 pin kept in the farm's install directory: held.

**F1 — BLOCKING, design.** Location: `_lym/discussion/decision-record.md` D4 ("offers that release to every connected listener whose build differs") × D6 ("A step that dies part way leaves a file whose hash differs from the manifest, so the next offer installs again").
- Summary: the build id is the `lymfarm` SHA-256 (Constraints; `internal/farmwire/messages.go:52`). An install that dies after step 3, the `lymfarm` rename, and before step 5, the `lym` rename, leaves the receiver's `lymfarm` equal to the farm's build. The farm then never offers again, and the machine stays on the old `lym` with the new `lymfarm` and no verified release.
- The same gate means a differing `lym` or plugin tree with a matching `lymfarm` is never repaired. That makes D6's three-hash install condition unreachable, and the support log's line "bound-breaker 3 … fixed" does not hold.
- Fix: offer, or have the listener ask for, the release whenever this machine holds no verified release equal to the farm's, not when build ids differ.
- Evidence: `_lym/discussion/decision-record.md:89`, `:117`, `:128`, `:160`; `internal/farmlisten/update.go:40`.

**F2 — MEDIUM, design.** Location: decision-record.md D5 ("A Neve hub running a dev build holds no verified release, so its gate runs stay local") × D6.
- Summary: D1 resolves the installed files through `selfexec.LymBinary` and `selfexec.FarmBinary`. For a dev build those are the `.dev-bin` files, and the release directory is machine-wide. A listener started by a dev `lym` therefore lacks a verified release, verifies the farm's offer against Neve's own key, and installs the release over `.dev-bin/lym` and `.dev-bin/lymfarm`.
- The dev build is overwritten instead of staying local, against D5 and the Scope line "Dev builds … never sent".
- Fix: D6 installs only over the production install directory, or a non-production channel stamp skips the install.
- Evidence: decision-record.md:45-46, :109, :115-126; `internal/selfexec/binary.go:17-38`; `tools/deploy/main.go:15-16`, `:83-86`.

**F3 — MEDIUM, design.** Location: decision-record.md D4 `--repin` × Constraints `PATTERN-gate-farm` ("the release and the pin travel only over `farmwire`") × D3 and D6.
- Summary: `lym gate farm start` reaches the farm over SSH, through the start script and pairing on stdin (`startFarmOverSSH`, `renderFarmStartProgram`). The record never says how `--repin` carries the new key to the farm.
- Through the pairing or the script it breaks the record's own constraint. Through `farmwire` it must override D4's "while it holds none" first-writer rule, and nothing bounds which connection may do that.
- It also leaves open what happens to the release the farm runs, its serials and its refused records once the pin changes. The farm keeps offering a release signed by the old key, and every receiver pinned to the new key fails the signature, records nothing (D6) and is re-offered at each connection.
- Fix: state the carrier of `--repin` within the constraint and its bound, and that a repin drops the stored release and refused records or keeps them for a stated reason.
- Evidence: decision-record.md:79-81, :135, :161; `internal/gatecli/farmssh.go:312-316`, `:480-482`.

**F4 — MEDIUM, design.** Location: decision-record.md D4 push rule ("serial above both the farm's running and pending release sends the farm the whole release") × D4 drop of a refused release × the Hello serials.
- Summary: a release whose `lymfarm` fails the farm's probe is dropped, and its build is recorded in the farm's update record. The Hello carries only the running and pending serials, so every linked listener holding that release still sees a higher serial and pushes the whole release, both binaries and the plugin tar, at every connection.
- The existing `begin` refuses only by build, after the request, so each linked hub is refused runs and resends without end until a new deploy.
- Fix: the Hello also names the refused serials, or the push compares against them, so a listener sends no refused release and its down reason names the refusal.
- Evidence: decision-record.md:83-91; `internal/farmserve/update.go:202-210`, `:389-397`.

**F5 — MEDIUM, design.** Location: decision-record.md D5 start-script change × Constraints ("Moving onto this build is one hand step per receiving machine").
- Summary: each hub's start writes its own `start-<hub>` script from that hub's `lym`. A hub still on a build from before this change keeps the old script. That script fetches its own build whenever the installed one differs and no server holds the lock, for example after the farm machine reboots and the hub's gate call starts the farm.
- So until every paired machine is moved, the start-script swap path persists, and the farm then runs a build with no release or pin. The record's migration constraint states no bound for that window.
- Fix: state that window and its bound, or have the new farm refuse to be replaced from a script that does not check for a held release, for example with a marker its server checks.
- Evidence: `internal/gatecli/pair.go:724-754`; `internal/gatecli/farmssh.go:312-316`; decision-record.md:104-106, :164-165.

Tool calls: none; every finding rests on the record and code already in context. No throwaway repository was created.
