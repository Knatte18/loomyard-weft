Fixed both listed failures of `TestFlow_RecordMovedHomes` (`AWindowInATileOfAnotherDesktopIsHomedThere`, `AWindowWithNoHomeIsHomedWhereItIsTiled`).

Cause: the test gave the window process id 1, and the walk up a client's ancestors stops before process 1, so no window was found.
The fix is in `internal/kwinplace/homeread_test.go` only: the window's process now has id 9.
No product code or assertion changed.
The same fault let the "keeps its home" cases pass without reaching what they name; they pass with the new id too.

`lym gate test --gate darn-write` passes. No failures left.
