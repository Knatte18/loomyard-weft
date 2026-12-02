---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F1: `internal/gateslot/reinterpret.go` gains `FarmTierParallelPerFarmReinterpretationID` and `FlagFarmTierParallelPerTier`.
  It flags each `gate.farm.tier_parallel` entry that is no mapping, naming `gate.farm.tier_parallel.<farm machine>.<tier>` as the way forward, and never rewrites.
  It is appended to the gate entry's `Reinterpretations` in `internal/configreg/configreg.go`, and `configreg_test.go` expects its ID.
  `TestFlagFarmTierParallelPerTier` covers a tier alone, a tier beside a farm, a null entry, a farm mapping, an empty mapping and no farm.
  Red-checked: with the `entry.Kind == yaml.MappingNode` test inverted, three rows failed at `reinterpret_test.go:216` and `:220`.
- F2: `yamlengine` matches open-map paths by exact path (`internal/yamlengine/layers.go:25-27`) and farm names are dynamic, so the per-farm level cannot be named.
  Took the review's documented fallback: `internal/gateslot/doc.go`, `internal/gateslot/template.yaml` and `docs/gate-farm.md` state that a layer's entry for a farm replaces that farm's whole tier mapping.
- F3: the tier-only refusal in `decodeFarmTierParallel` names `gate.farm.tier_parallel.<farm machine>.<tier>`, and the `config_test.go` row expects it.
  Red-checked: with the old `keyName(farmKey+".tier1")` form the `TestLoadConfig` row failed at `config_test.go:444`.
- F4: `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts` in `internal/farmserve/update_integration_linux_test.go`, tier 1.
  A script probe passes, the rename of the absent server binary fails, and the caller's connection must close once the injected `After` returns, after `updateRetryAfter`.
  The review named no seam in tier 0; the script probe is a real subprocess, so it sits in the linux integration file beside the package's other script tests.
  Red-checked: with `p.conn.closeAt(retryAt)` removed from `await`, the test failed at `update_integration_linux_test.go:177` with "no wait for the refusal to lift within 10s".
- F5: `swap`'s doc names a failed rename of the server's own binary or of the received one as the refusals not recorded for good.
- F6: `FarmUpdateRecordName`'s doc says the record keeps each build refused for good, with its cause, within a bound.
- F7: `_lym/landing/summary.md` blast radius is `gate`; `lym loom validate-description` answers ok.
  The summary sits under `_lym`, so it is not in a commit.

Commits: one per finding, F4 and F1 each with a second commit for the self-check changes below.
A further commit breaks the first line of `FlagFarmTierParallelPerTier`'s doc comment, which the line-length gate refused at 120 characters, into two sentences.
The gate's tier-0 run of `internal/gateslot` passes after it.

## Self-check

- fix-code-correctness, LOW: F4's test runs a script probe in a tier 0 file with no linux suffix. Fixed: moved to the linux integration file at tier 1, using `scriptRunner`.
- fix-consistency: no findings.
- fix-proposal, MEDIUM: the same F4 placement finding, and the ETXTBSY exposure. Fixed by the same move, since `scriptRunner` holds `syscall.ForkLock` while it writes.
- fix-proposal, LOW: the F1 flag text for a null entry told the operator to move a count that does not exist. Fixed: the text says the entry is no mapping and offers moving a count or removing the entry; a null-entry row was added.
- fix-proposal, LOW: whether the F1 flag fires only on a file the strict load refuses. Disputed as premise false, no change: `applyReinterpretations` reads the hub file with `os.ReadFile` and calls `Rewrite` on its bytes (`internal/hubreconcile/reinterpret.go:62-69`), never through `CheckLoad`.
- fix-affected-set: no findings.

## Disputed

The fix-proposal fork's LOW finding on when the F1 flag fires is disputed on `premise false`, evidence `internal/hubreconcile/reinterpret.go:62`, `internal/hubreconcile/reinterpret.go:69`.
It is a fork finding, not a review finding, so it carries no frontmatter entry.

## Deferred

None.

## Rulings

None.
