```yaml
lens: fix-affected-set
outcome: reported
```

Lens: fix-affected-set. For each finding whose premise is a set, I reran its search and checked that the fix covers every member.

Findings left unchecked: none. F21's clone teardown call sites (`clone.go` 540-725), F22's search (`grep -n 'HubWorkspacePath\|BeamWorkspacePath' internal/ideengine/*_test.go`) and F23's `failWithin`/`onMadeDo` users all come from searches already in context. I reran only F24/F25's set (the fabric tests that read or record a workspace file).

**1. MEDIUM — card 2, "Tests in fabric", the sentence routing every subtest that `grep -n 'assertFolders\|requireFolderNames\|window.title'` hits to `HubWorkspaceFilesForTest`.**
The search also hits `PlacesAReanchoredBeamAtItsOwnAnchorFromAnyWorktree`. That subtest asserts more than folder names: it reads the written hub and beam files and requires their bytes unchanged after a regeneration from another worktree (`hubworkspace_integration_test.go:535-565`).
This is an assertion on written files. Under the parent's added entry "Workspace file assertions live in ideengine tests" it has to move to `internal/ideengine`. The card neither moves it nor names it as a dropped assertion with a `Loosened-Check` line. With no builder installed, the byte comparison passes trivially.
Evidence: `:535 hubFile, err := os.ReadFile(path)`, `:539 beamFile, err := os.ReadFile(beamPath)`, `:562 if got, _ := os.ReadFile(path); !slices.Equal(got, hubFile)`, `:565` the same check for `beamPath`.

**2. LOW — card 2, the same sentence, for `GivesABeamMadeByMarkBeamItsFileOnTheNextRegeneration`.**
The subtest first asserts that a plain pair has no beam file on disk (`:645 if _, err := os.Stat(beamPath); !errors.Is(err, os.ErrNotExist)`), and only then checks folder names. The card's grep routes it to `HubWorkspaceFilesForTest`. With no builder installed, that absent-file check holds trivially, and the card does not say whether it moves to `internal/ideengine` or is dropped.

The rest of the F24/F25 set is covered:
- `anchorchange_integration_test.go:237` moves to `AnchorChangeListsThePairAtItsNewAnchor`.
- `TestRemove_Snapshot` and `TestRemoveLocal` drop their literal-list line.
- `slugPermittedRoots` and `checkoutPermittedRoots` in `livestate_verbs_test.go` stay, as the card states.
- The `beamcli` and `boardengine` tests are both named in the card.
- `internal/machinecli/start_test.go:214` only computes the path.

Tool calls:
1. `grep` of `HubWorkspacePath`, `BeamWorkspacePath` and `code-workspace` across test files, to rerun F24/F25's set search, which my context had only for ideengine.
2. `sed` of `livestate_verbs_test.go:290-306` and `638-650`, plus a `grep` of `machinecli/start_test.go`, to classify the new hits.
3. `sed` and `grep` of `machinecli/start_test.go:200-216`, to see whether it reads the written file.
4. An `awk` map from each `TestRegenerateHubWorkspace` subtest to its file-reading assertions, to check which subtests the card's grep routes to `HubWorkspaceFilesForTest`, since my context did not hold those subtests' bodies.
