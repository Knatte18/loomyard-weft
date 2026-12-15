---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Build time
    summary: The build-time table shows no sign that its commands reached the changed flags, and it measures only a warm cache that already held the static variant, not the cold first static dev build the change adds.
    fix: "In `_lym/landing/summary.md` under `## Build time`, state the full argv of each row, the dynamic row as `go build -o /dev/null -ldflags \"-X github.com/Knatte18/loomyard/internal/buildinfo.Channel=dev\" ./cmd/lym` and the static row as the argv `buildCommand(root, out, ldflags, lymProgram())` gives on Linux, which adds `-trimpath -tags netgo,osusergo` and appends ` -linkmode external -extldflags -static` to `-ldflags`, or time `go run ./tools/deploy -dev` itself and quote its `Building lym @ ...` line. Add one cold-cache run of each row, taken with `GOCACHE` pointed at a fresh empty directory under `.scratch/`, so the table shows the one-off cost the summary's last paragraph describes in words only. Both rows build on this branch's tree, so no other commit is needed. Rewrite the conclusion line from the new figures."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: tools/deploy/main_test.go:241
    summary: "The new doc line says a dev lym serving the gate farm \"runs on the farm's C library\", but a statically linked lym carries its own C library and needs none of the farm's."
    fix: "Replace line 241 of `tools/deploy/main_test.go` with: `// A production and a dev deploy build lym alike, so a dev lym serving the gate farm needs no C library on the farm machine.`"
---

### [MEDIUM] Build-time measurement shows no sign that it reached the changed path and skips the cold build

**Location:** `_lym/landing/summary.md`, `## Build time`

**Issue:** The Goal asks to measure a static dev build's time against today's.
The summary's table names its builds only as `./cmd/lym` with `CGO_ENABLED=1`, the dev stamp and `-o /dev/null`.
Neither row shows the tags or link flags it ran with, and no row was taken through `tools/deploy -dev`.
So under the rubric's measurement bullet, nothing shows that the "Static (after)" row ran the argv `lymProgram` now produces.
The summary also says the warm cache already held the static variant's packages from earlier production builds.
It then says in words that a machine without those packages recompiles every package once, and gives no figure for it.
That one-off cost is the new cost the change brings to a dev rebuild, and the table leaves it out.

### [LOW] Test doc comment misstates which C library a static lym uses

**Location:** `tools/deploy/main_test.go:241`

**Issue:** The line reads "so a dev lym serving the gate farm runs on the farm's C library."
A static link puts the C library into the binary, so the farm machine's C library plays no part.
That independence is the point of the change, and the sentence states its opposite.
`tools/deploy/doc.go:9` and `main.go:148` state it correctly.

## Rejected

None of the three lens forks raised a finding, so nothing was rejected.

## Focus verdicts

- Test rewrite: on Linux the single test pins the static argv and `CGO_ENABLED=1`, and on darwin it pins the plain argv.
  `lymProgram` takes no `dev` input any more, so no dev path is left that the test could miss.
  The `-X ...Channel=dev` stamp chosen in `run()` was never asserted by the build test, before or after.
  `TestLdflagsPath_MatchesBuildinfoChannel` pins its `-X` path. Not a defect.
- Measurement: present in `_lym/landing/summary.md`, not in the diff or the commit message; its gaps are F1.
- Comments: `lymProgram`'s doc and `doc.go` lines 8-10 match the code. The test doc line 241 is wrong; see F2.
- References: no reference to `lymProgram(dev)` or the old test name remains.
  `main.go:112`'s "production lym" names the production install and is still correct.
- Commit message: the body matches the diff, including the dropped parameter.
  `Root-Cause:` names the `!dev` condition the diff removes.
  The test rename and the signature change are forced by the Goal's change and need no departure trailer.
