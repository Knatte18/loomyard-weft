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
