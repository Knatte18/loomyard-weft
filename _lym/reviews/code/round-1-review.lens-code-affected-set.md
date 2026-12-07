```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change, find what reads or describes it and report what the diff leaves wrong.

**Per change, the affected set and whether the diff covers it**

1. **New `driver` block in `internal/runprofile/template.yaml`, plus the `DriverProfile` const.**
   - Covered: the template header, `internal/runprofile/doc.go`, `TestLoad`, `TestTemplateDarnOnlyProfiles`, the boardcli `stepProfiles` names and unknown-profile known lists, the `lym board profiles` help in `internal/boardcli/cli.go`, and the profile list in `internal/heddleengine/board-policy.md`.
   - Covered, no edit needed: hub reconcile. A new top-level key that neither `profiles.template-base` nor the file holds is "gained" (`internal/runprofile/doc.go`: "a key the file holds as that base does takes the template's new value, gained…").
   - Covered, no edit needed: `darn.report_dir` readers in `internal/darnengine/config.go` and `spec.go` key off the value, not the profile name. `PATTERN-research-preamble` is met through the shared report passage.
   - Covered, no edit needed: `internal/retroengine/retro.go:40` keeps `ResearchProfile` for retro analysis, which matches the board entry.
   - **Not covered:** `docs/overview.md:600`, the overview's list of starting profiles, still names only `docs` and `research`.
   - **Not covered:** the board-policy rule at `internal/heddleengine/board-policy.md:61-66` for running benches and trials still routes them to `research`.
   - No match in `contracts/`, `plugins/`, `PATTERN.md` or `pattern/`.
2. **Role guard admits `driver` (`benchPairProfiles`) in `internal/fabriccli/roleguard.go`.**
   - Covered: the `benchPairAdmitted` doc, the `injectedPathsAreOwn` doc, `benchPairWayForward`, the guard section of `internal/fabriccli/doc.go`, and the header and new row of `roleguard_test.go`.
   - The way-forward text is not asserted literally in any test, so no test breaks.
   - **Not covered:** the file header at `roleguard.go:4`.
   - **Not covered:** the `sandboxedRoleRefusal` doc at `roleguard.go:343-344`.
3. **Commit messages.** Neither commit carries a `Pattern-Departure:` trailer, and none is needed. My directive declares no PATTERN changes, so there is nothing to check under "Declared PATTERN changes landed".

**Findings**

- **MEDIUM — consistency — `docs/overview.md:600`**
  - Summary: the overview's list of starting profiles still says "plus the darn-only `docs` … and `research` for studies" and leaves out `driver`.
  - Why it matters: the board entry's Work item asks that "the profile docs … name `driver` and what it is for", and this is the overview's profile section, which links to `internal/runprofile/doc.go`.
  - Evidence: `docs/overview.md:600`; the decision record at `_lym/discussion/decision-record.md:21`.
- **MEDIUM — consistency — `internal/heddleengine/board-policy.md:61-66`**
  - Summary: the rule "An approved bench, spike or other exploration is a `research` task…" still sends trial work to `research`. That rule carries the cap on runs, who runs each trial program, and release under full autonomy.
  - Why it matters: the diff's new line 47 sends trials, walks and test drives to `driver`. A driver task is then outside the cap-and-runner rule and its full-autonomy release, and the policy contradicts itself on where a trial goes.
  - Evidence: `internal/heddleengine/board-policy.md:47-49` against `:61-66`.
- **LOW — consistency — `internal/fabriccli/roleguard.go:4`**
  - Summary: the file header still says "A research run's darn writer may add and remove its own bench pairs." The guard now admits driver too.
  - Evidence: `roleguard.go:4` against `roleguard.go:165`.
- **LOW — consistency — `internal/fabriccli/roleguard.go:343-344`**
  - Summary: the `sandboxedRoleRefusal` doc still says "A darn writer on a research run passes on adding and removing its own bench pairs … so a research bench makes its pairs". The diff updated the other descriptions of the guard but not this one.
  - Evidence: `roleguard.go:343-344`.

I created no throwaway repositories.

**Tool calls**
1. A grep of `contracts/`, `plugins/`, `docs/research/README.md`, `PATTERN.md` and `pattern/` for mentions of the research profile or the darn-only profiles. The manifest's greps covered only `internal/`, `cmd/` and `docs/overview.md`.
2. A grep of `roleguard_test.go` and `docs/research/README.md`, to see whether a test asserts the way-forward text that names the profile. The manifest held only the diff hunks of that test.
