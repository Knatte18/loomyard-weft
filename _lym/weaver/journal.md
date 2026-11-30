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

## Batch 06-seat-parity, attempt 1

internal/shuttleparity exists: ReferenceEngine, ComparedEngine, UnrunHooks, ConfiguredSandbox, PromptItems, Unmet,
PrepareEach(engines, specs by engine name, cfg, stencilsDir, dir), Compare(engines, manifests), SeatEnv,
Seat{Name, Builder, Specs}, seatsOf(env, tables), seatTable{Builder, Holders, Build} and seatTables (seattables.go).
seatengine.Specs, landingshed.FixReviewSeatTable(stencilsDir, cfg, reg, languageSkills) and
burlerengine.(*Engine).SeatTables(p, opts) []seatengine.Table (no error) are new, each with a testOnlyCodeAllowed entry for card 8 to delete.
Card 7's literal scan: FixReviewSeatTable holds no literal; the holders are listed per entry in seattables.go.
buildPartsPlanTables alone runs over a location under env.Dir, since PartsPlanTable reads the parts file at its location;
every other builder gets env.Location. The part writer's seat name is parts-plan-standin.
SeatEnv.Dir need not exist: only stand-ins a builder reads are written under it.
The fixture (fixture_test.go, newParityFixture) needs sparse board config files for darn, drift, landing, loom and tapestry,
and claude.yaml session_scope disabled; reuse it for the producer parity test.
The card gate's comment lint rejects over-long lines and mid-phrase wraps; gofmt is checked there too.
Only the card packages' tier0 tests ran; the cmd/lym test-only-code guard (tier1), dependent packages, tier1 and tier2 did not.

Reads:
- `internal/shuttleparity/parity.go`: engine name constants, the shared seams, PromptItems, Unmet, PrepareEach and Compare
- `internal/shuttleparity/seats.go`: SeatEnv, Seat, seatTable, seatsOf and the per-engine seat spec
- `internal/shuttleparity/seattables.go`: the seat catalog and each builder's stand-in inputs and config loaders
- `internal/shuttleparity/fixture_test.go`: parityFixture, newParityFixture, addSkills and writeFiles
- `internal/shuttleparity/parity_test.go` lines 25-50: manifestEngine and fakeSet
- `internal/seatengine/prompt.go`: Prompts, Specs, seatSpec
- `cmd/lym/testonlycode_linux_test.go` lines 41-70: testOnlyCodeAllowed with the interim entries
- `internal/shuttleengines/shuttleengines.go` lines 17-30: LaunchSeams, which NewWithSeams takes

## Batch 07-producer-table, attempt 1

The parent decided (creel #4145) to move RenderDriverPrompt and its stencil names and command helpers from
internal/loomcli to internal/loomengine, since the parity test binary may not link go-tree-sitter (PATTERN-test-speed).
loomcli's batten-marker reading is now in battenwatch.go; driverSpec stays in loomcli.
The producer table also carries each literal's Interactive and DenyPublish, so spec-level denies are compared.
The launch-spec scan sees package-qualified literals only (elided slice and map elements included).
The missing-item way forward is the test const missingItemWayForward in internal/shuttleparity/fixture_test.go.
PATTERN-engine-parity's `lym shuttle manifest` section was corrected: a report that cannot be built also exits non-zero.
`lym shuttle manifest` was not run against a real hub; its production closure (currentWorktreeReport) has no test.
Tier1 ran only for the cmd/lym test-only-code and tree-sitter-link guards; other guards, dependent packages,
tier1 and tier2 did not.

Reads:
- `internal/shuttleparity/report.go`: ManifestReport, Report, report and LookupSeat
- `internal/shuttleparity/producers_test.go`: the producer table and TestProducers_CodexManifestHoldsClaudes
- `internal/shuttleparity/scan_test.go`: unlistedLiterals, listedFunctions and TestLaunchSpecLiterals_AreListed
- `internal/shuttlecli/manifest.go`: currentWorktreeReport and the manifest verb's output and exit codes
- `internal/loomengine/driverprompt.go`: RenderDriverPrompt and the driver's park, arbiter and teardown commands
