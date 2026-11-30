---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed retry in place cannot be done: an exec.Cmd that was started cannot be started again, and runTiedChild's start would run its started callback twice. A scope check ahead of the command gives the same rule instead."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- F1: `internal/gatecli/doc.go` names `gate.tiers.<tier>.memory_mb` in full at both sites.
- F2: `runTiedChild` also returns `carriedCapKilled`.
  A tier sets `stops.memoryCap` to the new `carriedCapKillLine`, so the run fails and is never rerun.
  The build logs a Warn and writes the line to its log and to stderr; its exit code still decides it.
  `TestAKillAtTheCarriedSessionCapFailsTheShellAndIsReported` covers both shells.
  Its seam is the new `inScope` helper, which runs the test again in a real scope with a small cap; proc is not faked.
- F3: `TestAShellWhoseScopeCannotStartIsRefusedOnlyUnderACarriedCap` reaches the refusal on the tier and build routes, inside a capped scope.
  The fact the finding left unverified holds: `systemd-run` with only an unreachable bus address fails at once, and the rows passed.
- F4 (fixed differently): with a limit of 0 and no `memory.max` to keep, `runScopedPlatform` first starts a trivial scope with the command's environment (`scopeStarts`).
  When that scope fails, the command runs in place.
  The change not made is resetting `cmd` and starting it again after the failed scope, for the reason in the frontmatter.
  The F3 test's no-cap rows cover it; `memorycap.go`, both `doc.go` files and the spawn-logging exemption state the rule.
- F5: a carried cap takes the own cgroup's `memory.swap.max` (`ownMemoryLimits`); a caller's own cap keeps `MemorySwapMax=0`.
  The existing scope test also asserts the swap limit.
- F6: `scopeArgs` takes `scopeProperties`, and only `runScopedPlatform` sets the low weight.
  The weight sentences moved from `RunMemoryCapped`'s docs to `RunScopedVia`'s.
- F7: reworded the three sites in `internal/gateslot/tiers.go`, the test of the refusal text, and the same "default uncapped" wording in `internal/gateslot/template.yaml`.
- `_lym/landing/summary.md` states the new behaviour, and `lym loom validate-description` accepts it.

- Gate repair: the comment-line findings in `internal/gatecli/child.go`, `internal/gatecli/doc.go`, `internal/proc/memorycap_linux.go` and `internal/proc/memorycap_linux_test.go` are rewritten as one sentence per line.

Commits: `ac3890678` (F1 to F6), `daa73ac5a` (F7), `55d1d7022` (self-check), `42d85303c` (gate repair).

`lym gate test --tier 1` on `internal/proc`, `internal/gatecli`, `internal/gateslot` and `cmd/lym` passed before the gate repair.
The repair changes comments only; `go vet` passed on `internal/gatecli` and `internal/proc` after it.
`GOOS=windows go vet` passed on `internal/proc` and `internal/gatecli` after the round's first edits.

## Self-check

- fix-proposal, MEDIUM, the cap line's way forward misses that a pane keeps its old cap: fixed; the line now says to re-run from a session started under the raised cap.
- fix-code-correctness, LOW, the swap assertion fails on a host without swap accounting: fixed.
- fix-affected-set, BLOCKING, bare `memory_mb` in the `runTierShell` comment: fixed.
- fix-consistency, MEDIUM, `reed.pane_memory_max_mib` spelled as a literal: fixed, rendered by `configengine.KeyName` from constants in `internal/gatecli/keynames.go`.
- fix-consistency, MEDIUM, stale refusal bullet and design line in the change description: fixed.
- fix-consistency, LOW, bare `memory_mb` in the `runTierShell` comment: fixed, the same site as the fix-affected-set finding.
- fix-consistency, LOW, the `runBuild` doc comment omits the carried-cap kill: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
