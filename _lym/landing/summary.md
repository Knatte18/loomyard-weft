# Run internal/farmlive's tests at release, not on every change

`internal/farmlive` tests install, update, release probes and the peer service with a built `lym`.
Its tests import `internal/testkit/lymbin`, so the impacted set holds it for nearly every change,
and it is the costliest package in tier1.
`lym gate report` on 2026-12-19 measures about 87 CPU seconds there, 46 seconds of it asleep.
Its tests matter when a release goes out, not on each change.

## What changes

- **farmlive's tests move to tier5.**
  Every tier1 and tier2 test of `internal/farmlive` now opens with `tiergate.Require(t, 5)`.
  No test is dropped or replaced.
- **A tier can watch paths.**
  A tier may set `gate.tiers.<tier>.watch_paths`, glob patterns matched as `gate.inert_paths` patterns match.
  A gate key of scope `card`, `diff` or `own` runs such a tier whole when the diff from the merge base with the parent
  branch, untracked files included, touches a matched file, and runs no test of it otherwise.
  It also runs whole when that diff cannot be read, under `--no-carry` and with the tier's `carry: false`.
  A key of scope `all`, explicit targets and a call without `--gate` run it as any other tier.
  Loading the config refuses a malformed pattern.
- **The deploy runs the release tests before it signs.**
  On a machine with a release key, a production deploy by `tools/deploy` runs `lym gate test --wait --gate release` with the `lym` it just
  installed.
  When that call fails, `lym` stays installed and no release is written.
  The config template leaves the `release` key out, so a hub that signs releases declares it.

## Design decisions

- A configured path list decides when tier5 runs, rather than the impacted set,
  which reaches farmlive from almost any change through `lymbin`.
- Finalize does not list tier5.
  A farm change is proved by the earlier gate runs when it touches a watched path, and again at release.
  A change that breaks the farm through a path the patterns miss fails first at the next release.
- The .NET crash-report test drops its `//lym:only upkeep` marker, since the `upkeep` key does not list tier5.
  It runs at a gate key whose change touches a watched path, or under `--no-carry`,
  which is accepted because a farm change must be proved before it lands.

## To do after landing

The change holds code only.
Apply these to the hub's `gate.yaml` from the prime, with the `lym` built from the landing:

- `tiers.tier5`:
  - `manual: true`, `prebuilt_lym: true`, `parallel: 4`, `timeout_min: 30`, `counter: go-json`, `all_targets: ./...`
  - `command: go test -json {test_targets} {args}`
  - `env`: `LYM_TEST_TIER: "5"`, `GOFLAGS: '-trimpath -p={parallel} -timeout=20m -parallel=12'`, `GOMAXPROCS: "4"`
  - `watch_paths` covering `internal/farmlive`, the `lymnet` farm, release and peer packages and their test kits,
    `internal/peercli`, `internal/netstate`, `internal/machinecli`, `internal/testkit/lymbin` and `tools/deploy`
- `gates.release`: `{tiers: [5], scope: all}`
- tier 5 added to `gates.batch`, `webster-fix`, `darn-write`, `code-burler-fix` and `harden-burler-fix`,
  and to no other key.

Until then no key runs farmlive's tier5 tests, and a deploy on a machine with a release key writes no release.
A revert after this needs the same config entries removed.

## To check by hand

- Check that the gate keys listing tier5 can run the .NET crash-report test in
  `internal/farmlive/crashreport_integration_linux_test.go`: it builds a real .NET project, and such tests otherwise run
  only at `upkeep`.
- Once the config is applied, run `lym gate test --tier 5`, and a production deploy with a release key,
  to see the release tests run before the signing.
- Gate times after the change are not measured.
  Before it, the `finalize` key's tier2 runs, which cover tier1, took these medians on 2026-12-18 and 19:
  147 s wall and 780 CPU seconds over the diff, and 167 s wall and 906 CPU seconds over the whole tree.
  Compare them with `lym gate report` once the config is applied.

## Merge danger

**Door:** two-way
**Blast radius:** gate
