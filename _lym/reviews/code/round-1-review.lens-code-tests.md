```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

- **Park text in README entry cells and project facts lines (`parkText`, `entryCell`, `projectFacts`).** Only a person reads this output, and a break would not land wrong code, lose data or corrupt a record or run state. So it is not critical under the lens. `TestRender_ParkMark` (`internal/boardengine/render_test.go:372`) still pins it, with three cases: the entry's own park, a member's "Parked by" link, and the project's facts line.
- **Which park an entry stands under (`Parks.Of`).** The diff does not change it. `TestListTasksBrief_CarriesPark` (`internal/boardengine/park_test.go:181`) already pins it, and the README reuses it unchanged.
- **The heading helpers moved to `renderbody.go`.** The move is pure, so the behaviour is not new. No test in `internal/boardengine` names `projectBodyLines`, `codeFence` or `atxHeading`, or renders a project body with headings. That gap existed before the diff and the diff does not cause it, so it is not a finding.
- **The `render.go` ratchet entry lowered to 1110.** The file-length test in `cmd/lym/filelength_test.go` pins it: it fails when an entry differs from the file's count. `wc -l` gives 1110.

**Narrow tests a broad test could hold**

- `TestRender_ParkMark` is one table test with four rows, one per case. Its fixture and line lookups differ from `TestRender_AheadOfMark`, which renders a single task and reads a design doc. They pin unrelated behaviours, so merging them would not make one broad test.
- The test's lookups do not pass vacuously. Each lookup fails when its line is missing (`render_test.go:278`), and the unparked row requires that "Parked" is absent from a line that exists.

**Findings:** none.

**Tool calls:**
1. Grepped the package tests for `Parked`, `projectBodyLines` and `heading`, to find existing park and body-heading coverage the manifest lacked.
2. Grepped for heading tests and read `park_test.go:180-205`, to confirm `TestListTasksBrief_CarriesPark` covers `Parks.Of`.
3. Listed the test functions in `render_test.go` and grepped for fences, to see whether any render test covers the moved helpers.
4. Grepped for tests that reference the moved helpers or fences, to confirm no direct test exists.
5. Grepped for project bodies with headings and for project-file render tests, to confirm no indirect coverage either.

I created no throwaway repositories.
