---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: design
    location: internal/gateslot/pool.go:512
    summary: "A gate run inside a non-tier slot holder's child, such as a card's Verify line (internal/cardverify/runner.go:95) or a drift step (internal/driftengine/steprun.go:134), keeps HolderEnv's leading -count=1 whenever the tier's env sets no GOFLAGS of its own, so test_cache does nothing there; and neither TierEnv's doc nor internal/gatecli/doc.go says so."
    fix: "In TierEnv (internal/gateslot/pool.go:512), on the caching branch only, drop the first field of the inherited GOFLAGS value when it equals TestCacheOffFlag before prepending TierCacheKeyFlag(number). HolderEnv (pool.go:564) places TestCacheOffFlag first, and gatecli's runTierCommands (internal/gatecli/tierrun.go:224) builds env as the inherited environment followed by renderTierEnv(run.tier), so the last GOFLAGS entry is the holder's whenever the tier's env has none. Keep WithTestCacheOff and the non-caching branch unchanged. Add a TierEnv row to TestLeaseEnv (internal/gateslot/pool_test.go, beside the existing TierEnv rows): base []string{\"GOFLAGS=-count=1 -p=4 -trimpath\", \"A=1\"}, number 0, Tier{TestCache: true}, want []string{\"A=1\", \"GOFLAGS=-skip=^tier0$ -p=4 -trimpath\"}. Then fix the docs: in TierEnv's doc comment, say a caching tier drops a leading TestCacheOffFlag from the inherited GOFLAGS, the one a slot holder's child gets; in the test-cache paragraph of internal/gatecli/doc.go, narrow \"A hub's own `-count` in GOFLAGS, or one in the words after `--`, still wins\" to say a leading `-count=1` in the inherited GOFLAGS, such as a slot holder's, does not, while any later `-count` in GOFLAGS or one after `--` still wins. Unverified: whether the new TierEnv row fails against the current code; by reading withLeadingGoFlag it would yield GOFLAGS=-skip=^tier0$ -count=1 -p=4 -trimpath, so it should."
prior:
  - id: F1
    status: resolved
    answer: "Every new comment in internal/gateslot and internal/gatecli now names the key in full as `gate.tiers.<tier>.test_cache` (gateslot/doc.go, gatecli/tierrun.go, gatecli/doc.go); `carry` and `reuse` are named in full too."
  - id: F2
    status: resolved
    answer: "TierEnv now caches only with TestCache and without NoCarry, and runTierCommands clears TestCache for a manual tier, the billed tier and every run of a call with runsLive (--no-carry, --copies, a gate key with reuse false). Copies reach runTierCommands with copyRequest, a copy of the request that keeps runsLive; the guard step passes through runTierCommands too. Hardening's live call carries --no-carry (internal/loomcli/hardenwiring.go:249). The new scenario test drives each of these paths and passed when run here."
  - id: F3
    status: open
  - id: F4
    status: resolved
    answer: "TestGateTest_Scenario's new subtest drives tier6 with test_cache and env GOFLAGS=-trimpath through lym gate test and compares the stand-in's recorded GOFLAGS to the literal -skip=^tier6$ -trimpath; it passed under lym gate test --tier 1."
---

### [MEDIUM] A slot holder's child still runs a caching tier with -count=1

**Location:** `internal/gateslot/pool.go:512`

**Issue:** HolderEnv opens a non-tier slot holder child's GOFLAGS with `-count=1`.
A `lym gate test` started there, from a card's Verify line or a drift step, builds its tier env as the inherited environment followed by the tier's own env.
When the tier's env sets GOFLAGS, that value replaces the inherited one and the cache works;
this hub's tiers all set GOFLAGS, so here the cache works.
When the tier's env sets none, TierEnv prepends `-skip=^tier<N>$` to the holder's `-count=1 ... -p=N -trimpath`, the later `-count=1` wins, and `test_cache` does nothing.
The parent ruled this in scope, so the class moves from `decision` to `design`.
The code is unchanged since round 1, and the docs still credit a winning `-count` only to the hub's own GOFLAGS or the words after `--`.

## Rejected

- `internal/gateslot/template.yaml`: the new `test_cache` text names `carry: false` and `reuse: false` bare. The template describes its own keys relative to itself throughout, the pre-existing `reuse: false` line included, and the key-name enforcement test scans Go string literals only, so I don't count this as a `PATTERN-config-key-names` violation.
- The `TestCacheOffFlag` doc comment (`internal/gateslot/pool.go:490`) says the gate leaves the flag out for every tier with TestCache and without NoCarry. That misses the manual-tier, billed-tier and live-call runs that gatecli also forces to `-count=1`. It is a LOW doc gap, and an incremental round may raise only BLOCKING findings, so it is not raised here.
- `_lym/landing/summary.md` still says a caching tier's command "then runs without `-count=1`" with no exceptions. It also doesn't mention the live-run cases (carry false, manual, billed, --no-carry, --copies, reuse false) or the new scenario test. The file is not in the changes list and the gap is not BLOCKING, so it is not raised here; the description needs updating before landing.
- Cached packages under `go test -json`: the counter marks a `(cached)` package as having no binary only for launch timing. Test run events are still replayed, so the "package ran no test" check is not falsely tripped. No finding.
