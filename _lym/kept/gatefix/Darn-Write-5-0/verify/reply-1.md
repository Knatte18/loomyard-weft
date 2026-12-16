Fixed `TestPauseAndResume_ApplyTheCallerRules`: the test's owner hub `own` had no Bolt shortname record, so the machine record did not count it as live and the sandbox lookup failed.
The test now writes the shortname with `fabricengine.WriteShortname` before recording the hub.
No product code changed.
`lym gate test --gate darn-write` passes after the fix; the fix is committed.
Nothing left unfixed.
