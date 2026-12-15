```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: everything the diff's changes force outside the lines it touches.

**Per change: the affected set I found, and whether the diff covers it**

1. **Raddle checks** (`check.go`: `sketchProfiles`, the two patterns, the new `BoardContext` fields)
   - Covered: callers `loomcli/raddlecontext.go` and the test fixtures in `raddleparser/fixture_test.go`, `loomshed/raddlecheck_test.go` and `loomcli/raddleverbs_test.go`.
   - Covered: the spec's check list and its filing-skip list, and the `raddleparser/doc.go` lines.
   - **Not covered:** the stencil `raddle-template-agent.md` still tells raddle to give a docs-only part `docs`, a research part `research` and a driver part `driver`. The new check refuses all three. See F2.
2. **Profile resolution** (`runprofile.TaskProfile`, `battenshed.RunSettings.Discussed`)
   - Covered callers: battencli `runsettings.go`, `accountpick.go` and `wire.go`; `orchcli/rolerequests.go`; `beamcli/dobbytriage.go`; `loomcli/sharedbootstrap.go`. Covered docs: the `runprofile/doc.go` addition and the `rolerequests.go` and `dobbytriage.go` comments.
   - **Not covered** (still say "no profile takes the recipe's default"): `docs/overview.md:650`, `runprofile/doc.go:18`, `battenshed/deps.go:36` and `:370`, `fabriccli/roleguard.go:170`, `boardengine/render.go:1009`. See F3.
3. **Release refusal** (`boardengine/arrasrelease.go`, hooked into `board.go`)
   - Covered: `boardengine/doc.go`, the `board.go` doc line, the start-guard integration test (it now sets the recipe after the release), and the `FileRaddle` path (`raddlefile.go:207-213` writes each part's record and the discussed flag before the check runs).
   - Not a finding: no other writer was found that releases an arras entry.
4. **Way forward changed from tapestry to motif** (batten start guard, loom first-start refusal, Record-Seed reseed)
   - Covered: `startguard_test.go`, `startguard_integration_test.go`, `sharedbootstrap_test.go`, `wiring_test.go`, `smoke_recordseedresume_test.go`, the `smoke_prebootstrap` assertion at line 272, and the `recordseed.go` comment.
   - **Not covered:** `loomcli/doc.go:99` still says the refusal names "the re-run as tapestry". See F4.
   - Not a finding: `recordseed_test.go:121-124` gets its recipe from a fake `ReadSeed`. The `smoke_prebootstrap` subtests at lines 320-345 reseed as tapestry, which is still a recipe with a Discussion row.
5. **Board policy motif line**: it agrees with the template and the boardcli help. Covered.
6. **Research studies the change acts on**: `docs/research/arras-second-plan-review-worth.md` and its index entry. **Not covered.** See F1.
7. **Declared PATTERN changes**: the directive declares none, so there is nothing to check.
8. **Commit trailers**: no `Pattern-Departure:` or `Loosened-Check:` trailer is in the range, so there is nothing to judge.

**Findings**

- **F1 — BLOCKING, design.** Location: `docs/research/arras-second-plan-review-worth.md` (preamble lines 3-10) and its index entry, `docs/research/README.md:74`.
  - The post-Discussion decision cites this study, and the diff acts on it by keeping `solid` only for boundary-crossing arras parts.
  - The study's preamble still reads `status: open`, outcome "nothing has yet acted on the study", and the index entry is unchanged. The diff touches no file under `docs/`.
  - This violates PATTERN-research-preamble: a change that acts on a study updates its preamble and index entry with it.
  - Evidence: the preamble at `arras-second-plan-review-worth.md:3-10`, the decision record's "Added after Discussion" Rationale, and `git diff --stat` over the range showing no `docs` change.
- **F2 — MEDIUM, consistency (stencil wording).** Location: `contracts/stencils/raddle/raddle-template-agent.md`, the bullet after the profile rules.
  - It still says: "A part that only writes docs takes `docs`, and one that only measures or studies takes `research`. A part that only runs things … takes `driver`."
  - The new profile bullet says "The checks refuse any other profile", and `sketchProfiles` (`check.go`, the `default:` case) refuses every darn part whose profile is not `light`.
  - So the template now gives two rules that contradict each other, and raddle following the old one gets a `profile-not-allowed` refusal. The spec's `profile` bullet repeats the conflict by naming only `light` and `solid`.
  - Fix: remove or reword the docs/research/driver line to match "every part light", the rule the Goal sets.
- **F3 — LOW, consistency.** Stale docs on how a task with no profile resolves. They still say it takes its recipe's default, but a discussed task now takes `light`:
  - `docs/overview.md:650`: "A task naming no profile takes its recipe's default profile."
  - `internal/runprofile/doc.go:18`: "The block comes from the task's profile or else the recipe's default".
  - `internal/battenshed/deps.go:36`: "empty for the recipe's default"; `deps.go:370`: "An empty profile takes the recipe's default profile".
  - `internal/fabriccli/roleguard.go:170`: "the entry's own or the recipe's default".
  - `internal/boardengine/render.go:1009`: "A task naming no profile takes its recipe's default profile".
- **F4 — LOW, consistency.** Location: `internal/loomcli/doc.go:99`. It reads "It refuses before the status file is seeded, naming the re-run as tapestry." `noStoredRecordStartRefusal` (`sharedbootstrap.go:307-309`) now names motif.

**Tool calls**
1. A grep for stale tapestry way-forward wording and "recipe's default" wording: the context had no search of the docs and comments outside the diff.
2. Reads of the candidate stale sites (`smoke_prebootstrap` 320-345, `loomcli/doc.go`, `render.go`, `roleguard.go`, `deps.go`, `docs/overview.md`) and a grep of the research docs: those spans were not in context.
3. The `docs/research` listing and the preambles of `arras-second-plan-review-worth.md` and `raddle-split-quality.md`, the index lines, and a `git diff --stat` on `docs`/`PATTERN`: needed to check PATTERN-research-preamble.
4. `smoke_prebootstrap` lines 286-300, its subtest names, and a grep of tests asserting a tapestry way forward: needed to rule out a test left on the old way forward.

I created no throwaway repositories.
