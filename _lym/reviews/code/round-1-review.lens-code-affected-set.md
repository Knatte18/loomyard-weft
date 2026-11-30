```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I checked everything outside the touched lines that the diff's changes force. Two LOW `consistency` findings.

**Per change, the set found and whether it is covered**

- **New key `landing.batch_wait_min`**
  - `keynames.go` constant: covered.
  - `config.go`: `ConfigSpec` category Cross-pair, so `TestModules_EveryTemplateKeyClassified` holds. Covered.
  - `template.yaml`: covered.
  - `TestLoadConfig_TemplateDefaults`: covered.
  - The Warn renders the key through `keyName` (PATTERN-config-key-names): covered.
  - `pattern/PATTERN-landing.md` Gather bullet: covered.
  - `docs/overview.md`: covered.
  - `contracts/orchrole/role-landing-halts.md:6-7`: not covered (F1).
  - `contracts/recipes/{darn,jacquard,hardener,sampler}-recipe.yaml` Finalize row comments: not covered (F1).
  - `docs/research/bolt-readme-settings-study.md`: a measurement document, so it is exempt.
- **Finalize's new lock-free wait (behaviour), and the docs and rules describing Finalize's order**
  - `finalize.go` Call doc comment and `landingshed/doc.go`: covered.
  - The overview and PATTERN-landing: covered.
  - Orch role file and recipe row comments: not covered (F1).
  - `pattern/PATTERN-daemon-wakeups.md` "What counts" list: not covered (F2).
- **New seam struct `landingshed.GatherDeps`, field `Deps.Gather`**
  - `landingDeps` fills the struct, and `TestLandingDeps_EveryFieldPopulated` now walks it: covered.
  - `envkit.LandingDeps` fixture fills it: covered.
  - `//lym:seam` lines in `envkit_test.go`, `wiring_beam_test.go`, `wiring_darn_test.go`, `wiring_seams_test.go`, `landingdeps_test.go` and battencli `wire_seams_test.go`: covered.
  - `intentionallyNil` entries in battencli and loomcli: covered.
- **New `GatherRun` reader `gatherRuns` in loomcli**
  - The only caller is `landingDeps`: covered.
  - It reuses `runStatusTasks`, `peerRecipe` and `seedSlug` unchanged, so none of their consumers is affected.
- **Commit messages**
  - The two `Loosened-Check:` trailers on 3c941c32f name new `intentionallyNil` entries for the new fields. No existing assertion is widened, so no finding.
  - No `Pattern-Departure:` or `Root-Cause:` trailer is present, and none is needed.
- **Declared PATTERN changes:** the directive declares none, so nothing is raised.

**Findings**

- **F1, LOW, `consistency`**
  - Location: `contracts/orchrole/role-landing-halts.md:6`, and the Finalize row comments in `contracts/recipes/darn-recipe.yaml:305-306`, `jacquard-recipe.yaml:533-534`, `hardener-recipe.yaml:~176-177` and `sampler-recipe.yaml:~261-262`.
  - Summary: each still says Finalize merges with no lock held "then waits in the parent lock's queue". None mentions the new wait of up to `landing.batch_wait_min` before the lock. The orch role file, which the orch reads on a landing halt, and the recipe comments now leave out a wait of up to 10 minutes by default. `docs/overview.md:1431` was updated with the same sentence these lack.
  - Fix: add the overview's sentence to each.
  - Evidence: `role-landing-halts.md:6`; `darn-recipe.yaml:305-306`; grep hits at `jacquard-recipe.yaml:534`, `hardener-recipe.yaml:177` and `sampler-recipe.yaml:262`.
- **F2, LOW, `consistency`**
  - Location: `pattern/PATTERN-daemon-wakeups.md`, the "What counts" list.
  - Summary: the background lists every wait longer than a minute with its poll spacing, for example the parent lock wait and PR-Review's wait. It says only "a bounded wait that ends within a minute is outside the rule". The new batch wait in `internal/landingshed/finalize_gather.go` lasts up to `landing.batch_wait_min` and polls from 5 s doubling to 30 s, yet the diff does not list it.
  - Fix: add a bullet naming `internal/landingshed/finalize_gather.go` and its 5 s to 30 s spacing.
  - Evidence: `pattern/PATTERN-daemon-wakeups.md`, the "What counts" list and its closing line "A bounded wait that ends within a minute is outside the rule."; `finalize_gather.go:233-238` in the diff.

**Tool calls**

1. grep of `contracts/orchrole`, the recipes and `cmd/lym/daemonwakeups_test.go` for text describing Finalize's lock and queue order. The manifest named the files holding `batch_max` but not their wording.
2. sed of `role-landing-halts.md:1-14`, `darn-recipe.yaml:300-312`, and a grep of the hardener and sampler recipes and the daemon-wakeups guard. This read the exact wording those files carry.
