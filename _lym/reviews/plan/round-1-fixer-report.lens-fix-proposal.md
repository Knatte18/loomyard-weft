```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposals the fixer carried out.

1. **LOW**: card 5 Run steps 2–3 (F5). On the path where `open` spawns nothing, moving the write after the bind does not close F5's readiness premise.
   - **Case:** a new serve holds `server.lock` but has not yet bound, so `state.json` is still the previous server's record.
   - **Why it passes:** a second `open` sees `Live` true and spawns nothing, so it skips no token. It accepts that record if its PID was recycled, then `handHub` posts the cookie to the old, unbound port and the open is refused.
   - **Scope:** card 7 says it skips the previous token only "when it spawned one". The spawning path is fixed. `boardserve.Run` avoids the other path by removing its state file once it holds the lock, which this plan cannot do because `Hubs` must persist.
   - **How narrow:** it needs PID reuse inside the lock-to-bind window.

I built no other breaking case for the proposals behind F1–F4 and F6–F11. For F9, `root.Long` stays well under the 2000-byte cap (`cmd/lym/clitree_test.go:169`) with `view` added.

Tool calls:
- One `grep` of `cmd/lym/clitree_test.go` for the `Long` cap, plus a byte count of `root.Long` in `cmd/lym/main.go`: my context held neither.

No throwaway repositories created.
