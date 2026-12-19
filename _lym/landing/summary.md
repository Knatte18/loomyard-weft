# Run internal/farmlive's tests at release, not on every change

`internal/farmlive` tests install, update, release probes and the peer service with a built `lym`.
Its tests import `internal/testkit/lymbin`, so the impacted set holds it for nearly every change,
and it is the costliest package in its tier: `lym gate report` measures about 87 CPU seconds at tier1, 46 of them asleep,
and 98.5 CPU seconds at tier2.
Its tests matter when a release goes out, not on each change.

## What changes

- **farmlive's tests move to tier5.**
  Every tier1 and tier2 test of `internal/farmlive` now opens with `tiergate.Require(t, 5)`.
  No test is dropped or replaced; the tier3 test stays where it was.
- **A tier can watch paths.**
  A tier may set `gate.tiers.<tier>.watch_paths`, glob patterns matched as `gate.inert_paths` patterns match.
  A gate key of scope `card`, `diff` or `own` runs such a tier whole when the change, the diff from the merge base with the parent branch, touches a matched file,
  and runs no test of it otherwise.
  A change that cannot be read runs it whole.
  A key of scope `all`, explicit targets and a call without `--gate` run it as any other tier.
  `gatecore.WatchPathsShares` decides the share; `gatecli`'s `withWatchPathTiers` reads the change and applies it after every computed, `--base` and `--card` scope.
  The load refuses a malformed pattern.
- **The deploy runs the release tests before it signs.**
  On a machine with a release key, `tools/deploy` runs `lym gate test --wait --gate release` with the `lym` it just installed, in the checkout it deploys.
  When that call fails it writes no release and starts no listener, reporting that `lym` is installed and no release is written.
  `gateslot.ReleaseGateKey` names the key; the template leaves it out, so a hub that signs releases declares it.

## Design decisions

- The tier is chosen by a path list in config rather than by the impacted set.
  The impacted set reaches farmlive from almost any change through `lymbin`, which is the cost this change removes,
  and a key of scope `own` never reaches it from a change to the farm code it tests.
- Finalize does not list tier5, so it never runs these tests; a farm change is proved at the task's own gates when it touches a watched path, and at release.
- The crash-report test drops its `//lym:only upkeep` marker.
  The upkeep key refuses a marked test of a manual tier it does not list, and tier5 already keeps the test out of every task gate.
  `PATTERN-test-speed` now exempts a tier5 .NET test from the upkeep rule.
- The hub's `gate.yaml` changes follow the landing, applied from the prime with the landing's build, since the installed `lym` would not accept the new key:
  - `tiers.tier5`: `manual: true`, `prebuilt_lym: true`, `LYM_TEST_TIER: "5"`, command `go test -json {test_targets} {args}`, and `watch_paths` naming `internal/farmlive`, the `lymnet` farm, release and peer packages and their test kits, `internal/peercli`, `internal/netstate`, `internal/machinecli`, `internal/testkit/lymbin` and `tools/deploy`;
  - `gates.release`: `{tiers: [5], scope: all}`;
  - tier 5 added to `gates.batch`, `webster-fix`, `darn-write`, `code-burler-fix` and `harden-burler-fix`, and to no key of scope `all`.
  Until then no key runs farmlive's tests, and a deploy with a release key refuses to sign.

## To check by hand

- Before figures, from `lym gate report`: the finalize key's tier2 runs, which cover tier1, take a median of 168 s wall and 788 CPU seconds over the diff, and 209 s wall and 905 CPU seconds over the whole tree.
  The after figures are taken once the config above is applied.
- Run `lym gate test --tier 5` once the tier is declared, and a production deploy with a release key, to see the release key's call run before the signing.
- No test of this change has been run before handoff.

## Merge danger

**Door:** two-way
**Blast radius:** gate
