Fixed `TestEnforcement_BoltDirNameDeclaredOnce`: `internal/fabriccli/verbdecisions_test.go` spelled the Bolt directory name in `TestReconcileReport`'s `boltDir` and its expected way-forward text.
Both now use `/hub/records`, an input the assertion only echoes, so no assertion is weaker.
Committed as `fix: spell no Bolt directory name in the reconcile report test`.

`lym gate test --gate darn-write` passes: tier1 296 of 296 and guard tier0 197 of 197.
Nothing left unfixed.
