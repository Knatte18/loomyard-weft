```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the new `internal/stopclass` package and its pattern entry force outside the lines they touch.

**List, per change, the set found and whether it is covered:**

- **New exported API** (`Class`, `Level`, `Verdict`, `Settle`, `Decision`, `BoundUnlimited`): nothing outside the package calls or reads it. A search over `.go` and `.md` outside `internal/stopclass` and the records found no use. Nothing outside is left wrong.
- **`Level` values "false", "true", "unattended"**: these match `beamsetting.AutonomyOff`, `AutonomyOn` and `AutonomyUnattended` (`internal/beamsetting/beamsetting.go:60-65`). `dobbyengine.AutonomyLevel` takes the same strings (`internal/dobbyengine/config.go:45-50`). `LookupAutonomy` reads a refused value as `AutonomyOff` (`internal/dobbyengine/tasksetting.go:51-57`), so the one lookup returns no other string. Covered.
- **New leaf package vs the PATTERN-leaf-packages rule**: the background gains a `## internal/stopclass` section (`pattern/PATTERN-leaf-packages.md:175-179`). The `PATTERN.md:11` summary names only `fabriccore` and `fabriclayout`, so it needs no edit. The enforcement test `internal/stopclass/leaf_enforcement_test.go` is there, built like its peers (`internal/secretpath/leaf_enforcement_test.go`). Covered.
- **Docs that map packages**: `docs/overview.md` holds a tree of packages that lists some leaves, such as `durfmt` (line 367), `sleepjournal` (371) and `toolfloor` (382). Other leaves, such as `secretpath`, `haltnote` and `runfsm`, are absent from it. No PATTERN or CLAUDE rule requires a new package there, and no test reads it, so it is no forced member. Not a finding.
- **Commit messages and departures**: neither commit in the range carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: the task fixes no bug and loosens no existing test. Covered.
- **Declared PATTERN changes**: this round's directive declares none, so there is nothing to check. The record's constraint "PATTERN-leaf-packages: `internal/stopclass` (new) imports only the standard library and does no I/O" is landed at `pattern/PATTERN-leaf-packages.md:177`.
- **Stencil wording**: the diff changes no stencil. Not applicable.
- **The repository's own rules**:
  - PATTERN-test-speed: every test opens with `tiergate.Require(t, 0)`, and `testmain_test.go` is a support file with no tier.
  - PATTERN-test-isolation: the package runs under `tmuxkit.Main`.
  - PATTERN-config-key-names: the `Level` doc comment names `beam.autonomy` in full.
  - All covered.

**Findings:**

1. **LOW**, consistency, at `pattern/PATTERN-leaf-packages.md:179`. The rule document says in the present tense that "the driver, the dobby and tests read one answer". At HEAD, neither the driver nor the dobby imports `stopclass` (the search found no caller). The sentence also lists consumers by name, which goes stale when they change. Evidence: `pattern/PATTERN-leaf-packages.md:179`; the grep for `stopclass` outside the package returned only the package's own files. Suggested fix: state the rule alone, "no other package decides who settles a stop class", or name the readers as a group.

**Tool calls:**
1. grep for docs and registries naming the peer leaves `secretpath` and `sleepjournal`: to find the doc set a new leaf package must land in, which the manifest lacked.
2. grep `PATTERN.md` for its leaf line, and code for a central leaf registry: to check the summary line and whether a registry lists the leaves, which the manifest lacked.
3. grep `docs/overview.md` for leaf entries, and the spawn test for its leaf mention: to check whether the overview tree lists every leaf.
4. grep `docs/overview.md` coverage and any rule or test that reads `overview.md`: to check whether a rule forces a new package into the overview.
