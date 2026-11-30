```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens, mapping each behaviour the diff adds or changes to the test row that would fail if it broke. Nothing was run; every verdict comes from reading the code.

**Behaviour → pinning test**

| Behaviour | Pinned by |
|---|---|
| heddle `Passage` slug and engine, `FileEntries` | `TestRenderer_EntryKeys` |
| `Show` and `Passages` keep their texts | `TestRender`, `TestShowAndPassagesReadTheShippedLayerFirst` |
| `cmd/lym` reader converts `Passages` and `FileEntries` into `Standing` | none (F1) |
| zero `Standing` on empty dir, no reader or reader error | Claude `TestPrepare_AppendsStandingPassages` |
| passage item named by slug | Codex `TestPrepare_AppendsStandingPassages` |
| manifest write and read, verdict, `Omitted`, unknown key, `MissingItems` | `TestManifest_Record` |
| manifest copy outlives cleanup; failures don't fail the run | `TestRunner_Start_KeepsTheManifestCopy` |
| no copy for a launch whose strand never registered | none (F8) |
| sweep and strand lookup skip `manifests` | `TestSweepOrphans_AgeGuardAndLiveGuid`, `TestFindRunByStrand` |
| `ListedSkills`; `Plugin` and `Hook` | `TestUserSetup_SkillListing`, `TestUserSetup_PluginSessionStartContexts` |
| unrun hook adds no warning | `TestPrepare_UserSetup/UnrunHookAddsNoWarning` |
| Claude manifest items per spec and config; unmarked local file | Claude `TestPrepare_WritesTheManifest` |
| Claude keys for an anchor below the repository root, or with no repository | none (F3) |
| refuse-raw guard row in either manifest | none (F4) |
| Codex manifest items, pointer vs fallback, unmarked override, omitted verdict | Codex `TestPrepare_WritesTheManifest` |
| manifest write failure refuses the launch (both engines) | none (F5) |
| `NewWithSeams` hands seams to Codex | `TestNewWithSeams_CodexTakesTheGivenSeams` |
| `seatengine.Specs` equals the started specs | `TestSpecs_MatchTheStartedSpecs` |
| `Compare`, `PromptItems`, `Unmet`, `UnrunHooks`, `PrepareEach`, `seatsOf` | `TestCompare` |
| `ConfiguredSandbox` | `TestSeats_CodexManifestHoldsClaudes` |
| per-seat and per-producer parity | `TestSeats_…`, `TestProducers_…` (gaps: F4, F6) |
| burler catalog holds the assistant and fanned seats | none (F7) |
| literal scan | `TestLaunchSpecLiterals_AreListed` |
| `Report` and `LookupSeat`, temp-dir removal | `TestReport` |
| verb output and exit code; positional argument | `TestManifestCmd`, `TestCommand_PositionalArgValidation/ManifestNoArgs` |
| verb's production wiring (`currentWorktreeReport`) | none (F2) |
| moved driver prompt and batten-watch reading | moved tests |

**Findings**

**F1. MEDIUM, design. `cmd/lym/main.go:182-204`**
No test fails if the installed reader drops `FileEntries`, swaps them with `Passages`, or mishandles an error.
- Production `heddle-file/<slug>` items would then silently vanish from both manifests, and the parity test installs its own reader.
- Evidence: `cmd/lym/prerunseams_test.go` only checks that `shuttleengine.InstallPassageReader` is called, and says the install is skipped under `testing.Testing()`. The conversion is therefore reachable by no test unless it is moved out of the closure.

**F2. MEDIUM, design. `internal/shuttlecli/manifest.go:27-56` (`currentWorktreeReport`)**
No test covers the verb's production wiring.
- Replacing `NewWithSeams(UnrunHooks, ConfiguredSandbox)` with `shuttleengines.New` would make `lym shuttle manifest` run plugin hooks and the sandbox probe, which D10 forbids, and every test would still pass.
- The slug fallback to `layout.WorktreeName` is uncovered too.
- Evidence: `internal/shuttlecli/manifest_test.go` stubs `manifestReport`.

**F3. MEDIUM, design. `internal/shuttleengine/claudeengine/manifest.go:133-141,174-197`**
Claude's instruction-source keying is tested only with the anchor as its own repository root.
- No row covers a root-relative key such as `sub/CLAUDE.md`.
- No row covers card 3's no-repository case: only `CLAUDE.md` is listed, the global and above-root files are dropped, and the launch goes on.
- Every row of Claude's `TestPrepare_WritesTheManifest` writes `.git` at the anchor. A key mismatch with Codex for a sub-folder anchor would pass, because the parity fixture is also root-anchored with no repository `CLAUDE.md` (F4).

**F4. MEDIUM, design. `internal/shuttleparity/fixture_test.go`, `newParityFixture` file map**
The parity fixture leaves compared items unexercised, so dropping their Codex delivery does not fail the parity test. The acceptance criterion says "dropping any one Codex delivery from `Prepare` fails the test".
- **Repository `CLAUDE.md`:** the fixture writes none at or below the anchor (only `CLAUDE.local.md`, `AGENTS.override.md` and the global file). The `project_doc_fallback_filenames` setting and the pointer passage are never compared.
- **Refuse-raw guard row:** the fixture writes no `gate.yaml` with `refuse_raw`. Both engines' unit tests also build their expected rows with `shellguard.Rows(…, nil)`, so no test at all would catch either manifest or launch losing that row from the manifest's list.

**F5. LOW, design. `internal/shuttleengine/claudeengine/claudeengine.go:294-296`, `internal/shuttleengine/codexengine/codexengine.go:274-276`**
Neither engine has a test that a manifest write failure refuses the launch and names the path (cards 3 and 4). A swallowed error would pass. A directory placed at `<runDir>/manifest.json` would drive it.

**F6. LOW, design. `internal/shuttleparity/seats_test.go`, `producers_test.go`**
Neither parity test asserts that the reference manifest holds anything.
- `Compare` over an empty Claude manifest returns nothing, so a channel that Claude's `Prepare` or the fixture stops producing drops out of parity silently.
- Claude's unit test pins `Prepare`'s channels, but nothing pins that the fixture still yields each of them. The only positive assertion is the Codex `workspace-write` setting.

**F7. LOW, design. `internal/shuttleparity/seattables.go`, `buildBurlerTables`**
No test fails if `opts.Assist`, the fan keys or the second `SeatTables` call is removed.
- The assistant and forking burler seats would leave the catalog.
- The literal scan is static: it lists `Engine.assistSeat` as a holder whether or not `Build` reaches it.
- `TestSeats_…` asserts no seat names.

**F8. LOW, design. `internal/shuttleengine/run.go:740-741`**
No row fails if `copyManifest` moves above the strand registration or `saveRunState`. Card 2's "an attempt that fails before then leaves none" is unpinned: every row of `TestRunner_Start_KeepsTheManifestCopy` starts successfully.

**Tool calls**
1. One Bash call reading `cmd/lym/prerunseams_test.go` and grepping the three engine and shuttle `template.yaml` defaults. The context lacked the install-seam test's assertions, and whether the batching nudge and `deny_python` are on by default in the parity fixture. Both are on, so neither is a finding.
