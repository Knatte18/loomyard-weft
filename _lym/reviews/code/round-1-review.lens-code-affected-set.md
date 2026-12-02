```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find everything outside the touched lines that calls, reads or asserts it.

**Per change: the affected set, and whether the diff covers it**

1. **New `earlier_commits` marker in `gatefix-body-card`.** Everything that renders or asserts this body's markers:
   - the production renderer, `cardFixerSpec` (`internal/gatecli/detachfixer.go:264-271`): covered, it fills `earlier_commits`;
   - the parity producer `buildGateFixer` (`internal/shuttleparity/producers_test.go:515-522`): covered;
   - the marker table in `TestStencils_TopLevelMarkers` (`contracts/stencils/markers_test.go:87`): covered;
   - the stencil's own header comment (`gatefix-body-card.md:3`): covered.

   No other test renders the card body: a grep for `GatefixBodyCard` and `gatefix-body-card` found only these files. `FillOptional` requires the value to be non-empty. `earlierCommitList` always returns a non-empty string: the list itself, `none`, or the "could not be read" line. So nothing breaks on that rule.

2. **New fragment `gatefix-fragment-stale-allowlist` and its plain includes in four bodies.**
   - Registry entry (`stencils.go:1149`) and embed (`stencils.go:969-974`): covered.
   - Marker table row with a nil marker set (`markers_test.go:88`): covered. It matches the fragment's marker-free header and its existing siblings, such as `loom-fragment-loosened-check` at `markers_test.go:48`.
   - Include resolution: every render path of the four bodies reads through `stencilstore.ReadForEngine`, which resolves plain includes. That covers `gatefixer.RenderPrompt` (`prompt.go:67`), Webster's fork path `RenderVerifyFixPrompt` (`websterengine/render.go:300`) and Weaver (`weaverengine/verify.go:319` through `RenderPrompt`). No path uses a hand-built include map. The only such map, in `burlerengine/template_test.go:73-78`, serves `burler-step-fix`, which does not include the fragment.
   - No other test renders `gatefix-body-darn`, `weaver-body-verify-fix` or `webster-body-verify-fix` with embedded bytes: a grep found only `stencils.go` and `markers_test.go`.
   - Every production `BodyStencil` user is covered by the fragment. That is card in `detachfixer.go:265`, darn, plan and discussion in `loomcli/gatefixer.go:269`, Webster verify in `verifyfixer.go:211` and Weaver verify in `weaver verify.go:319`. Only plan and discussion lack it, and they edit no code.

3. **`newCardFixer` now calls `fabricengine.ReadOrigin` and `fabricengine.BeamLineCommits`.**
   - `PATTERN-fabric-boundary` and `PATTERN-gitrepo-client-boundary`: covered. `gatecli` sits above fabric, so it may import `fabricengine`, and git runs inside `fabricengine` through `gitrepo`.
   - The `BeamLineCommits` contract: its doc and the `fabricengine` package doc both describe it as reading "a beam pair's" line, and the diff does not update them. Its order matches the stencil's "oldest first" claim (`beamline.go:91-92`, `slices.Reverse`). See finding 1.

4. **`gatecli` `doc.go` paragraph and the `cardFixerSpec`/`newCardFixer` doc comments.**
   - These document `gatecli`'s own runner, which fits `PATTERN-code-conventions` (a `doc.go` documents its own package): covered.

5. **PATTERN entries.**
   - `PATTERN-gate-slot`'s gate-fixer rule (a cold fixer only via `gatefixer`, judged by the re-run) is unchanged and still holds.
   - `PATTERN-stencil-ownership` holds: the fragment is read at call time through `stencilstore`, carries no engine wording, and asks no agent to load a skill or set a colour.
   - Declared PATTERN changes: the directive declares none, so this produces nothing.

6. **Commit messages.**
   - No `Pattern-Departure:` trailer appears in the range.
   - The `Root-Cause:` trailer on `2aa410577` names the missing earlier commits and the missing rule, and the diff adds both: covered.

**Findings**

1. NIT, `consistency`, at `internal/fabricengine/beamline.go:18,34` and `internal/fabricengine/doc.go:55`.
   `LineCommit` and `BeamLineCommits` describe their contract as "a beam pair's first-parent line", and the refusal's way forward names `lym beam create`. The diff gives the function a new caller, `earlierCommitList` (`internal/gatecli/cardfixer.go`), which runs it on any task pair, not only beams.
   The behaviour is pair-agnostic, so nothing breaks. But the doc no longer states the contract the callers rely on, and on a pair without `parent_branch` the logged warning would point a non-beam task at `lym beam create`.
   Evidence: `beamline.go:34-44`, `fabricengine/doc.go:55`, and `earlierCommitList` in the diff.

No other member of the affected set is left wrong.

**Tool calls**
1. Grepped for `loom-fragment-loosened-check` and the card-body markers across `internal`, `cmd`, `contracts` and `pattern`, to find docs, tests or include maps that list fragment includes or assert the card's markers. The manifest held only the stencils and `markers_test.go`.
2. Grepped the Webster and Weaver verify-fix render paths and read `burlerengine/template_test.go:60-90`, to confirm every body that includes the fragment resolves plain includes through `ReadForEngine` and not a hand-built map. The manifest lacked those render sites.
3. Grepped for tests and docs naming the changed fixer bodies' embedded variables or `gatefix-*` names in `gatefixer`, `stencilstore` and `pattern`, to find fixtures that render those bodies. None were in the manifest.

I created no throwaway repositories.
