**Fixed:** `TestGateRedFirst/ATierDirHoldingNoGoModuleIsRefused` (both messages), commit `228b18c11`.

The row passed `--base HEAD`, which `lym gate red-first` refuses because `--base` takes a commit SHA.
The refusal showed once `a23ebec06` moved the Go module read to after the base check.
The row now passes the fixture's base SHA; its expected messages are unchanged.

`lym gate test --gate darn-write` passed afterwards. No failure is left.
