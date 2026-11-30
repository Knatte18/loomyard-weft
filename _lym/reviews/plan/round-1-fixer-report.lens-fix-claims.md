```yaml
lens: fix-claims
outcome: reported
```

Lens fix-claims: I checked whether each sentence the fix added or rewrote holds against the code at HEAD. I found three claims that don't.

1. **MEDIUM**, card 6 Intent, "`GOENV` resolves under the run's `home`, so the go env file holds no setting."
   - The claim doesn't hold when the sent env carries `XDG_CONFIG_HOME` or `GOENV`. Card 11 strips only `XDG_RUNTIME_DIR` and `DBUS_SESSION_BUS_ADDRESS`, and card 6's list of replaced entries names neither variable.
   - Evidence: Go's default `GOENV` is `os.UserConfigDir()/go/env`, which is `$XDG_CONFIG_HOME` when that is set and `$HOME/.config` only otherwise. An explicit `GOENV` in the env wins outright. Card 11 builds the sent env from `gateEnv(os.Environ(), hubEnv)` (`internal/gatecli/run.go:173-181`), so the caller's session values go through. The setting then resolves to a path from the caller's machine, not to the run's `home`.
2. **MEDIUM**, card 4, the new prebuild clause and row: "exit 1 with its timeout flag set … when its context ended the build", and "a prebuild … under a timeout of 1 ms returns exit 1 with the timeout flag set".
   - Card 4 bounds only the commands by the timeout: "runs the commands in order … under a context bounded by the timeout". Nothing puts the prebuild under that context, so a timeout cannot end the build and the row cannot be reached as written.
   - Evidence: locally the prebuild runs under the tier's timeout context, `PrebuildLym(ctx, …)` followed by `if ctx.Err() != nil { return 1 … }` (`internal/gatecli/tierrun.go:587-591`). Card 4's `RunAttempt` bullets never say the prebuild shares the bounded context.
3. **LOW**, card 11 `TestRunFarmAttempt` row, "a tier env holding `-trimpath` returns the trimpath note".
   - `trimpathLine` reads only the `GOFLAGS=` entry and looks for a `trimpath` field in it (`internal/gatecli/tiers.go:554-568`). A bare `-trimpath` elsewhere in the env yields no note, so the row should say a `GOFLAGS` entry holding `-trimpath`.

Claims I checked that hold:
- **Card 6, env and process cap:** the process cap keys on the `LYM_GATE_TEST_PID=` entry (`processcap.go:94-101`, `watchdog.go:25`). `LYM_GATE_SLOT` is `gateslot.InheritEnv` (`pool.go:27`).
- **Card 6, nested call:** a nested call on the bare `git init` tree resolves as outside every hub. `CodeLocation` returns a non-weft location unchanged and `BoardLymPresent` is false (`run.go:847-861`, `weftwiring.go:49-58`).
- **Card 7, kill path:** `PIDsWithEnv` takes a whole `NAME=value` entry (`envmarker_linux.go:12-17`). Each tier command runs in a group of its own (`tied_linux.go:19`).
- **Card 9:** `State.TokenSHA256` exists (`state.go:43-44`).
- **Card 3:** the `-ldflags`-under-`-trimpath` fact holds (Go's `load/pkg.go:2424-2431`). `LYM_PREBUILT_LYM` is the prebuilt variable (`pool.go:32`).
- **Card 11:** the run-marker, session-cap-key and `ctx.Err()` claims match `run.go:181` and `tierrun.go:589-592, 639-643`.

Tool calls:
- One Bash call read `trimpathLine`, `envOverrideLine`, `runMarker`, `PIDsWithEnv`, the farmlisten `State` token field, the `InheritEnv` value and `resolveHub`. My context lacked their bodies or signatures.
- One Bash call read `fabricengine.CodeLocation`. I needed it to check card 6's claim that a nested call on the farm runs unslotted, and my context did not hold it.
