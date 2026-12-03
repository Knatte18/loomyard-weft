# Gate: say why a --host farm tier run stays on this machine

`lym gate test --host farm` on a tier with `gate.tiers.<tier>.shared_build` set ran on the caller's machine and printed nothing to say so.
The farm routing check returned a bare yes or no, so the run loop had no reason to show.

## What changes

- `farmRoute` in `internal/gatecli/farmroute.go` becomes `farmBar`, which returns why a tier run may not go to the farm, or `""` when it may.
  Each rule it already applied now has its own reason, naming the config key in full where one decides, for example
  `gate.tiers.tier0.shared_build is true, and the shared build runs on this machine alone`.
  The rules themselves are unchanged.
- `runGreenAware` in `internal/gatecli/run.go` prints `gate test: <tier> runs on this machine, not the farm: <reason>`
  when the call's `--host` or `beam.gate_host` names the farm and the reason is non-empty.
  This is the same line a farm that cannot take the run already prints, so a reader sees one form for every local fallback.
- `internal/gatecli/keynames.go` gains the tier leaves the reasons cite: `counter`, `results`, `shared_build` and `farm`.
- The package doc states the new line.

## Design decisions

- **Notice, not refusal.** A refusal of `--host farm` on a tier the farm cannot take would fail every call of a .NET hub whose `beam.gate_host` is `farm`, since all its tiers share one build today.
  The call still runs its tiers, and now says where and why.
- **Printed only when the farm is asked for.** Under `auto` a local run is the normal outcome, so the line would be noise there.
  The check reads `--host` as well as the resolved host, so a `--host farm` call on a hub with `gate.farm.enabled` false also gets the line.
- **Run records unchanged.** A local run's record leaves `host` empty, which `RunRecord.HostOr` already reads as the caller's machine.
- **No shared build on the farm.** Running a shared build on the farm for a .NET hub needs the farm to build the tree before the tier, which is a change to what the farm runs, not to routing.
  It is left out of this change.

## Tests

`TestFarmBar` in `internal/gatecli/farmroute_test.go` replaces `TestFarmRoute` and asserts the exact reason for each rule.
It adds rows for a shared-build tier under `--host farm`, a tier with a memory cap, a tier with another counter, and a hub with the farm off or no listen address.

## Merge danger

**Door:** two-way
**Blast radius:** gate
