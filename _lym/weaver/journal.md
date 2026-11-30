## Batch 01-heddle-standing-keys, attempt 1

shuttleengine.StandingPassages now returns a Standing{Passages, FileEntries} of Passage{Slug, Text, Engine};
cmd/lym's newRoot installs the reader that fills both. No engine reads FileEntries yet.
The claude-file and codex-file rows of heddle's targetTable now carry Engine.
The claudeengine and codexengine doc.go files were left untouched, as the card says.

Reads:
- `internal/shuttleengine/passages.go`: Passage, Standing, PassageReader, InstallPassageReader, StandingPassages
- `internal/heddleengine/render.go`: Passage, Show, Passages, FileEntries, passagesOf
- `internal/shuttleengine/claudeengine/claudeengine.go` lines 255-285: Claude Prepare's passage collection and append-system-prompt write
- `internal/shuttleengine/codexengine/codexengine.go` lines 155-200: Codex Prepare's instruction items, standing passages included
- `internal/shuttleengine/codexengine/developerinstructions.go`: instructionItem, passageItems, the argument cap refusal

## Batch 02-manifest-record, attempt 1

Names the card left open: ManifestChannel constants are Channel* (ChannelSkillLoad, ChannelGuard, ChannelSettings, ...),
ManifestDelivery constants are DeliveryDelivered, DeliveryNative, DeliveryOmitted.
Signatures: WriteManifest(runDir, Manifest) error; ReadManifest(runDir) (Manifest, found bool, error);
MissingItems(from, in Manifest) []ManifestItem.
UserSetup.ListedSkills and InstructionItem/OmittedHook Plugin and Hook are declared and unset; card 3 fills them.
WriteManifest and Manifest.Omitted have no production caller until an engine's Prepare calls WriteManifest;
only MissingItems has a testOnlyCodeAllowed entry, as the card says.
The card gate runs a comment lint that rejects a comment sentence wrapped mid-phrase or an over-long line.

Reads:
- `internal/shuttleengine/manifest.go`: Manifest, ManifestItem, channel and delivery constants, WriteManifest, ReadManifest, MissingItems, copyManifest, WebsterForkDenyKey, ErrHookUnrun
- `internal/shuttleengine/usersetup.go`: UserSetupSource, UserSetupRequest, UserSetup, InstructionItem, OmittedHook, HookRun, HookRunner
- `internal/shuttleengine/run.go` lines 640-745: Runner.launch from createRunDir and Prepare to the saved run record and the manifest copy
- `internal/shuttleengine/fakes_test.go` lines 278-360: fakeEngine and its PrepareHook

## Batch 03-claude-manifest, attempt 1

Both engines' Prepare now write manifest.json; each engine's manifest.go builds it from candidates filtered against the written artifacts.
Keys fixed here: prompt-engine/hand-written, question-deny, batching-nudge, deny-notice, creel-trust, subagent-passage,
heddle-file/<slug>, plugin-context `<plugin@marketplace>/<hook command>`.
Settings items: Claude `settings.json`; Codex `sandbox` and `developer_instructions`.
Neither engine adds an edit-directive item.
Claude resolves its user setup with no hook runner; a setup that does not resolve is logged and its items are left out, and the launch goes on.
pattern/PATTERN-engine-parity.md already names the internal/shuttleparity tests and `lym shuttle manifest`, which do not exist yet;
the cards that add them should check its wording against what they build. It was written without the decision record's D10 text.
Only the card packages' tier0 tests ran; guard tests, dependent packages, tier1 and tier2 did not.

Reads:
- `internal/shuttleengine/manifest.go`: Manifest, ManifestItem, channels and deliveries, WriteManifest, ReadManifest, MissingItems
- `internal/shuttleengine/claudeengine/manifest.go`: Claude's claudeManifest, manifestInputsFor and manifest keys
- `internal/shuttleengine/codexengine/manifest.go`: Codex's codexManifest, manifestInputsFor and how each item is matched on the launch line
- `internal/shuttleengine/codexengine/codexengine.go` lines 116-290: Codex Prepare, up to the manifest write and the returned launch
- `internal/shuttleengine/claudeengine/claudeengine.go` lines 125-315: Claude Prepare, up to the manifest write and the returned launch
- `internal/shuttleengine/codexengine/fixture_test.go`: newRepoFixture, addWorktree, writeCodexConfig, newEngine
- `internal/shuttleengine/claudeengine/prepare_test.go` lines 69-105: engineWithAnchor and engineWith

## Batch 05-engines-with-seams, attempt 1

shuttleengines.LaunchSeams{RunHook, SandboxProbe} and NewWithSeams(cfg, dirs, seams) exist; a nil RunHook is claudeengine.RunPluginHook.
Card 8 deletes the testOnlyCodeAllowed entry internal/shuttleengines.NewWithSeams: New calls build itself, so NewWithSeams has no caller.
A plugin context reaches a Codex launch in a fixture only with the plugin listed in installed_plugins.json and claude's session_scope disabled.
Only the card package's tier0 tests ran; the cmd/lym guards, dependent packages, tier1 and tier2 did not.

Reads:
- `internal/shuttleengines/shuttleengines.go` lines 17-165: LaunchSeams, the registry's constructors, New, NewWithSeams, build
- `internal/shuttleengines/codexlaunch_test.go` lines 16-116: writeFixtureFiles, newCodexLaunchFixture and the seamed Codex launch test
- `internal/shuttleengine/codexengine/codexengine.go` lines 53-86: codexengine.Seams and NewFromConfig
- `cmd/lym/testonlycode_linux_test.go` lines 41-64: testOnlyCodeAllowed
