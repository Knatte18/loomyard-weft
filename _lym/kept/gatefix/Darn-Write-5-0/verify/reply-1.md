Fixed `internal/loomcli` `TestWire_DefaultConfig/webster_deps_are_fully_populated`, committed as `fix: keep the slotted plan index comparable for equal wiring copies`.

Cause: `NewSlottedIndex` stored its default slot wait as a func, and `reflect.DeepEqual` never finds two non-nil funcs equal.
It now stores nil, and the type loader reads nil as `typesSlotWait`, so the wait bound is unchanged.
No test was changed.

Checks: `lym gate test --gate darn-write` passed, and `lym loom lint-comments` reported nothing.
That gate run noted that `internal/planglyph` went past its CPU cost baseline once and came in within it on the re-run.

Left: nothing.
