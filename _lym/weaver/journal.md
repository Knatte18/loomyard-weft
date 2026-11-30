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
