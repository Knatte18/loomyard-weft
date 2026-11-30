---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/doc.go:100
    summary: New comments name the config key bare as test_cache instead of in full as gate.tiers.<tier>.test_cache, against PATTERN-config-key-names.
    fix: "Write the key in full as `gate.tiers.<tier>.test_cache` in three comments: internal/gateslot/doc.go:100 (\"A Tier's `test_cache: true` lets...\" becomes \"A Tier's `gate.tiers.<tier>.test_cache: true` lets...\"), internal/gateslot/doc.go:49 (\"a tier with `test_cache` opens it\" becomes \"a tier with `gate.tiers.<tier>.test_cache` opens it\") and internal/gatecli/tierrun.go:204 (\"A tier without test_cache\" becomes \"A tier without `gate.tiers.<tier>.test_cache`\"). internal/gatecli/doc.go:597 already uses this form."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/pool.go:512
    summary: TierEnv picks the caching flag from TestCache alone, so a --no-carry or --copies run of a caching tier replays cached results and starts no test binary, breaking the hardening call's promise of a live run.
    fix: "In TierEnv (internal/gateslot/pool.go:512), give TierCacheKeyFlag only when `tier.TestCache && !tier.NoCarry`; `--no-carry` already sets run.tier.NoCarry (internal/gatecli/tiers.go:126). In runTierCopies (internal/gatecli/copies.go), clear `run.tier.TestCache` beside the existing `run.tier.PrebuiltLym = false` at copies.go:82, so copies always run their tests. Update the TierEnv doc comment and the test-cache paragraph of internal/gatecli/doc.go to say a `carry: false` tier, a --no-carry call and a --copies call run with `-count=1`. Add a TierEnv row to TestLeaseEnv (internal/gateslot/pool_test.go): Tier{TestCache: true, NoCarry: true} at number 0 with base [GOFLAGS=-trimpath A=1] wants [A=1 GOFLAGS=-count=1 -trimpath]. Unverified: no test covers the copies path; a copies row in the gatecli integration test is the place for one."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/gateslot/pool.go:512
    summary: A gate run started by a card Verify line or a drift step inherits HolderEnv's GOFLAGS -count=1, which follows the tier flag and wins, so test_cache silently does nothing there and the docs credit a winning -count only to the hub or the words after --.
    fix: "Choose one. (a) Accept: say in TierEnv's doc comment and in the test-cache paragraph of internal/gatecli/doc.go (line 600) that a gate run inside a non-tier slot holder's child, such as a card's Verify line or a drift step, inherits that holder's `-count=1`, which wins over the tier's flag, so it keeps no result cache. (b) Build: make the caching branch of TierEnv drop a leading TestCacheOffFlag token from the inherited GOFLAGS, the token HolderEnv (pool.go:564) places first, and add a TierEnv row with base GOFLAGS=-count=1 -p=4 -trimpath wanting GOFLAGS=-skip=^tier0$ -p=4 -trimpath; this also drops a hub's own GOFLAGS that opens with -count=1, so the doc's \"a hub's own -count still wins\" needs the same narrowing."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/tierrun.go:235
    summary: No test drives a test_cache tier through lym gate test and checks the GOFLAGS its command receives; the integration stand-in's GoFlags assertions cover only the -count=1 path.
    fix: "Add a row to the gatecli integration test that already asserts the stand-in's record.GoFlags (internal/gatecli/test_integration_test.go, near the assertions at lines 1262, 2179 and 2206): a hub tier at a number other than 0 with test_cache: true, asserting the recorded GOFLAGS opens with -skip=^tier<N>$ in place of -count=1. Unverified: the exact rest of the string; the existing rows compare against \"-count=1 -trimpath -p=3\", so the expected value is likely \"-skip=^tier<N>$ -trimpath -p=3\", which the fixer must confirm against the row it copies."
---

### [BLOCKING] Config key named bare in new comments

**Location:** `internal/gateslot/doc.go:100`, also `internal/gateslot/doc.go:49` and `internal/gatecli/tierrun.go:204`

**Issue:** `PATTERN-config-key-names` requires a config key named in a comment or doc to appear in full, `<module>.<dotted path>`.
The diff's new comments write `test_cache` bare in three places.
The neighbouring bare `carry: false` and `memory_mb` lines are an inferred convention the rule outranks;
the diff's own `internal/gatecli/doc.go:597` uses the full form.

### [MEDIUM] Hardening and copies replay cached results

**Location:** `internal/gateslot/pool.go:512`

**Issue:** `TierEnv` checks only `tier.TestCache`.
`hardenLiveArgs` (`internal/loomcli/hardenwiring.go:247`) passes `--no-carry` because a carried pass "would start no test binary and prove nothing".
`--no-carry` sets `run.tier.NoCarry` (`internal/gatecli/tiers.go:126`), but the caching flag still goes in, and copies run through `runTierCommands` (`internal/gatecli/copies.go:95`) with the same env.
A package whose binary and inputs are unchanged since an earlier pass replays `(cached)`, which the counter marks as no binary (`internal/gatecli/counters.go:420`).
Hardening then reports green without running a test.

### [MEDIUM] Inherited -count=1 turns test_cache off for card verify and drift runs

**Location:** `internal/gateslot/pool.go:512`

**Issue:** `HolderEnv` puts `-count=1` first in GOFLAGS (`pool.go:564`) for a card's Verify line (`internal/cardverify/runner.go:95`) and a drift step (`internal/driftengine/steprun.go:134`).
A `lym gate test` they start passes that GOFLAGS to `TierEnv`, which only prepends, giving `-skip=^tier0$ -count=1 -p=N -trimpath`, and the later `-count=1` wins.
Card verify is a main route for tier0 runs, so the speed-up the board entry asks for is silently lost there.
The docs (`internal/gatecli/doc.go:600`) attribute a winning `-count` only to a hub's own GOFLAGS or the words after `--`.
Whether card verify should cache is a choice, so the fix offers both.

### [LOW] Tier-command wiring of the cache flag is untested

**Location:** `internal/gatecli/tierrun.go:235`

**Issue:** `TestLeaseEnv` pins `TierEnv` itself, but no test checks that `runTierCommands` passes the run's own number and tier.
A wrong tier number, or a dropped `run.tier`, would pass every test in the range.

## Rejected

- code-tests' LOW finding asking for a real `go test` boundary test of cache reuse: it would pin the Go toolchain's own behaviour, which `cmd/go/internal/test/test.go:1848` already shows (`-test.skip` is cacheable and part of the test's arguments), and the board entry defers measuring reuse to operation after landing.
- The refusal's trailing "or no test_cache" (`internal/gateslot/tiers.go:293`): the `refuse` helper already opens the message with the full key name, and the tail follows the established "or no filter" form of the sibling refusal.
- Leaving `test_cache` out of the green fingerprint: a pass is the same pass whether `go test` ran or replayed it, and carry already depends on the tree.
- The `-skip` flag leaking into children's GOFLAGS: `go build` and `go vet` ignore a GOFLAGS flag they do not know (`cmd/go/internal/base/goflags.go`), and a nested caching tier's arguments still differ from a top-level run's, so cache entries stay separate.
- Scope: every change traces to the board entry's Idea; turning the key on for tier0 and measuring cache growth are hub config and operation, which the committed diff cannot carry.
