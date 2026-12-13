```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced what calls, reads, asserts or describes it, and checked whether the diff left any of that wrong.

**Per change: what I found, and whether it is covered**

1. **`gate.format` key** (`Config.Format`, `configFile.Format`, `formatKey`, the `ConfigSpec` category, the `decodeConfig` copy, the `template.yaml` line):
   - `TestLoadConfig` and `templateDefaults` (`internal/gateslot/config_test.go`): covered by the diff.
   - The configengine template fill means a hub file without the key resolves to `true` (`internal/configengine/config.go:195`): consistent.
   - `internal/gateslot/doc.go`: covered by the diff.
   - The `docs/languages.md` formatter paragraph (lines 72–80): covered.
   - The `docs/overview.md` `sourceformat` row (line 459): covered.
   - Key-name rule: comments and docs name the key in full as `gate.format`, and the Go constant is `formatKey` in `keynames.go`: covered.
   - Other tests or fixtures that list gate template keys: none. `configreg_test.go:245` lists `landing` keys only, and `hubreconcile/ensure_integration_test.go` uses only `fixer_timeout_min`.
2. **Format step behind the switch** (`formatStepOf` moved to `formatstep.go`, wrapped by `switchedByGateFormat`):
   - Its one caller is `wiring.go:959` (`FormatStep`). That field is read by `shedrecipe/entries_gate.go:307-310` and `entries_implementer.go:69-72`, which pass it to `loomshed.WithFormatStep` and `WithFormatStepOnDone`.
   - With the key false, `formatArrival.run` gets nil notes and no error, so it posts nothing and the gate runs as before (`loomshed/formatgate.go:28-41`). A refused load is logged and the gate meets the same refusal: consistent.
   - `envkit.go:475` stubs `FormatStep`: unaffected.
   - Prose that describes the step without this diff touching it stays true with the key false:
     - `shedrecipe/recipe.go:145`
     - `entries_implementer.go:30`
     - `entries_samplersession.go:21`
     - `loomshed/doc.go:59`
     - `sourceformat/doc.go:23-31`, which describes `Step` itself
     - `gatecli/doc.go:580`: a carry happens only when the formatted-trees record names the tree, so with no step there is no record and no carry
     - `docs/dotnet-hub.md:141`
     - `contracts/specs/implementer-spec.md:49`, which says "Go may add one commit"
3. **Removal of the `lym loom fmt` verb** (`fmtverb.go` deleted, plus `fmtCmd`, `planFormat` and `strictlyInside`):
   - Each place that served or named the verb is updated in the diff: the `cli.go` `AddCommand` and `verbUsesLightweightWiring` lists, `arm.go` `resolveRunID` and `verbActsOnWorktreeFiles`, `loomcli/doc.go`, the `docs/overview.md` loom verb list, `docs/languages.md`, and `pattern/PATTERN-cwd-resolution.md`.
   - A repo-wide search for `loom fmt`, `` `fmt` ``, `fmtCmd` and a `"fmt",` verb literal outside `docs/research`, `.lym` and `_lym` finds nothing left.
   - The test constants `misformattedGo` and `formattedGo`, which were defined in the deleted `fmtverb_test.go`, are no longer referenced in `loomcli`. The `sourceformat` tests define their own copies.
4. **Removal of `sourceformat.InProcess`**: no caller is left. `formatInProcess` is internal to `format.go` and the format step still uses it: covered.
5. **`pattern/PATTERN-cwd-resolution.md` edit**: the remaining sentence still holds. The one `ResolveWithin` verb left is `lint-comments`, which only reads. The `PATTERN.md` summary line does not name the verb. The directive declares no PATTERN changes, so nothing has to land.
6. **Commit messages**:
   - `2e317eb` (adds `gate.format`): matches its diff.
   - `0e13b4a` (removes the verb, moves `formatStepOf` to `formatstep.go`): matches.
   - `8bb1713` ("Format the changed source files"): one formatting-only line in `arm_seed_test.go`, so it matches.
   - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers anywhere in the range.

**Findings**

None. No member of the affected set is left wrong by the diff.

Throwaway repositories created: none.

Tool calls:
- One `git show --stat` of `8bb1713`, plus searches for the shared test constants, leftover verb names, the `sourceformat` package doc, `gatecli/doc.go` lines 572–590 and `implementer-spec.md`. The manifest had only grep hits for these, not their text.
- Searches for `ResolveWithin` and below-anchor test cases, gate template key lists in tests and fixtures, and `docs/languages.md` lines 60–82, to check the remaining arming and the key enumerations the manifest lacked.
- Checks of `fixer_timeout_min` in `configreg_test.go`, `hubreconcile` and `battencli` tests, to find any test that enumerates gate keys and would need `format`.
