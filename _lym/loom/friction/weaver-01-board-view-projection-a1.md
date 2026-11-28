# Weaver batch 1: cards that add production functions before any main calls them

The plan's cards 1 to 3 add exported `boardengine` functions whose first production caller is card 6, in a later batch.
The test-only-code guard in `cmd/lym/testonlycode_linux_test.go` fails card 1's gate on this, and the plan does not mention it.
The stop cost a round trip to the parent, which chose temporary allowlist entries.
A plan check that sees a symbol created with no caller until a later batch would have caught it.
