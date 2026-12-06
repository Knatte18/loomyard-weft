```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens, covering the tests of this diff.

**Per critical behaviour, the test that pins it**

1. `lym config` of a module other than area stays refused from a host shell over an area hub. This guards the closed area. Pinned by `TestAreaCLI/TheSwitchAloneIsSetFromAHostShellOverAStoppedAreaHub`, which checks that `config gate --set budget=1` is refused (`internal/areacli/cli_test.go:195`, diff piece 003 line 195).
2. `lym config area --set enabled=…` runs from a host shell over a stopped area hub. Pinned by the same subtest's `mustRun` (`cli_test.go:196`).
3. `lym beam start` from a host shell over a running area hub runs inside the area and never on the host. A host-side run would read and run git over an agent-written hub. Not pinned; see finding 1.
4. The supervisor refuses a slug that reads as a flag, so no hidden flag gets in. Pinned by the `ASlugThatReadsAsAFlag` row of `TestBeamStartArgv` (`internal/areaengine/supervisor_test.go:276`).
5. The host reads the output file under the hub without following a link, through `OpenRegularBeneath` in `relayEnvelope`. No test pins it; see finding 2.
6. The launcher opens the output file with no link followed (`startProcess`). Not critical: the launcher runs inside the area, so a link reaches only what the area grants. No test, and that is no finding.
7. The idle area-file warning. It is wording and logging only, not critical. No test, and that is no finding.
8. A relayed success envelope gives exit 0. A break would misreport the exit code but loses no data, so it is not critical. Untested, and that is no finding.

**Narrow-test check**

- `TestBeamStartArgv` is one tier-0 table test, with one row per case.
- The two new CLI cases are subtests inside the existing broad tests `TestAreaCLI` and `TestArea`.
- The new entry in `unboundedWaitFiles` extends the existing scan.

None of these is a redundant or narrow test that a broad one should hold.

**Findings**

1. MEDIUM, design. `internal/areacli/area_test.go:1420`, `TestArea/ABeamStartFromAHostShellRelaysTheRunInsideTheArea`.
   - Summary: the assertion cannot tell the relay inside the area from a host-side fallthrough, so a regression that runs `lym beam start` on the host over an area hub passes.
   - Evidence: the subtest wants only the substrings "lym beam" and "no-such-beam". Its comment says the guard would otherwise name the hub server. But `beam start` is now in `exemptInvocations` (`internal/areacli/guard.go:255`), so `cmd/lym/main.go:258` installs no hub guard for it. If `BeamStartFromHost` answered `ran=false`, the host-side `start` would resolve the location (`internal/beamcli/cli.go:539`) and refuse the unknown slug with `lym beam start: …` (`cli.go:450`/`454`), which holds the same substrings.
   - Fix: assert something only the inside run produces. For example, the `beam-start-&lt;worktree&gt;.json` output file under `areaengine.HubAreaDir` exists and holds the relayed envelope, or the launcher logged the start.

2. LOW, design. `internal/areacli/beamstart.go:161`, `relayEnvelope`.
   - Summary: no test fails if the host-side read of the agent-written output file stops refusing links, for example if it changed to `os.Open`.
   - Evidence: tests cover `OpenBeneath` (`internal/areaengine/openbeneath_linux_test.go:16`), but no test covers `OpenRegularBeneath` or `relayEnvelope`; a grep found no test reference to either. The TestArea subtest drives only a regular file.

No throwaway repositories created.

Tool calls:
1. Grepped test files for `IsExemptCommand`/`RootCheck`, `startProcess`, `relayEnvelope`/`BeamStartOutput`/the warning, and the area rig's `refuses`, to find which tests reach the changed code; the manifest named no tests beyond the diff.
2. Grepped the area rig's `refuses` helper and the tests of `OpenBeneath`/`OpenRegularBeneath`, to judge the link-refusal coverage; the manifest held only `cli_test.go`'s helper.
3. Grepped the refusal text of `beamcli`'s `startTargets` and `actingLocation`, to check whether a host-side fallthrough yields the same substrings the new subtest asserts; the manifest held only the start command's `RunE`.
