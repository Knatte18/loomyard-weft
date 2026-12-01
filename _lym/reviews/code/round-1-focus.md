---
round: 1
focus:
  - "Deleted engine tests in `internal/fabricengine`: for each deleted scenario or row, check that a named `internal/fabriccore` row asserts the same decision (refusal, verdict, action list). A deletion with no covering row loses coverage."
  - "Engine tests that guard git effects, flows, locks, guards or interleavings that no core rule decides: check none were deleted along with the rule tests. Also check that about one real-repository test per action kind and per flow shape remains."
  - "`TestEngineTests_StayWithinTheBuilderCallCap` and `builderCallCap`: check that the counting is sound (it covers every test file, including helpers, and counts both `hubforge` and `gitkit` calls), that the cap value fits the post-deletion count, and that the test does not pass vacuously."
  - "Helpers, fixtures and `export_test.go` accessors removed as caller-less: check that none is still used by a remaining test (build breakage hides behind deleted callers) and that none still-used was removed."
  - "Surviving tests whose bodies were edited to drop sub-cases: check each still checks what its name and doc comment state, and that no assertion in a kept test was weakened or removed without a `Loosened-Check:` trailer."
  - "`pattern/PATTERN-fabric-core.md` addition: check it matches what the diff does and names no tooling."
---

The decision record holds only the board entry, so the measuring stick is its Idea: delete engine scenario tests that a `fabriccore` row covers, then cap builder calls with a test.
