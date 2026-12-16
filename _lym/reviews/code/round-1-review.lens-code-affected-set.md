```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked everything outside the touched lines that the diff's changed outputs, text and behaviour reach. No findings.

**Per change, the set found and whether it is covered:**

1. **adopt's `way_forward` from `downOrchWayForward`, the held-beam text, and the new seams `adoptDeps.OrchLive` and `outcome.PrimeBeamWayForward`.**
   - The fake world in `internal/adoptcli/adopt_test.go` and `hubDepsAs` in `internal/adoptcli/deps.go` both fill `OrchLive`. Covered.
   - The `adoptDeps` and `outcome` doc comments in `internal/adoptcli/adopt.go` and the file header of `internal/adoptcli/deps.go` were updated. Covered.
   - `internal/adoptcli/doc.go` describes the envelope at lines 66 and 71. Covered.
   - The `docs/overview.md` adopt paragraph is covered.
   - The help Long in `internal/adoptcli/cli.go` is covered.
   - `internal/shortcutcli/shortcuts.yaml:7` (`adopt --here --no-orch`, then `beam start`) only gains a line that names the step it runs next. Covered, no change needed.
   - `pattern/PATTERN-dobby-runs.md:3,13` describes `--no-orch` as starting the dobby alone, which the diff leaves true. Covered.
   - No stencil under `contracts/stencils` names `lym adopt` or its envelope. None to update.
2. **The `prime_beam_way_forward` envelope key.**
   - `adoptFields` in `internal/adoptcli/cli.go`, the optional-keys list and a row in `internal/adoptcli/cli_test.go`, and the `adoptFields` doc comment are all updated. Covered.
   - No other code, stencil or doc reads the adopt envelope's keys. None.
3. **`lym beam create`'s `way_forward` (`orchNextStep`), the `createDeps.OrchDown` seam and `beamOrchDown`.**
   - The fake in `internal/beamcli/create_test.go` and `hubCreateDeps` in `internal/beamcli/deps.go:92` both fill `OrchDown`. Covered.
   - The `createResult` doc at `internal/beamcli/create.go:48` is generic ("the next step"). It is still true.
   - `internal/beamcli/doc.go`, the `orchview.go` file header, the help Long in `internal/beamcli/cli.go` and the `docs/overview.md` beam-create sentence are updated. Covered.
   - The only test that asserted the old way-forward text is the in-flight row of `create_test.go`, which the diff rewrites to exact equality. Covered.
4. **Help-text shortening in both `cli.go` files.**
   - Help-length and wording tests are the gate's to report. No stencil or doc quotes the dropped sentences.
5. **PATTERN, declared changes and commit trailers.**
   - The directive declares no PATTERN changes and the diff touches no `PATTERN.md` or `pattern/` file.
   - The range's one commit, d2b31028, carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. The diff loosens no assertion: the create in-flight row went from a substring check to exact equality.
   - It departs from no PATTERN entry: the new liveness reads go through `orchcli.OrchLive`, the existing predicate.

**Tool calls (3):**
1. A repository-wide grep for docs, stencils and tests that hold the changed strings and keys, because the manifest named no consumers outside the two packages.
2. A grep of `pattern/PATTERN-dobby-runs.md`, `shortcuts.yaml` and `contracts/stencils` for adopt and create, to check the rule document and any stencil that describe `--no-orch`.
3. A read of the `createResult` doc, the package-doc way-forward lines and the `create.go` header, to check that the docs next to the changed output were still true.

I created no throwaway repository.
