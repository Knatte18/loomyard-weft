```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the decision that asks for it (lens code-scope).

**Decisions**

The decision record has no `Added after Discussion` entries, so these are the goal points of the board entry.

- **G1:** an evaluation run whose branch changes a repository path halts before it lands, the same halt a dossier run has. Built by C1, C2 and C4.
- **G2:** the halt has a darn setting of its own. Built by C3 and C4.
- **G3:** the check sits on a row an evaluation runs. Built by C1 and C2. The row's gate is `darn.no_change`, which is independent of `darn.dossier`.
- **G4:** `goal-evaluation` lands first. This is a precondition with nothing to build. It is met, since the review base already holds the `evaluation` profile that the diff edits.
- The paragraphs on the arbiter's ruling and on why the work was left out are background and ask for no change.

**Changes**

| Change | Where | Traces to |
|---|---|---|
| C1: the `No-Change-Check` producer | `loomshed/nochangecheck.go`, the `loomshed.go` constant, `shedrecipe/entries_nochangecheck.go`, `registry.go`, `Env.TaskChangedPaths` in `recipe.go` | G1, G3 |
| C2: the recipe row between `Dossier-File` and `PR-Review` | `darn-recipe.yaml` | G1, G3 |
| C3: the `darn.no_change` setting | `darnengine/config.go`, `darnengine/template.yaml` | G2 |
| C4: the `evaluation` profile sets it | `runprofile/template.yaml` | G1, G2 |
| C5: `taskChangedPaths` extracted from `dossierFileDeps` and wired in `wireDarn` | `loomcli/darnwiring.go` | Forced by C1: a second caller needs the same reader, and `Dossier-File` behaves as before |
| C6: interrupt policy and timing phase for the new row | `interruptpolicy.go`, `timingspans.go` | Forced by C1 and C2 |
| C7: docs | `docs/overview.md`, the `doc.go` of `darnengine`, `loomshed` and `runprofile`, the recipe and template header comments | Forced by C1 to C4 |
| C8: tests that list rows, engines, keys, seams or profile values | `battencli`, `configreg`, `loomcli`, `loomrecipe`, `reportengine`, `runprofile`, `shedrecipe`, and the fixture in `envkit` | Forced by C1 to C4 |
| C9: `TestNewDarn_Routing` takes a switch name and drives the new row | `loomrecipe/darnrecipe_test.go` | Covers G1 and G3; the helper's new signature is forced by that coverage |

- No change traces to nothing.
- The `timing_test.go` swap in C8 replaces one of two `legacyFrictionReflectRow` entries. The other still ends the list, so it drops no requested behaviour.
- The commit has no `Pattern-Departure:` trailer, and nothing in this trace needs one.

**Findings**

None. Every decision that asks for work is built, and every change traces to a decision or is forced by one that does.

**Tool calls**

None made, and no throwaway repository created.
