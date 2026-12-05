```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs, including each call failing.

**Per function or branch: the case I ran, and whether it is correct**

- `areaengine.AreaOn` (`internal/areaengine/config.go:120`):
  - Area file absent → `false, nil`, and the switch is not read. Correct.
  - A stat error other than not-existing → wrapped error. Correct.
  - Area file present → returns `Enabled`. Correct as written, but a failure here spreads; see F1 and F2.
- `areaengine.Enabled` (`config.go:108`):
  - `_bolt/_lym` absent → `FindBaseDir` reports not-initialised → falls back to the template → `false`. Correct.
  - `_lym` present, `area.yaml` absent → `OpenBeneath` returns ENOENT wrapped with `%w` (`openbeneath_linux.go:33`), which matches `fs.ErrNotExist` → template → `false`. Correct.
  - `area.yaml` is a symbolic link, a FIFO or malformed YAML → error. This fails closed for the caller, but the error names no way forward (F3).
  - Not on Linux, with the board's `_lym` present → `errors.ErrUnsupported`. Correct as documented, but see F4.
- `Proc.IsAreaHub` (`file.go:210`):
  - File present, switch on → `true`. Correct.
  - File present, switch off, no scope process → `false`. Correct.
  - Switch on, no file → `false`. Correct.
  - No file, a scope holds a process → `true`. Correct.
  - File present, switch read fails, a scope holds a process → returns the error and never consults the scope. Wrong (F1).
- `areaBoot` (`internal/hubgeom/areaboot.go:22`):
  - Inside its own area → boots through the supervisor. Correct.
  - Area hub, outside its area → refuses. Correct.
  - Not on Linux → `nil`. Correct.
  - No area file, switch on → `refuseBootWithoutAreaFile`. Correct.
  - No area file, switch off → `nil`. Correct.
  - Switch read fails → error. Correct, though with no way forward (F3).
  - The daemon-spawn counterpart does not refuse the same case (F5).
- `areaStanding` and `RefuseSpawnOutsideArea`: switch on, no area file → `outside=false`, so the dobby or creel daemon spawn is not refused (F5).
- `areacli.HubRefusal` (`guard.go:110`):
  - File present, switch off, a scope process running → refusal says the file is gone or `area.enabled` is off and points to `lym area stop`; `stop` then finds the hub through its scope. Correct.
  - File present, switch on → hub-server way forward. Correct.
- `findAreaHub` (`hub.go:72`): walking the ancestors, a directory with no area file is never read under. Correct. Any ancestor with an area file and an unreadable switch fails the whole walk (F1).
- `outsideAreaHub` and `noAreaHubRefusal` (`cli.go:85`):
  - Area file present, switch off → the refusal names `lym area init` and the `--set enabled=true` command. Correct.
  - `lym area stop` with a running area whose switch cannot be read → error, so the stop is unreachable (F1).
- `hubWithoutArea` plus `writeInitialAreaFile` (`init.go:67,91`):
  - Area file present, switch off → `FindAreaHub` answers false → `writeInitialAreaFile` refuses "already has the area file". Correct.
  - A stat error → wrapped error. Correct.
  - A file with the switch on → "already an area hub". Correct.
- `runInit`, `next` field: a plain string with the keys rendered through `KeyName`. Correct.
- `hubregistry.areaOff` (`hubregistry.go:120`):
  - `UserConfigDir` fails → error, unchanged from before. Correct.
  - A switch read error → error, which `Live`, `Record` and creel's hub directory propagate (F2).
- `areaengine.UserConfigDir` and `AreaFile`: behaviour unchanged by the refactor. Correct.
- `configcli.reportHubWrite`:
  - Write error → the `notice` key is not added. Correct.
  - Commit error → no notice. Correct.
  - Success with `WriteNotice` set → `notice` is added, and an `extra` entry may override it. Correct.
- `configcli.buildConfigLong`: only the text changed. Correct.
- `areaengine.OpenRegularBeneath` (moved): the same logic. The error prefix changed from "slack:" to "area:", which only Slack's messages see. Correct.
- `slackcli.readBeneath`, `mentionWindow` and `slackengine.readForwardingBeneath`: these call sites only changed package. Correct.

**Findings**

- **F1. MEDIUM, design.** Location: `internal/areaengine/file.go:210-216`, `Proc.IsAreaHub`.
  - If the area file exists but `area.enabled` cannot be read, `IsAreaHub` returns that error before it checks `ScopeHoldsProcess`. Examples of an unreadable switch: an agent inside the area plants a symbolic link, a FIFO or invalid YAML at `_bolt/_lym/config/area.yaml`, which the board config lets it write.
  - `FindAreaHub` therefore fails, and with it `lym area stop`, `show`, `start` and `deploy` (`internal/areacli/cli.go:82`, `stop.go:63`) and the guard's `RootCheck`.
  - So a process inside a running area can block the operator's `lym area stop`. Before this change, stopping depended only on the area file and `/proc`, which agents cannot reach.
  - Evidence: `file.go:211-213` (`if err != nil || on { return on, err }`), `config.go:112`, `hub.go:79-82`.
  - Fix: when the area file exists, treat a failed switch read as "area on" (fail closed), or consult the scope before failing.
- **F2. MEDIUM, design.** Location: `internal/hubregistry/hubregistry.go:120-126`, `areaOff`, as reached through `Live` and `Record`.
  - One hub with an area file and an unreadable `area.yaml` makes `Live` return an error for every hub on the machine (`hubregistry.go:274-276`). `Record` also reports an error on every write that walks past that hub (`hubregistry.go:143-146`). `creelcli/hubdirectory.go:196` passes the error on as well.
  - So a file one area's agents can write breaks hub listing and creel lookups for every other hub, where before only a stat of the user's config file could fail.
  - Fix: the same fail-closed reading as F1, so that a failed switch read counts as an area hub, which the registry already treats as "no read under the hub".
- **F3. LOW, design.** Location: `internal/areaengine/config.go:112`, `Enabled`.
  - The read error ("area: read area.enabled of the hub X: area: open _lym/config/area.yaml beneath X: too many levels of symbolic links") names no way forward.
  - It reaches the guard and every reed boot (`areaboot.go:35-37`), and the boot now reads the switch on every Linux hub, with or without an area file. A malformed `area.yaml` on a hub with no area therefore stops its tmux server from starting, with no hint how to recover.
  - Fix: add a way forward, for example fix or remove `_bolt/_lym/config/area.yaml` from a host shell.
- **F4. LOW, design.** Location: `internal/areaengine/config.go:120-129`, `AreaOn`, off Linux.
  - Off Linux, a hub whose area file exists and whose board's `_lym` exists makes `Enabled` return `errors.ErrUnsupported`. `hubregistry.IsAreaHub`, and through it `machinecli hubs`, creel's hub directory and `claudeengine` machine usage, then fail. Before this change such a hub simply counted as an area hub.
  - Fix: answer `false` off Linux before reading the switch, the way `areaBoot` and the guard already do.
- **F5. LOW, design.** Location: `internal/hubgeom/areaboot.go:46-53`, `RefuseSpawnOutsideArea`.
  - With the switch on and no area file, the server boot refuses, but a dobby or creel daemon spawn from outside does not, because `areaStanding` answers `outside=false`.
  - That contradicts the boot refusal's own rationale (`areaboot.go:92-93`) and the summary's claim that "the hub never starts outside an area it asks for".
  - Fix: apply the same no-file check in `RefuseSpawnOutsideArea`, or narrow the summary's claim.

**Tool calls**

1. grep of `outsideAreaHub` and `FindAreaHub` callers, plus `runStop` in `areacli/stop.go`: to confirm which area verbs depend on `IsAreaHub`. My context lacked `stop.go`, `show.go` and `deploy.go`.
2. `sed` of `hubregistry.go` lines 128-160 and 262-285 and `creelcli/hubdirectory.go` lines 185-205: to see how `IsAreaHub` errors propagate through `Record`, `Live` and creel. My context held only the call-site grep lines.

I created no throwaway repositories.
