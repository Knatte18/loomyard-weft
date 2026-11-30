```yaml
lens: code-affected-set
outcome: reported
```

My lens was code-affected-set: what the diff's changes force outside the lines it touches. I found three affected-set members left wrong (findings 1–3 below).

**What I checked, per change**

- **`gateslot.TierEnv` replaces `WithTestCacheOff` in the tier path (`tierrun.go:235`).**
  - Callers: `runTierCommands` directly, and through it `runTierCopies` (`copies.go:95`). Covered, but see finding 2 on copies under hardening.
  - Paths that reach it from another process: cardverify `runner.go:95`, driftengine `steprun.go:134`, planglyph `typesload.go:139` and `cmd/testtiming/resources.go:141`. Each of these wraps the child in `HolderEnv`, which puts `-count=1` first in GOFLAGS. A nested `lym gate test` then gets `-skip=^tierN$ -count=1 …`, and the later `-count=1` wins. Neither the code nor the doc accounts for this (finding 3).
  - `--no-carry` and hardening callers (`hardenwiring.go:247-249`, `tiers.go:126`): not covered (finding 2).
- **`WithTestCacheOff` is now tier-free and its comment was narrowed.** It has no production caller left, only its own test at `pool_test.go:584-590`. The comment "non-tier slot holder's child" describes `HolderEnv`'s use, but `HolderEnv` builds its own GOFLAGS and never calls `WithTestCacheOff`. This is not a forced edit and I raise nothing; I only note it.
- **The new `Tier.TestCache` field and `test_cache` key.**
  - `tiers.go` decode and refusal: covered. `refuse` renders the full key name (`tiers.go:218-219`).
  - `template.yaml` key list: updated, "Six more keys", covered.
  - gateslot `doc.go:100`: updated, but uses the bare key name (finding 1).
  - gatecli `doc.go:597`: full key name, covered.
  - `tierFingerprint` (`green.go:121-134`): deliberately left out, as the change description says. No forced edit.
  - `docs/overview.md:1026-1030` names some tier keys but is not an exhaustive list. Not forced.
- **Docs and comments saying `-count=1` applies to every tier.**
  - gateslot `doc.go:47-50`, gatecli `doc.go:595-600`, `tierrun.go:203-204`, the `pool.go` `TestCacheOffFlag` comment: updated.
  - `planglyph/typesload.go:128` and the `cmd/testtiming` mentions describe non-tier holders and stay true.
  - gatecli `doc.go:420` ("`-- -count=1` reruns") and the `cli.go:108` example stay true.
  - `docs/benchmarks/*` and `docs/research/*` are measurement reports and are exempt.
  - `pattern/PATTERN-gate-slot.md:12-22` says nothing about `-count`. Not forced.
- **PATTERN rules.**
  - `PATTERN-config-key-names` is violated in the new comments (finding 1).
  - Declared PATTERN changes: none declared, nothing to land.
- **Commit messages:** neither commit in the range carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed. The claim that `-test.skip` is a cacheable flag holds (`cmd/go/internal/test/test.go:1848`).

**Findings**

1. **BLOCKING, consistency.** Locations: `internal/gatecli/tierrun.go:204`, `internal/gateslot/doc.go:49` and `internal/gateslot/doc.go:100`. The new comments name the config key bare (`test_cache`, `` `test_cache: true` ``) instead of in full as `gate.tiers.&lt;tier&gt;.test_cache`. `PATTERN-config-key-names` requires the full name in every comment and doc (`PATTERN.md:17`). The bare `carry: false` and `memory_mb` siblings on `doc.go:98-101` are an inferred convention, and the rule outranks it. gatecli `doc.go:597` shows the full form.

2. **MEDIUM, design.** Location: `internal/gateslot/pool.go:512-517`, which reaches `internal/loomcli/hardenwiring.go:247-249`. `TierEnv` ignores `NoCarry`, so a `--no-carry` call still replays cached `go test` results on a tier with `test_cache`. Hardening's live run (`gate test --wait --no-carry [--copies n]`) says it exists because a carried pass "would start no test binary and prove nothing" (`hardenwiring.go:247`). Under `test_cache`, a replayed `(cached)` package also starts no test binary, which `counters.go:217` and `:420` count as `noBinary`. Its copies (`copies.go:95` → `runTierCommands` → `TierEnv`) replay the same way. The promise is left false, and the `--no-carry` doc (gatecli `doc.go:21`) does not say a cached result may still be replayed.

3. **MEDIUM, design.** Location: `internal/gateslot/pool.go:512-517` and `internal/gatecli/doc.go:600`. A gate run nested in a `HolderEnv` child gets GOFLAGS `-skip=^tierN$ -count=1 -p=… -trimpath`: `HolderEnv` puts `-count=1` first (`pool.go:564`) and `withLeadingGoFlag` keeps it after the tier flag (`pool.go:540-543`). That child is a card's Verify line (`cardverify/runner.go:95`) or a drift step (`driftengine/steprun.go:134`). The later `-count=1` wins, so `test_cache` silently does nothing for card-verify gate runs. gatecli `doc.go:600` attributes a winning `-count` only to "a hub's own" GOFLAGS or the words after `--`, so it does not account for the gate's own inherited flag.

**Tool calls**

1. Grepped repo-wide for `-count=1`, the test result cache and `memory_mb` mentions in docs, help and pattern files. My context lacked the doc and help members of the affected set.
2. Read `gaterun/keynames.go`, `docs/overview.md:1015-1035`, the other `-count=1` mentions and the `PATTERN-config-key-names` background lookup. My context lacked the key-name convention and the overview's tier-key text.
3. Read gateslot `doc.go:85-105`, the `PATTERN-gate-slot` background and the files referencing `PATTERN-config-key-names`. My context lacked the tier-key doc block around the new line and the background's GOFLAGS text.
4. Read `PATTERN-gate-slot.md:12-22`, the gatecli doc's `--copies` and `--no-carry` lines, and `decodeTier`'s `refuse` helper. My context lacked the full-name rendering of the refusal and the `--no-carry` doc wording.
