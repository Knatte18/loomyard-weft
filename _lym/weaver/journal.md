## Batch 01-root-rig, attempt 1

Every root-package fake engine, reed and pane wrapper now lives in internal/shuttleengine/fakes_test.go; look there, not in the per-area test files.
bareEngine hides all optional capabilities: backgroundWakeEngine{bareEngine{e}}, clearlessPasteEngine{bareEngine{slash}, slash},
parserlessPasteEngine{clearlessPasteEngine{...}} (adds back ClearInputSequence through the embedded rig field).
The card gate's cold fixer added commit 76a393046, which wraps two over-long comment lines in fakes_test.go: keep comment lines under 120 characters.

Reads:
- `internal/shuttleengine/fakes_test.go` lines 20-135: fakeReed fields
- `internal/shuttleengine/fakes_test.go` lines 328-545: fakeEngine fields and methods
- `internal/shuttleengine/fakes_test.go` lines 1715-1730: bareEngine, followed by the moved engines, reeds and pane scripts to the end of the file
- `internal/shuttleengine/fixture_test.go`: newFixture, its options and liftClock
