---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:24
    summary: The change description says a beam project entry naming a profile in its own profile field now fails at Seed-Child, but the board refuses a profile field on any project, so that path cannot occur.
    fix: "In `_lym/landing/summary.md`, replace the second `## Design decisions` bullet (lines 24-26, opening \"A beam project entry naming a profile\") with: \"A beam project carries no `profile` field, since the board refuses one on a project, so a pawl run takes `defaults.pawl` when the hub set one, else the hub's own config, which is what the dropped block amounted to.\" Keep the semantic line breaks of the surrounding bullets."
---

### [LOW] The change description claims a Seed-Child refusal for a beam entry's own profile, a path the board rules out

**Location:** `_lym/landing/summary.md:24`

**Issue:** The `## Design decisions` bullet says "A beam project entry naming a profile in its own `profile` field now fails at Seed-Child when that profile holds no pawl block".
`checkProjectFields` in `internal/boardengine/task.go:349` refuses any project that carries `profile`, and `internal/boardengine/doc.go:15` states a project carries no profile.
Seed-Child reads `task.Profile` (`internal/battencli/wire.go:1616`), which is always empty for a beam project,
so a pawl run takes `profiles.Default("pawl")` or, with none, the hub's own config (`internal/battencli/runsettings.go:34-43`).
The described failure mode does not exist; the bullet misleads a reader weighing the change's reach.

## Rejected

- The removed per-profile `pawl code` rounds assertion in `TestTemplateLadder` is no loosened check: the board entry asks for that behaviour to go, and the diff replaces it with a stricter refusal assertion and a `Default(pawl) == ""` assertion.
- `internal/configsync/testdata/profiles-flat.yaml` still naming pawl is no leftover reference: it is a fixture of the template from before the key move, and its test compares against the live template.
- `docs/research/bolt-readme-settings-study.md` still showing `pawl light` is a dated study, exempt as a measurement report.
- No `Root-Cause:` trailer is owed: the board entry asks to drop settings nothing reads, not to fix a bug.

## Focus notes

- Premise and reach: Seed-Child (`prepareRunSettings`), `checkProfiles`, `writeRunUsage` and the defaults line all read profiles through `runprofile.Load`; with no pawl default a pawl run seeds only its task settings, and a beam project cannot name a profile, so no run is refused beyond what the entry asks. The change description misstates this one path (F1).
- Upgrade path: `hubreconcile`'s walk runs `ReconcileHubWideAt` and then each reinterpretation in registry order; a shipped default follows the base, a repointed default is dropped by `ReinterpretPawlDefault`, an alias or merge-key default is flagged for a hand edit, and arras and pawl drops on one file touch separate keys before the jacquard carry, which reads only tapestry and jacquard keys.
- Leftover references and comments: none outside dated research and the historical fixture; the `doc.go` claim that tapestry's and darn's Code-Review perches read `loom.code` matches the template, whose sampler and jacquard blocks also set it without contradicting the sentence.
- Tests: both pawl rows of the configsync test and the `TestTemplateLadder` pawl checks fail when the reinterpretation or the template change is missing.
- Merge danger: `one-way` fits a reinterpretation that rewrites a hub's committed profiles file once; `profiles` covers what the diff can break.
