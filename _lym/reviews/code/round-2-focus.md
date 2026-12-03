---
round: 2
focus:
  - "internal/loomcli stub driver scripts (integrationWriteStubDriverScript, writeStubDriverScript): does any stub still block on a read of a line that shuttle no longer types, and do the driver-bootstrap and driver-strand tests pass at tier 2?"
  - "internal/shellguard/rows.go against its ratchet entry in cmd/lym/filelength_test.go: does the file stay at or under its entry without raising the entry?"
  - "computedRmPattern in internal/shellguard/rows.go: does an expansion among rm's own arguments still get denied when it follows a backslash-newline continuation, or a double-quoted argument holding a quote, semicolon, pipe or ampersand, or sits in an escaped-quote bash -c script, and do the row comment, docs/overview.md and the change description state the result accurately?"
  - "internal/orchengine/watcher.go reload cursor: does a persisted resuming state at the removed colour reload step, with a pending colour step or typed timestamp, reach the plugins step without resending or adopting the removed command, and does a test drive that path?"
  - "internal/orchengine/watcher_test.go TestWatcher_RestartUnlandedInjectionResendsOnce: does its resent check still pin the exact set of calls, or admit extra calls the base test rejected?"
  - "internal/creelengine/deliver.go typeInject: does a queued command inject whose command is outside the closed set get dropped at once, or does it requeue and journal at every idle probe until its TTL?"
---
