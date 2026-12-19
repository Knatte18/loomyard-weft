## Goal

```markdown
## Finding

On Neve, a native Kubuntu laptop, `lym peer start` in own-user mode wrote and enabled both units and started the peer service.
The own-user farm server then failed its start probe with two WSL-only demands:

- `/proc/swaps lists the swap /swapfile; way forward: set swap=0 under [wsl2] in the Windows user's .wslconfig ...`
- `/etc/wsl.conf lacks [interop] enabled=false, so Windows interop stays on; way forward: add enabled=false under [interop] ...`

`farmserve.ProbeMachine` in `lymnet/farmserve/probe.go` joins `probeSwaps`, `probeInterop` and `probeWindowsDrives` unconditionally,
while `internal/peercli/start.go` already knows whether it runs in WSL through `wslDistro`.

## Change

- Run the interop and Windows-drive probes only in a WSL distribution; a machine with no WSL settings file passes them.
- On native Linux the swap probe either names a Linux way forward (`swapoff` and the fstab line) or is dropped,
  decided from why the probe exists: a run's files live in memory and must not reach a swap file.
  Record the choice as a decision.
- Prove it with rows in the probe's existing table test: a native Linux machine with swap and no `/etc/wsl.conf`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-c9700c -->
- Ruled by arbiter on 2026-12-19, on finding F1, at round 1 at Code-Bouncer of run farm-probe-wsl-only-on-wsl: Accept the rebuilt lymnet/testkit/farmkit/probes/septim-osrelease byte for byte as it stands (one line, 6.6.87.2-microsoft-standard-WSL2), marked as rebuilt. The fixer corrects only its entry in lymnet/testkit/farmkit/probes/sources.yaml. Set date to 2026-12-19. Replace command with a statement that no command ran and that the file was rebuilt by hand from the kernel release in the version lines of the septim-mounts and septim-wsl.conf entries. Keep machine and version. Keep a note saying it is rebuilt, not recorded, and that the operator recorded that version on Septim on 2026-11-29. No other file changes for F1.
  Follow-up work outside the run, filed as the board note farm-probe-wsl-o-followup-c9700c (Record Septim's kernel release from the real machine).
<!-- /lym:ruling arbiter-r1-c9700c -->
