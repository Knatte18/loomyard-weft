```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, meaning what the diff's changes force outside the lines it touches.

**Affected set per change**

1. **New seam `landingshed.DetachDeps.Discard`: not covered.**
   - Production wiring in `landingdeps.go`: covered.
   - `finalize_batch_test.go` and `finalize_queue_rules_test.go` literals: covered.
   - loomcli's `intentionallyNil`: covered.
   - `landingdeps_test.go`, a reflective loop over `Detach`: covered.
   - **battencli's `intentionallyNil`: missed.**
   - **`envkit`'s `DetachDeps` literal, which `FullEnv` uses: missed.**
2. **`gateChainCommit` discards after each verify: covered.**
   - Both callers (the chain gate and the bisection prefix) use the changed function.
   - Its doc comment, `landingshed/doc.go`, `docs/overview.md` and the Gate bullet of `PATTERN-landing.md` describe it.
   - My search found no other text outside `docs/research` that says such a rewrite halts the run.
3. **New method `Fabric.DiscardDetachedChanges`: covered.**
   - Its only production caller is `landingdeps.go`.
   - It goes through `resetHardTo` in `destroy.go`, as `PATTERN-fabric-boundary` asks, and it uses neither handle form banned in `destructiveguard_test.go`.
   - The `detach.go` file header is updated.
4. **Helpers moved to `landingparentpush.go`: covered.**
   - All callers are in package `loomcli`, and I found no text naming the old place outside `docs/research`, which I did not search for it.
   - `landingdeps.go` still uses `errors`, `pushledger` and `runpusher`.
   - The ratchet entry of 1022 matches the file's line count.
5. **Study outcome: covered.**
   - The preamble and the index entry are both updated, and both still open with `open`. The rest of the report is unchanged, as `PATTERN-research-preamble` asks.
6. **Stencils, declared PATTERN changes and commit trailers: nothing to raise.**
   - No stencil changes and no PATTERN change is declared.
   - The `Root-Cause:` trailer names the defect the diff removes.

**Findings**

I ran no test. Both findings come from reading the code.

1. **MEDIUM, `design`, `internal/testkit/envkit/envkit.go:284`**
   - Summary: the shared `DetachDeps` fixture sets `WriteMarker`, `RemoveMarker`, `Checkout` and `Restore`, but not `Discard`.
   - Consequence: `NilSeams(FullEnv(t))` now returns `Landing.Detach.Discard`, so the assertion at `internal/testkit/envkit/envkit_test.go:72` ("want none") should fail. A recipe test that reached the batch gate through this fixture would call a nil func.
   - Evidence: `envkit.go:284-289` is the literal. `walkNil` at `envkit.go:892-919` reports every nil func not in `nilLegal`. A search for `Detach` in the package finds no `nilLegal` entry for it.
   - Fix: add `Discard: func() ([]string, error) { return nil, nil }` to the literal.

2. **MEDIUM, `design`, `internal/battencli/rig_test.go:309-312`**
   - Summary: batten's `intentionallyNil` lists the four older `Landing.Detach.*` seams but not `Landing.Detach.Discard`. The diff added that row only to loomcli's table.
   - Consequence: batten leaves the `Detach` seams nil, so `TestWire_EverySeamFilled` should fail with "c.env.Landing.Detach.Discard is nil after wire()".
   - Evidence: `internal/battencli/wire_seams_test.go:104-109` fails for any nil path the table lacks.
   - Fix: add `"Landing.Detach.Discard": "loom-only seam, batten lands no branch"`.

For the handler: the rubric leaves a failing test to the verify gate, but both are callers the diff missed. A run of `./internal/testkit/envkit` and `./internal/battencli` would settle whether they fail. Both have one cause and could be merged into one finding.

**Tool calls** (4; I created no throwaway repository)

1. Searched for `DetachDeps` literals, `NilSeams` and the callers of the moved helpers: my context lacked `envkit` and the full caller list.
2. Searched docs, patterns and contracts for text on the batch gate and the detached worktree: only parts of these were in my context.
3. Read the `lym gate test` help and searched the guard tests for `ResetHard`: I needed the banned forms, and the help output was not needed.
4. Read the `envkit` landing fixture, `nilLegal` and the users of `FullEnv`: call 1 showed only the literal's first line.
