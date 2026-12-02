```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. I listed what each change in the diff forces outside its own lines and checked whether the diff covers it.

**Per change, the set found and whether it is covered:**

1. New tier key `farm` (`tierFile.Farm`, decoded into `Tier.NoFarm`) in `internal/gateslot/tiers.go`:
   - Strict loading goes through the `yaml:"farm"` tag on `tierFile` (`tiers.go:98`), so both the whole-tier `--set` and the dotted `tiers.<tier>.farm` set decode it. Covered.
   - Copied into `Tier` in `decodeTier` (`tiers.go:248`). Covered.
   - No list of tier key names in Go code needs the new key: grepping for `"shared_build"` and `"test_cache"` finds only the yaml tags and refusal sites. `gaterun/keynames.go` names only the memory leaf, for messages, and no message names `farm`. Covered.
   - `green.go:128-134`, the tier fingerprint for carry, leaves `NoFarm` out. That is correct: where a run goes does not change its result. Not a gap.
   - `template.yaml:17`: the "More keys" sentence lists `farm` with its default. Covered.
   - `gateslot/doc.go:150`: covered.
   - `config_test.go`: the every-key row sets the key. Covered.
2. `farmRoute`'s new condition in `internal/gatecli/farmroute.go:117`:
   - Its only caller is `run.go:778`. A false return skips `placeTier` and runs the tier locally, with no farm wait. Covered.
   - `--host` is forwarded to a detached runner at `detachfront.go:392`, so a detached call keeps its own `--host farm`. Covered.
   - Docs that state the routing conditions:
     - `gatecli/doc.go:464-465` is updated.
     - `beamsetting.go:54-55` (`GateHostFarm`: "when its tier cannot go to a farm") and `dobbyengine/template.yaml:13` already cover a tier the farm turns away, so they stay right.
     - `docs/overview.md` and `docs/gate-farm.md` do not list per-tier routing conditions, so nothing there is stale.
   - The function's doc comment (`farmroute.go:108`) is updated.
   - `farmroute_test.go` has the new rows. Covered.
3. Repository rules:
   - `PATTERN-config-key-names`: the key is named in full as `gate.tiers.<tier>.farm` in both `doc.go` files. In the template it is a bare `farm` inside the "More keys" list, the same way its sibling keys are named there. No Go message names the key. Covered.
   - `PATTERN-config-layers`: the key is a sub-key of the tier mapping, not a template key, so it needs no `ConfigSpec` classification. Its default (absent means true) keeps the meaning of existing files unchanged, so it needs no reinterpretation. Covered.
4. Commit messages: neither commit in the range carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed, since no check is loosened and this is no bug fix. Declared PATTERN changes: the directive declares none. Stencil wording: the diff changes no stencil.

**Findings:** none.

No throwaway repository was created.

**Tool calls:**
1. Grep for tier-key name lists and farm routing docs, because my context lacked any code that lists tier keys and any spec or doc stating the routing conditions.
2. `docs/overview.md:1030-1066`, `pattern/PATTERN-gate-farm.md` and the `_bolt` specs, because my context lacked the overview's farm and gate passage.
3. `docs/gate-farm.md` and the other `docs/*.md` files, grepped for `gate_host`, `--host` and the routing conditions, because my context lacked the operator farm doc.
