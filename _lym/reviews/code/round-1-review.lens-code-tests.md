```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, I looked for the test row that would fail if it broke.

**Per behaviour, the test that pins it**

1. `renderEarlierCommits` keeps line order, leaves out records-only commits, cuts the SHA to 12 characters, cuts the message at its subject line, and renders `none` when no commit is left.
   Pinned by `TestRenderEarlierCommits` (`internal/gatecli/cardfixer_test.go:64`), rows `NoCommits`, `RecordsOnlyCommitsAlone` and `CodeCommitsInLineOrder`. Every expected value is a literal.
2. `earlierCommitList`: the `ReadOrigin` + `BeamLineCommits` read, and the read-failure fallback to `unreadEarlierCommits` with a warning.
   Pinned by no test. The fixer rig's seam injects a fixed `earlierCommits` (`cardfixer_test.go:245`). This is a single failure-path case that guards no data or run state, so under the rubric's test-economy rule it is no finding.
   The oldest-first order comes from `BeamLineCommits`' own `slices.Reverse` (`internal/fabricengine/beamline.go:92`), not from new code.
3. `cardFixerSpec` fills `earlier_commits` from the kit.
   Pinned by `TestRunWithFixer/RedCallIsFixedAndRerun`, which checks that the prompt holds `earlierCommitsOfRig` (`cardfixer_test.go:320`). It fails if the value is dropped or wired wrong. Leaving the key out would also fail the render, because `FillOptional` requires the marker.
4. `gatefix-body-card` declares the `earlier_commits` marker.
   Pinned by the `TestStencils_TopLevelMarkers` row `gatefix-body-card` (`contracts/stencils/markers_test.go:87`).
5. The new fragment `gatefix-fragment-stale-allowlist` is registered and declares no marker.
   Pinned by the `TestStencils_TopLevelMarkers` row `gatefix-fragment-stale-allowlist` (`markers_test.go:88`). If a body's include named a stencil that does not exist, the render would refuse it (`internal/stencilstore/engineblock.go:116`). That refusal is covered by `engineblock_test.go:127`.
6. The card body includes the fragment.
   Pinned by `TestRunWithFixer`'s check for `"## A guard's stale allowlist entry"` (`cardfixer_test.go:320`). That check asserts static stencil prose; see finding 1.
   The include also resolves through the parity producer `buildGateFixer` (`internal/shuttleparity/producers_test.go:507`), which renders the real card body.
7. The Webster verify-fix body includes the fragment.
   Resolution is exercised by `internal/websterengine/template_test.go`'s `renderVerifyFix` (line 376), which renders the real stencil. That the text is present is static prose and exempt.
8. The darn and Weaver verify-fix bodies include the fragment.
   No test in my reach renders either body with its includes. I searched `*_test.go` for `weaver-body-verify-fix`, `verifyFixBodyStencil` and `gatefix-body-darn` and found only `markers_test.go`. This is static prose, so it is exempt; a broken include is the same gap the existing `loom-fragment-loosened-check` include already has. No finding.
9. The parity producer fills `earlier_commits`.
   Pinned by the shuttleparity producer test itself: without the value, `FillOptional` refuses the unfilled marker.
10. The `doc.go` paragraph and the doc comments: prose, exempt.

**Findings**

1. LOW · class `design` · `internal/gatecli/cardfixer_test.go:320` (`TestRunWithFixer/RedCallIsFixedAndRerun`)
   - The want list adds `"## A guard's stale allowlist entry"`, a new assertion on a stencil fragment's static heading.
   - The rubric's test economy rule calls this a finding: "a new assertion on the static prose of a stencil".
   - It does not pin whether the include resolves. An include that fails to resolve already errors at render, and the parity producer renders this body.
   - Fix: drop that string from the want list, and keep `earlierCommitsOfRig`.
   - Evidence: the diff hunk at `cardfixer_test.go:317-320`; the refusal at `internal/stencilstore/engineblock.go:116-117`.

**Tool calls**

- grep for tests that render the darn, Weaver and Webster verify-fix bodies, and for an include-resolution test. My context did not show which tests render those bodies.
- Read the loop of `markers_test.go`, `websterengine/template_test.go`'s verify-fix render, and the producer list in `shuttleparity/producers_test.go`. I needed to confirm which rows would fail; my context held only the diff hunks.

I created no throwaway repository.
