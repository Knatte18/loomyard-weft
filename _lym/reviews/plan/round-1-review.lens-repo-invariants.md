```yaml
lens: repo-invariants
outcome: reported
```

Lens: repo-invariants. I checked each card for test seams, tier tags, doc text a card makes false, and card order.

**Per card: each invariant checked, held or broken**

- **Card 1**
  - Held: the new tier0 tests carry one tier each, and `testmain_test.go` is an untagged support file that calls `testmain.Main` (`PATTERN-test-isolation`).
  - Held: the leaf scan's `//lym:guard` and `//lym:watch` match the fabriccore model (`internal/fabriccore/leaf_enforcement_test.go:13-27`). `AssertImportAllowlistNoStale` with an empty allowlist has nothing to go stale.
  - Held: the `docs/overview.md` package tree and the leaf-packages section are both targeted.
  - Held: `wayForwardSteps` is named in no `pattern/` or doc file.
  - Held: card order, since it is the first card.
- **Card 2**
  - Held: no field is added to a reflectively sealed struct; the `//lym:seam` set is `Config`, `Geometry`, `RenameTooling` and `RunDeps`.
  - Held: `reset.go` (496 lines) is far from the cap.
  - Held: `PlanReset`'s behaviour is unchanged, so the engine's `doc.go` stays true.
- **Card 3**
  - Held: the git reads stay in `gitwrap.go`, the file the raw-git-mutation guard exempts by name (`cmd/lym/rawgitmutation_test.go:37`).
  - Held: `gitwrap.go` is 912 lines, under the cap.
- **Card 4**
  - Held: no seam struct changes. `auditledger.go` and `findingtext.go` are small.
- **Card 5**
  - Held: `verifygate.go` keeps `verifytree.Verify` and `Hold`, which `TestVerifiedTree_PlanVerifySitesCallVerify` (`cmd/lym/verifiedtree_test.go:20,67`) requires; the card says the closure keeps every seam call.
- **Card 6**
  - Held: it lowers `recoverbatch.go`'s ratchet entry (1037, `cmd/lym/filelength_test.go:53`). `recordbatch.go` is 943 lines.
- **Card 7**
  - Held: it lowers `runlevel.go`'s ratchet entry (1465, `cmd/lym/filelength_test.go:54`).
- **Cards 8 to 10**
  - Held: no seam struct changes, no file near the cap, no doc text made false.
- **Cards 11 and 16**
  - Held: the rig files are untagged support files with no test function.
  - Held: no rig name collides with an existing name (searched for `cliRig`, `webRig`, `builderCallCap`, the rig constructors and the flow test names in both packages).
- **Cards 12 to 14 and 17 to 20**
  - Held: each new or edited flow file holds tier1 tests only. Each one that uses `PutFirstOnPath` or `t.Setenv` is declared serial.
- **Card 15**
  - Held: no pattern background or doc names a websterengine test it deletes.
  - Held: the `//lym:seam` marker move is covered by step 6.
  - Held, with a condition: the tree-sitter link guard stays satisfied while the kept part of `fakeIndex` still wraps `planglyph.NewSlottedIndex` (`internal/websterengine/gitfake_test.go:101`). `internal/websterengine` is on the allowed list at `cmd/lym/treesitterlink_integration_test.go:26`.
  - **Broken:** the file-length ratchet (finding F1).
- **Card 21**
  - Held: the three pattern backgrounds, `cwdMutationSubjectFiles` with its watch lines, and the `pathRules` comment are all targeted.
  - **Broken:** the research preamble and index entry (finding F2).
  - **Broken:** the cwd guard's contract text (finding F3).
- **Card 22**
  - Held: both builder-cap tests are tier0 and read only their own package directory, so they need no `//lym:guard`, as `internal/loomcli/builderbudget_test.go` has none.

**Findings**

- **F1. MEDIUM, consistency, card 15 (`_lym/plan/15-engine-cut.md`, step 5 and the opening of the Intent).**
  - Card 15 may delete production functions nothing calls after the cut. If any of them sit in `internal/websterengine/runlevel.go` or `recoverbatch.go`, those files shrink.
  - The ratchet is exact: a listed file below its entry fails with "under its ratchet entry of N; lower the entry" (`cmd/lym/filelength_test.go:85`).
  - Card 15 does not target `cmd/lym#fileLengthRatchet`, so its gate would fail.
  - Fix: add `cmd/lym#fileLengthRatchet` to card 15's **Edit:** list, with an Intent line that lowers or removes the `runlevel.go` and `recoverbatch.go` entries to the length the cut leaves.
- **F2. LOW, consistency, card 21 (`_lym/plan/21-cli-cut.md`, step 7).**
  - Card 21 acts on the no-fake-other-modules study: it removes CLI stand-ins such as `statusFailingGit` and edits the `webstercli` rows of `webster-shed.md`.
  - It does not update the study's preamble `outcome` in `docs/research/no-fake-other-modules.md`, nor its index entry (`docs/research/README.md:619`), as `PATTERN-research-preamble` requires.
  - Card 15's outcome line names only the engine's git and code-index fakes.
  - Fix: add both docs to card 21's **Edit:** list, and extend the outcome and index line with the CLI stand-ins the cut removed.
- **F3. LOW, consistency, cards 21 and 16 (`_lym/plan/21-cli-cut.md` step 7, `_lym/plan/16-cli-rig.md`, `cliRig.run`).**
  - The cwd guard's contract says each subject file "must drive its module through clihelp.ExecuteIn at an explicit cwd" (`cmd/lym/cwdmutation_test.go:3`). Each entry's Why reads "migrated onto the clihelp.ExecuteIn seam" (`cmd/lym/cwdmutation_test.go:30`).
  - Card 21 adds `broadrig_test.go`, `bracketflow_test.go`, `resetflow_test.go` and `wiringflow_test.go` to that set. But card 16's `run` executes through `clihelp.Execute`.
  - The scan checks only chdir tokens, so it passes, but the entries make the guard's stated contract false.
  - Fix: have `cliRig.run` use `clihelp.ExecuteIn` at the pair's worktree, or word the new entries' Why to what the files do.

No throwaway repositories were created.

Tool calls:
1. Searched `pattern/`, `PATTERN.md`, contracts, `cmd` and the docs for names of both packages' tests, helpers and edited files. The manifest's outside-reference search did not cover engine test names in `pattern/` or `cmd`.
2. Read `cmd/lym/verifiedtree_test.go`, the ratchet logic in `filelength_test.go`, the line counts of the edited files, and searched for name collisions. Guards on files the cards edit were not in the manifest.
3. Checked which engine tests import hubforge, the tree-sitter allowed list, the refusal scan's roots and the research index entry. These were needed for the link-guard and preamble checks.
4. Read which websterengine tests link planglyph or tree-sitter, to check whether card 15's deletions break the allowed-list guard.
5. Read the scankit leaf-scan helpers, the fabriccore leaf test markers, and the `doc.go` statements of both packages. These were needed for card 1's scan and the doc-text check.
