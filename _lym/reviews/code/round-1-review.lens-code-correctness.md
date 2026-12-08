```yaml
lens: code-correctness
outcome: reported
```

Fork reviewer for the code-correctness lens: I traced each function and branch the diff adds or changes with a concrete input.

**What I checked:**

1. `areaengine.CheckConfinement`: no input. It always returns an error naming tenter and `lym config area --set enabled=false`. Correct.
2. `areacli.start`, area file valid and machine-id grant on. It writes the machine id (idempotent), creates the area's write dirs, and `hostGeometry` creates the lym temp root and Claude account dir. `checkStartInputs` passes, then `CheckConfinement` refuses. That happens before `bootLiveSupervisor`, the scope check, `prepareStart` and `spawnSupervisor`. So no supervisor record, area registry entry or creel cleanup is left behind. What remains is a few private directories that were created before this change too, and no later host start reads them. Correct.
3. `areacli.start` with the area file broken (home write row, missing row): it refuses at `checkStartInputs` before `CheckConfinement`, as the summary claims. Correct.
4. `BeamStartFromHost` → `beamStartInArea` → `start` refuses: returns 1 and the error, and never dials the supervisor. Correct.
5. `superviseCmd` run by hand: `awaitRelease` refuses with no pipe, and only `start` makes that pipe, which it now never reaches. Correct.
6. `grants.checkGrant`:
   - Empty access: refused, listing `[connect exec ioctl read write]`, the same order the old sorted map keys gave.
   - Unknown name `"x"`: refused.
   - Correct.
7. `PathGrant.Writes` and `Executes` with `["read","write","ioctl"]`: `Writes` is true and `Executes` false, the same as the old masks. Old `write` never carried the execute bit and old `exec` never the write bit. No consumer reads the read bits `write` used to carry. Correct.
8. `AreaWriteDirs` with a grant of `["read"]` only: skipped, as before. Correct.
9. `resolvePathGrants`: `slices.Clone(grant.Access)`, so nothing aliases the config's slice. Correct.
10. `ServeLauncher` and `startLauncher`: the supervisor sends one JSON string, the hub root, and the launcher decodes one string. The protocol matches, and an encode failure kills the child and closes the connection. Correct.
11. `enterAttachScope` and `becomeAttachClient`: the answer no longer carries rules, and the client goes straight to tmux. Correct.
12. `describeArea` with no config path grants: `path_grants` is `[]`, not null, and `confinement` is the refusal text. It reads `geom.Grants` only. **Finding 1.**
13. `hubgeom.RefuseSpawnOutsideArea`, `outside` branch: correct when the area file exists and `area.enabled` is on. Wrong when `IsAreaHub` is true only because a scope still holds a process while the file is gone or `area.enabled` is off. **Finding 2.**
14. `refuseBootWithoutAreaFile`: on with no file, it says turn the area off. Correct.
15. `refuseBootOutsideArea`: same gap as item 13. **Finding 2.**
16. `shuttleengine` `launch`, `relaunchForReprompt`, `relaunchUnderAccount` and `Open`: each `engine.Prepare` error keeps the caller's own wrap, the same strings as before. `Open`'s removed block was its only extra error path. Correct.
17. machinecost reading an older report that still holds `landlock_abi`, `landlock` and `landlock_rules`: `json.Unmarshal` without `DisallowUnknownFields` ignores them (`tools/machinecost/report.go:116`). Correct.
18. `TestAreaCLI/StartRefusesWhileTheConfinementLivesInTenter`: the cleanup of the earlier subtest restores the valid area file, so start reaches `CheckConfinement`. The message holds "confinement lives in tenter" and "--set enabled=false". Correct.
19. `go build`, `go vet` and `gofmt` on the changed packages: clean.

**Findings:**

- **Finding 1.**
  - Severity: LOW
  - Class: design
  - Location: `internal/areacli/show.go:72-74`
  - Summary: `lym area show` now prints only the config grant list's resolved path grants. The area file's read, write, exec and connect rows are gone from its output. So are the grants lym derives: the hub root, area root, Go caches, Claude account dir, ssh agent socket and supervisor socket. The old `rules` output listed all of them. `docs/area-contract.md:28` still says show "prints every path grant as the machine resolves it", and the same page says lym derives grants and that file rows add paths.
  - Evidence: `internal/areacli/show.go:72-74` loops over `geom.Grants` only. `internal/areaengine/startchecks.go:50` shows `Geometry.Grants` holds only the config's path grants.
- **Finding 2.**
  - Severity: LOW
  - Class: design
  - Location: `internal/hubgeom/areaboot.go:94-96` and `:169-171`
  - Summary: when `IsAreaHub` is true only because a scope of the area still holds a process, the refusal says the hub "runs in an area". Its way forward, through `CheckConfinement`, is to turn `area.enabled` off, but `area.enabled` is already off or the area file is gone, so that step changes nothing. The working way forward in that state is `lym area stop`, which `areacli.HubRefusal` gives for the same state (`internal/areacli/guard.go:151-153`).
  - Evidence: `internal/areaengine/inside.go:126-144` (`IsAreaHub` true from held scopes when `AreaOn` is false) and `internal/hubgeom/areaboot.go:94-96, 169-171`.

**Tool calls:**

1. Read `internal/areacli/cli_test.go:255-300` and grepped `tools/machinecost` for its report decode. My context lacked the earlier subtest's restore of the area file and how machinecost decodes an old report.

I created no throwaway repositories.
