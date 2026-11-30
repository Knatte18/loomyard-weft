```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**Per change, the affected set and whether it is covered**

1. **Template drops `defaults.pawl` and the pawl blocks** (`internal/runprofile/template.yaml`).
   - Readers:
     - `runprofile.Load`, `Default` and `Settings`.
     - `battencli/runsettings.go` `prepareRunSettings`, which is Seed-Child.
     - `loomcli/sharedbootstrap.go` `writeRunUsage`.
     - `hubgeom/beammodes.go` `readHubSettings` and `boardengine/beammodes.go`, which render the defaults line.
     - `configreg/runsettings.go` `checkProfiles`.
   - Tests:
     - `TestLoad` defaults, updated.
     - `stepProfiles` in `boardcli/verbs_test.go`, updated.
     - `TestTemplateLadder`, updated.
     - The configsync flat-fixture test "the untouched file takes the new template", which compares against the live template and needs no edit.
   - Fixture: `configsync/testdata/profiles-flat.yaml` still names pawl. It is a deliberate snapshot of an older template, so it is correct.
   - Docs: `docs/overview.md:555`, updated, and `runprofile/doc.go`, updated. The template's own header lists no recipes, so it needs no edit. `docs/research/bolt-readme-settings-study.md:105` still shows "pawl `light`", but it is a dated study, which the rule exempts.
   - Covered.
2. **New reinterpretation `profiles-pawl-default-dropped`, and `ReinterpretArrasDefault` refactored into `dropUncoveredDefault`.**
   - The registration in `configreg.go:171` is covered.
   - The order test in `configreg_test.go:94` is covered.
   - The configsync upgrade test is covered.
   - The existing arras test `runprofile/reinterpret_test.go:188-196` still calls `ReinterpretArrasDefault` with its signature and messages unchanged, so it is covered.
   - `pattern/PATTERN-config-layers.md` says "a meaning change ships a reinterpretation". This diff ships one, so it complies.
   - Covered.
3. **`runprofile/doc.go` comment on which perches read `loom.code`.** No other doc states this. Covered.
4. **PATTERN declared changes.** My directive declares none. No `Pattern-Departure:` or `Loosened-Check:` trailers appear in the range's commits (`git log` seen in context). Nothing to check.
5. **Change description at `_lym/landing/summary.md`.** It describes Seed-Child's behaviour for beam entries, and that part is left wrong (finding 1).

**Findings**

1. **LOW · consistency · `_lym/landing/summary.md:24-25`.** The description says "A beam project entry naming a profile in its own `profile` field now fails at Seed-Child". The board refuses any project entry that carries a `profile` field, so that path cannot happen. The text describes behaviour the code does not have.
   - Evidence: `internal/boardengine/task.go:349` (`checkProjectFields` refuses `profile` on a project) and `internal/boardengine/doc.go:15`.
   - Fix: drop the bullet, or replace it with a statement that a beam project carries no profile, so a pawl run always takes `defaults.pawl` or the hub's own config.

**Tool calls**
1. grep for leftover `pawl: light`-style defaults and for callers of the arras reinterpretation. My context did not cover tests outside the diff.
2. grep for text tying profiles to pawl in docs, contracts and specs. My context had only filenames, not matching lines.
3. grep for the defaults-line wording ("Default profiles") in non-research docs. My context did not have the rendered line's other mentions.
