# Card 11 — batten-beam-catchup-rules

**Create:**
- `plan:internal/battencli#landEntry` -> `type landEntry struct`
- `plan:internal/battencli#landCandidate` -> `func landCandidate(beam string, entry landEntry) bool`
- `plan:internal/battencli#childPairCandidate` -> `func childPairCandidate(beam, name string, main, prunable bool) bool`
- `plan:internal/battencli#fetchFailure` -> `type fetchFailure int`
- `plan:internal/battencli#fetchEnd` -> `func fetchEnd(kind fetchFailure) (passThrough, unreachable bool)`
- `plan:internal/battencli#catchUpFailureKind` -> `type catchUpFailureKind int`
- `plan:internal/battencli#catchUpRefusalOf` -> `func catchUpRefusalOf(kind catchUpFailureKind, slug, cause string) string`
- `plan:internal/battencli#TestBeamAndCatchUpRules` -> `func TestBeamAndCatchUpRules(t *testing.T)`

**Edit:**
- `internal/battencli#beamMembers`
- `internal/battencli#beamChildPairs`
- `internal/battencli#fetchRunForCatchUp`
- `internal/battencli#battenCLI.catchUpFailure`

**Uses:**
- `internal/battencli#beamForkParent`
- `internal/battencli#TestBeamForkPrecondition`
- `internal/battencli#TestBeamLandRefusal`

**Intent:**
Split the beam land hub reads' filters and the catch-up's failure classification out of their reads into pure functions (D1), in a new production file `internal/battencli/beamcatchuprules.go`.

Confirmed against the code: the beam fork parent choice is `boardengine.ParentBeam`, a rule of the board module, followed by `beamForkPrecondition`, already pure and tested by `TestBeamForkPrecondition`;
`beamForkParent` keeps them as they are and gets no new function.
The beam land blocker judgement `beamLandRefusal` is already pure and tested by `TestBeamLandRefusal`.

- `landCandidate` is the filter `beamMembers` applies before reading an entry's parent: not the beam itself, not done, and a task or a beam project.
  `landEntry` carries the entry's slug, whether it is done, a task, or a beam project, mapped from the board task by the call site, so no row builds a board record.
  `beamMembers` then reads the parent only of a candidate, as today, so it reads nothing more.
- `childPairCandidate` is the filter `beamChildPairs` applies before reading a worktree's origin record: not the main worktree, not prunable, not the beam itself.
  The origin record's parent is still compared in the loop.
- `fetchEnd` is the classification of `fetchRunForCatchUp`: a cancel, an unreadable records layout and a local fetch failure pass through as they are; any other failure reads as an unreachable origin.
  `fetchRunForCatchUp` returns nil on a nil fetch error before any classification (`catchup.go:370-377`), as today, and maps a failed fetch's fabric error to a `fetchFailure` (cancelled, layout, local, other) with `errors.Is` before the call, so no row holds a fabric error.
- `catchUpRefusalOf` words the refusal `battenCLI.catchUpFailure` returns for an unreachable origin, a registration error and any other failure;
  the method maps the error to the kind and wraps the text in `catchUpRefusal` as today.
  The unreachable-origin and other-failure texts are battencli's own and name their way forward.
  The registration text is `"batten run: "` followed by the `boardengine.RegistrationError` text unchanged (`catchup.go:188-191`), whose way forward is the board module's.

Behaviour does not change.

`TestBeamAndCatchUpRules`, `tier0`, is one table test with one subtest per function.
Its rows carry the member and child-pair cases of the beamflow subtests that read a real hub (an open task, a done task, a plain project, a beam project, the beam itself, a main and a prunable worktree),
the four failure kinds: local, which the empty-object table of `catchupflow_integration_test.go` maps (`:443-456`), layout, which its layout test maps (`:465-507`), cancelled, which `passgate_integration_test.go:129` maps, and other, which the unreachable-origin subtest maps,
and the three refusal kinds.
The unreachable-origin and other-failure rows assert the whole message, way forward included (`PATTERN-refusal-way-forward`);
the registration row asserts the `batten run: ` prefix with the cause passed through verbatim, since battencli adds no way forward of its own there.
It adds about 0.1 s to one `tier0` run.

**ImpactSummary:** four functions of `internal/battencli` call new pure filters and classifiers; no signature change, every caller inside the package.
