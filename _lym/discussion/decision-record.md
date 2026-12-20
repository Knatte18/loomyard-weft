## Goal

```markdown
## Why

The farm RAM root is a tmpfs of a fixed size, `FarmRAMRootSize = "16g"` in `lymnet/netdirs/farmnames.go`.
On septim it shares WSL memory with the test processes of twelve slots, and when its free space falls under the 4096 MB floor the farm takes no new run until a trim lifts it.
On 2026-12-19 the farm held new runs with 1507 MB free in the root while its slots were busy, so RAM, not slots, capped the farm.
Septim has 64 GB of physical RAM, far more than its WSL uses.

## Scope

- Size the RAM root from the memory the farm machine has, read at mount time, instead of a fixed constant:
  what is left after the slots need for their test processes, with the current 16 GB as the least.
- Let the operator override the size per machine through a peer or farm setting, read where the mount is made.
- Mount the root again at that size when the setting or the machine memory changes, without the operator running a setup script by hand where lym can do it on its own.
- The Windows setup text in `lymnet/peerengine/windowssetup.go` names the WSL memory it needs for the size and slots it sets up, so a Windows peer gets a `.wslconfig` that fits.

## Done when

- A farm on a machine with more memory mounts a larger root, and the gate status names the root size beside its free space.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F10 (class decision, severity LOW, open in rounds 1)
  - F2 (class consistency, severity BLOCKING, open in rounds 1)
  - merge-danger-understates-wslconfig-rewrite (class consistency, severity MEDIUM, open in rounds 1)
  - ram-root-set-size-no-upper-bound (class design, severity MEDIUM, open in rounds 1)
  - step1-can-lower-wsl-memory (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-a9f4dd -->
- Ruled by arbiter on 2026-12-20, on finding F10, at round 1 at Code-Bouncer of run farm-ram-root-from-memory: Keep the ram-root set form refusing neither in a tent nor under a strand, with no code or doc change. It grants no peer access, its size is bounded by the machine's memory, and internal/peercli/doc.go already lists it among the verbs that grant nothing and refuse neither.
<!-- /lym:ruling arbiter-r1-a9f4dd -->
