```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer applied as proposed (F1, F3, F4, F9, F10, F11, F12, F13, F15).

**1. LOW. F3's skip condition (`internal/areaengine/inside_test.go`, `if tt.switchOn && runtime.GOOS != "linux" { continue }`) is too narrow.**
- Off Linux, `Enabled` fails once a board config exists, and `AreaOn` reads it whenever the area file exists.
- The row `AreaFileAndSwitchOff` has `withFile: true` and `switchOn: false`. It is not skipped, and it writes no board config.
- Its `want` is `false`. After F4, an unreadable switch answers `true, nil`.
- Where the switch cannot be read, as off Linux, that row would fail on a hub with an area file.
- Whether it fails depends on `OpenRegularBeneath` returning `ErrUnsupported` even for an absent file. I could not confirm that without a read.
- The condition should key on `tt.withFile`, which covers both rows that read the switch.

**2. LOW. F12's way forward misleads off Linux.**
- Change: `Enabled` in `internal/areaengine/config.go` now ends with `way forward: fix or remove <file> from a host shell`.
- Off Linux the cause is `errors.ErrUnsupported`, not a bad file, so "fix or remove the file" is a wrong instruction there.
- When the wrapped error already names the file, as a YAML parse or open error may, the message names it twice.

**3. LOW. F11's summary sentence is stale after F13.**
- Change: `_lym/landing/summary.md` now says "a server boot outside a running area reads it on every hub".
- F13 makes `RefuseSpawnOutsideArea` read `areaengine.Enabled` on every Linux dobby or creel daemon spawn too.
- So the switch is also read on every daemon spawn, and a malformed `area.yaml` now blocks a daemon of a hub with no area. The summary's `## What changes` does not list this.

**4. No finding on F1, F4, F9, F10 or F15.**
- F4 fails closed. Its callers (`areacli.findAreaHub`, `HubRefusal`, `hubgeom.areaStanding`, `hubregistry`) either re-read via `AreaOn` and return the error, or treat the hub as an area hub, as the review expects.
- F1, F9, F10 and F15 are text or set additions that match the code.

Throwaway repositories created: none.

Tool calls: none; my context already held every changed file.
