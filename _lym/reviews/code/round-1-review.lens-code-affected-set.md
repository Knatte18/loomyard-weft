```yaml
lens: code-affected-set
outcome: reported
```

Lens `code-affected-set`: what the diff forces outside the lines it touches.

**Per change, the affected set**

| Change | Set found | Covered? |
|---|---|---|
| New leaf package `internal/landingcore` | `pattern/PATTERN-leaf-packages.md`, leaf import test, `docs/overview.md`, landingshed import allowlist, `cmd/lym` ratchet | covered |
| Finalize, PR-review, fixer and gate rules moved out of `landingshed` | `landingshed/doc.go`, file headers, `PATTERN-landing`, `PATTERN-sole-parsers`, `PATTERN-daemon-wakeups` (the loops stay in the files it names), `loomcli` callers of `DirtyParentRefusal` and `AcceptFixReview`, `PATTERN-loom-core` | covered, except `PATTERN-loom-core` (F5) |
| `fabricengine` rules moved to `fabriccore` | both `doc.go` files, engine builder cap, `PATTERN-fabric-core`, `PATTERN-fabric-boundary` | covered |
| `fabriccli` anchor and remove rules moved | CLI signatures and messages, `doc.go`, inventory rows | covered |
| `pairteardown` choices in `rules.go` | `doc.go`, `teardown.go` and `followup.go` comments (the named test exists and pins the rows), `PATTERN-run-fsm` holders (those tests are kept) | covered |
| `gitrepo` push rules | stderr inventory row, `doc.go` | covered, except F5's neighbour F6 |
| Deleted `gitrepo` tests and files | `PATTERN-single-repo-hub`, `PATTERN-tent-git-writes`, test headers, `pull.go` comments | **`pull.go` not covered (F1)** |
| "Stand-ins went" docs edits | research preamble, README index, inventory rows | **wrong (F2)** |
| Removed or weakened assertions | commit `Loosened-Check:` trailers | **not covered (F3, F4)** |
| Stencils | none changed | n/a |

**Findings**

- **F1. MEDIUM, consistency. `internal/gitrepo/pull.go:38` and `:43`.** Both comments say `pull_test.go` enforces that no raw `fatal:` text leaks, but the diff deletes `pull_test.go` and drops that check.
  - `TestPushAndFetchFlow/FetchAndPull` asserts only `err != nil` and an unmoved HEAD.
  - Line 43 justifies a pinned raw-git site by that test.
  - `pull.go:78` points at `fetch_integration_test.go`, which still exists.
  - `doc.go:182` still states the behaviour.

- **F2. MEDIUM, consistency. `docs/research/no-fake-other-modules.md:12` and `docs/research/README.md:620`.** Both say "the landing, teardown and fabric CLI stand-ins that a real module over a hub could replace went, bar the standing fakes", which is not true for landing or teardown.
  - The figures file's `## Deleted tests` shows that landingshed removed one tier0 test and no stand-in.
  - The inventory's own pairteardown rows say "Not removed" for `fakeSubstrates`, `runFakes`, `removeRecorder` and `recordingRemover`, all with verdict `real`.
  - The landing rows in `loom-landing.md:42-48` say "Removed elsewhere" for stand-ins that every earlier user still uses.

- **F3. MEDIUM, consistency. Commits `8286cb8bb` and `9f753faff` (`internal/fabriccli/remove_test.go`, `internal/pairteardown/endedpair_integration_test.go`).** Assertions were removed with no `Loosened-Check:` trailer.
  - The `TestRemover` rows `ReconcileErrorRefusesWithNoTeardown` and `StoppedVerdictRefusesWithNoTeardown` asserted that no teardown ran (`teardown saw %+v, want no call`). No remaining tier0 row asserts that a refusal returns before the teardown. The `fabriccore` rows pin only the choice. The pair-life flow covers the stopped case through real state, but no test covers a reconcile or local-reading error in `remover.run` on this destructive verb.
  - `ABattenRunDirectoryNamingThePairRefusesTheRemoval` asserted the reason "a batten run directory names it". The flow's replacement `requireRefused` accepts any error.

- **F4. MEDIUM, decision. Commit `c17858b17`.** The trailers give no measured cause.
  - `TestPull` and `TestRemoteURL` are justified by "it pins message wording". Card 23 asks for that deletion, but no figure names a cause.
  - The writer pairs dropping from 4 to 3 (`flows_integration_test.go`, `ConcurrentFetchesAndPushesAllSucceed`) is justified by "no lock failure in one tier1 run of 446 passes". A passing run of the weakened step is no cause for weakening it, and no card asks for it.

- **F5. LOW, consistency. `pattern/PATTERN-loom-core.md:27`.** It says a rule a landing engine owns, "such as `internal/landingshed`'s", "is tested in that package". Those rules are now tested as rows in `internal/landingcore`.

- **F6. NIT, consistency. `internal/gitrepo/doc.go:205`.** "broadrig_test.go builds the scratch repositories and remotes of every test" is not so: `gogit_test.go:46` and `:79`, `flows_integration_test.go` (`TestTreeStreamFlow`'s store) and `treepack_integration_test.go:28` and `:77` build their own.

**Tool calls**

1. Grep of `pull.go`, `runread_test.go`, `PATTERN.md` and the `landingshed` mentions in docs, pattern and contracts: the manifest lacked the `pull.go` comments and the rule documents that describe the moved rules.
2. `PATTERN-daemon-wakeups` text and a grep for `git init`/`clone` in the `gitrepo` tests: neither was in context, and both describe changed code.
