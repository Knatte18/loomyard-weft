# Decide gatecli's non-farm rules in gatecore and share its live test rigs

The decisions of `lym gate test` outside the farm move out of `internal/gatecli` into a new package, `internal/gatecore`.
`internal/gatecore` imports only the standard library and does no I/O.
Each decision is a function from a plain facts struct to a result, and its tests are tier0 table rows that build their facts by hand.
`internal/gatecli` still resolves the hub and runs git and `go list`.
It builds the facts, calls the decision and prints or acts on the result.
Behaviour is meant to stay the same: the refusal and stderr texts move with their rules, byte for byte.

The aim is faster tests for `internal/gatecli`.
Its non-farm integration files drove these decisions through live hubs: 33 tier1 tests, each building its own hub.

## What moves

- **Scope** (`gatecore/scope.go`, `guards.go`, `marked.go`):
  - the grouping of a diff scope's tiers by base;
  - the inert, none-scoper, `--tier0-base` and `diff_only` shares;
  - the fold of the base groups into one scope;
  - the `gate.risk` widening and narrowing;
  - the card and batch keys' own tiers, listed packages and left-out guard tests;
  - the `//lym:only` partition and the marked key's refusals;
  - the guard-scan refusal and the card id match.
- **Runs** (`gatecore/run.go`, `green.go`, `status.go`):
  - whether a tier starts its tests;
  - when the green record opens, reuses a pass, records a pass and which entry the pass writes;
  - when a pass carries over an inert-only change;
  - the timeout and signal exits, and a run's forced exit and outcome;
  - the shared build's plan across tiers;
  - the call kind, the slot-acquire outcome and the guard step's arguments;
  - the `lym gate status` envelopes.
- **Detached calls** (`gatecore/detach.go`, `detachrun.go`):
  - whether a call is capped and where it runs, and the keep-warm cap;
  - the key-lock and claim waits;
  - join versus supersede, the stray line kill and runner registration;
  - the going answer and its phase text, and the replay exit;
  - the lease deadline and lapse, the call exit, and a card line's exit and phase.

`docs/overview.md` and `pattern/PATTERN-leaf-packages.md` list `internal/gatecore` and its import rule.
`tierrun.go` shrinks from 1089 to 1065 lines, and its file-length ratchet entry follows it down.

## What the tests do

- `scopes_integration_test.go`, `test_integration_test.go` and `detachfront_integration_test.go` keep only what a live rig shows:
  - process starts and exit codes, and real git diffs and `go list`;
  - slots taken and freed, run records, and stand-in invocation order and directories;
  - timeouts, orphans and signals leaving no process or slot, and the real `go test` and `go vet` failures;
  - the watchdog, the detached runner outliving its front, and lease abandonment;
  - the card line group kill and the pair's runner registration.
- The kept flows run as sequential steps over one shared hub per file where they do not interfere.
  The three files go from 33 test functions to 9, and from one hub per test to one per kept test.
- Steps whose decisions moved became rows in `internal/gatecore`.
  Steps an existing tier0 test already covered were dropped, among them `TestPlanTierRuns`, `TestGreenRecord`, `TestCallFailures`, `TestRetryTier`, `TestJoinable`, `TestChooseCap` and `TestLongWait`.
- `TestGoJSONCounter_MarksTheFailureOfAKilledTestBinary` became a `TestCounters` row over a `signal: killed` stream.
- The shared detach rig marks its tier0 `carry: false`.
  Without it, a step's call on a tree an earlier step passed on reuses that pass instead of starting a runner.
- `TestFarmListenAuthenticatesTheFarm` already drives the truncated-token and non-hex-token listen refusals on the base, so it is unchanged.

## Speed

`lym gate test --wait --no-carry --host local --tier <n> ./internal/gatecli -- -count=1 -v`, two runs per tier on one host.
The base side ran on a checkout whose `internal/gatecli` and `internal/farmcore` match this change's parent.
The figures are the package's `go test` times in seconds.

| Tier | Base | This change |
|---|---|---|
| tier1 | 64.9, 106.6 | 58.2, 41.3 |
| tier2 | 143.2, 105.5 | 103.2, 63.7 |

- Both tiers' runs passed on this change.
  On the base, one tier1 run failed `TestGateTest_DetachedRun_FrontLifeCycle`, and one tier2 run failed two farm tests.
- The non-farm tests take less of the package now.
  Summed per top-level test, they took 212.6 to 311.7 s per run on the base and 79.5 to 187.1 s on this change.
- The package still misses its targets of 20 s at tier1 and 30 s at tier2.
  The farm integration tests, which this change does not touch, take most of its time: 112.7 to 348.7 s summed per run on either side.
  Their spread on a shared host is as wide as the whole gain.

## Design decisions

- `joinable`, `chooseCap`, `longWait` and `emptyTierFailure` stay in `internal/gatecli`.
  The first takes process probes it calls only when needed, the next two read `gateslot` types and the last reads source files.
- A few I/O guards in `internal/gatecli` repeat a decision's first condition, so the read behind it stays as lazy as before.
  These are the holders read of a going answer, the origin slug of a runner's registration and the ancestor and diff reads of an inert carry.
- Under a diff scope with several base groups, each group's derivation lines now print right after that group is derived.
  A later group that fails to derive therefore follows the earlier groups' lines with its refusal, which is unchanged.
- A few live checks were dropped with no tier0 row, because their decisions live outside the moved code:
  - the prebuilt `lym` export, which `internal/gaterun`'s own tests cover;
  - the hub env module's layering, which belongs to `internal/envconfig`;
  - a plan edited between a front's read and its runner's;
  - the dotnet inert-only and empty-diff build steps.

## To check by hand

- The removed integration steps are listed in this description by kind only.
  Check that the rows in `internal/gatecore/*_test.go` cover the scope, green and detach cases you rely on.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
