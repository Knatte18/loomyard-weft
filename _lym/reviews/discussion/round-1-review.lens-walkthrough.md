```yaml
lens: walkthrough
outcome: reported
```

Task: walk each decision's mechanism end to end, as the walkthrough lens.

**Decisions walked**
- D1, a production deploy on Neve with the key: the purpose fails at the receiver. The manifest pins the SHA-256 of a tar, and D6 compares that hash with an unpacked cache directory. Broken (F3).
- D2, `lym` built statically: the build step itself holds. The libc question is outside this lens.
- D3, OSL46 runs `trust` and then Neve's key is rotated with `--repin`: the step that carries the new key to the farm has no input. Broken (F5).
- D4, the farm after the migration takes its pin, then Neve pushes release R: held up to the offer step. The offer step needs the listener's build, which the farm never receives. Broken (F1).
- D5, three cases:
  - an unsigned build B connects: held;
  - the farm reboots and a pre-change hub's start script runs: broken (F4);
  - the installed release fails its start probe and the script falls back to the previous server: broken (F4).
- D6, the OSL46 listener installs R and dies between steps 3 and 5: the record says the next offer repairs it, but no offer comes. Broken (F1). A dev-build listener on Neve installs R into `.dev-bin`. Broken (F2).
- D7, a deploy on Neve while an old listener is live with the same address, token and forward: the start is a no-op, so nothing reaches the farm at once. Broken (F6).
- D8, the glossary lines: held.

**Findings**

F1. BLOCKING, design. Location: `decision-record.md` D4 offer rule, D6 recovery sentence ("A step that dies part way leaves a file whose hash differs from the manifest, so the next offer installs again").
- The farm offers only to a listener "whose build differs", and the build id is the `lymfarm` hash.
- D6 renames `lymfarm` at step 3 and `lym` at step 5. A death in between leaves `lymfarm` equal to the farm's build, so the farm never offers again.
- The machine stays on an old `lym` beside a new `lymfarm`. It holds no verified release, never gets an offer, and its listener never pushes or updates.
- An install whose only difference is `lym` or the plugin is never offered either, and that contradicts D6's own "any of … differs" condition.
- The step's input is also missing: the farm learns a caller's build only from an `UpdateRequest`, and `Provision` carries no build field. Under D5 a listener without a release sends no `UpdateRequest`.
- Evidence: `internal/farmlisten/update.go:40-45` compares only the `lymfarm` digest; `internal/farmwire/messages.go:51-69` and `internal/farmwire/provision.go` (Provision fields) carry no caller build; `internal/farmserve/connection.go:148-174`.

F2. MEDIUM, design. Location: D6 install target and D5 dev-build sentence.
- D6 writes into the files beside `selfexec.LymBinary` and `selfexec.FarmBinary`, which is wherever the running listener's binary lives.
- A Neve hub listener started from a dev build holds no verified release, and its `lymfarm` differs from the farm's. It trusts Neve's own key (D3), so per D6 it verifies the offer and installs over `<repo>/.dev-bin/lym` and `lymfarm`.
- D5's claim fails: the record says that hub's gate runs stay local and dev builds are never sent, yet the release overwrites the dev build.
- Evidence: `internal/selfexec/binary.go:20-38` and `48-68` (paths resolve from `os.Executable`); `tools/deploy/main.go:15-19` (`-dev` installs into `.dev-bin`).

F3. MEDIUM, design. Location: D1 manifest ("the SHA-256 … of a tar of the plugin's tracked files") against D6's install condition ("plugin tree differs from the manifest's hashes").
- The receiver can only compare a tar hash by re-tarring its cache directory byte for byte. Tar headers carry mtime, uid, gid and mode, and entry order matters, so no canonical form is defined.
- So the plugin check either always differs, which reinstalls and restarts every process at each offer, or cannot be computed.
- D6 also skips a plugin that is not installed, and that tree then differs from the manifest forever.
- Evidence: `tools/deploy/main.go:277-333` (the mirror writes files with fresh mtimes and skips uninstalled plugins).

F4. MEDIUM, design. Location: D5's start-script rule.
- (a) "the script runs the installed server, or the previous one": the previous server can be a non-release build, such as the pre-change `lymfarm` kept as `lymfarm.previous` after the migration. The fallback loop in today's script runs it whenever the installed release's probe fails with any exit but the machine exit. Then the farm runs a build that is no verified release, against D5's purpose.
- (b) The new script binds only hubs on the new lym. A pre-change hub (OSL46 before its hand step) renders its own old script at each auto-start. After a farm reboot, if its start runs first, it fetches its own build whenever no server runs.
- So a swap to an unverified build stays possible, and D5's premise that the start script is closed does not hold for scripts rendered before the change.
- Evidence: `internal/gatecli/pair.go:735-760` (fetch when installed differs and no server runs; fallback to `$previous`) and `pair.go:774-815` (the script is rendered by the starting hub's own lym); `internal/gatecli/farmssh.go:428-498`.

F5. MEDIUM, design. Location: D4 `lym gate farm start --repin`.
- The start reaches the farm only over SSH, as the start program and the pairing on stdin.
- The Constraints say the pin travels only over `farmwire`. Walking `--repin` from Neve: nothing on the farmwire path names a repin, and nothing in the pairing does either.
- So the step that hands the farm "replace your pin" has no carrier, and it is unstated whether the next listener's pin or the starting machine's key becomes the pin.
- The effect on the stored running or pending release and on the refused records is unstated too.
- Evidence: `internal/gatecli/farmssh.go:321-330` (the pairing fields) and `480-486` (the SSH stdin carrier); `internal/farmwire/messages.go:100-106` (the handoff carries only the pairing and slots).

F6. MEDIUM, design. Location: D7 "through the start that replaces a running listener once it records no active run".
- The existing start, `startFarmListener`, returns nil and starts nothing when a live listener matches the address, token and forward. It ends a listener only on a config or token change, never on a build change.
- Right after the deploy renames `lym`, the old listener has not yet seen two consecutive changed stats (its drain checks back off from 1 s to 8 s). So the deploy's start is a no-op.
- The old listener then drains and exits, and no listener runs until the next gate call. D7's "reaches the linked machines at once" fails.
- Support-log item "walkthrough 2" says this was fixed, but no such replacing start exists in the code.
- Evidence: `internal/gatecli/pair.go:539-559`; `internal/selfexec/selfexec.go:102-132`; `internal/farmlisten/drain.go:69-111`.

**Tool calls**
- grep of `internal/farmwire/provision.go` for the Provision fields, and of `internal/` for `.dev-bin` users: my context lacked whether a caller sends the farm its build (for F1) and who runs a dev build (for F2).

I created no throwaway repositories.
