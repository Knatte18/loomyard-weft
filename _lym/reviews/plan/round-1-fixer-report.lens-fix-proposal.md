```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (F1, F2, F4, F5, F6, F8, F9, F10, F11).

1. **MEDIUM — card 1, F4's connect-only retry.**
   - Changed text: "`Broker` dials through `connect` and retries on that error alone, never on a `connLostError` from the exchange", beside the unchanged line 29, "through `Call` with the client's per-call timeout".
   - Summary: `Call` cannot tell the two cases apart, and the card gives no way for `Broker` to do so.
   - Evidence:
     - `CallWatching` (`internal/creelengine/client.go:~192-214`) calls `connect()` and `exchange()` in one loop.
     - For a request with `Wait` false it returns the bare `connLostError` from either step: `:107`/`:157` for the dial, `:258`/`:283` for the exchange.
     - `Broker` cannot classify that error as dial-or-exchange.
     - The card lists `Client.connect` and `Client.Call` under Uses and edits neither.
     - The card still says `Broker` goes "through `Call`".
   - What breaks: following the card as written means calling `Call` and retrying on `connLostError`, which re-sends after a drop. That is the defect F4 names.
   - Fix: the card must say `Broker` calls `connect()` and `exchange()` itself, and name the timer and `waitState` setup it then owns. The other option is to add `Call` or `exchange` to Edit with a marker for "failed before the write".

2. **LOW — card 9, F10's helper.**
   - Changed text: "a call of a few lines into a helper in `internal/creelcli/parentreceiver.go`".
   - Summary: the helper is unnamed, and nothing in Create or Edit declares it.
   - Evidence: card 9's Create lists only `ParentOf` and `daemonParentReceiver`. The card's own convention declares each new symbol in Create.
   - What breaks: validate-plan or a later reader cannot see which symbol carries the tented branch.

3. **LOW — card 11, F8's rewording left stale text.**
   - Changed text: the note paragraph and the overview's "Reed sites no card routes".
   - Summary: card 11's Intent still scopes the note narrowly.
   - Evidence:
     - Line 40 reads "the note naming the reed sites outside this part's packages". It now contradicts the note, which also names `inside.go:271` and `wiring.go:707/:712`.
     - The Card 11 ImpactSummary and the overview's tests and tier text were not checked for the same wording.

No other finding.
- F1 and F2: `tentedStart` placed before `c.reed.Up()` and gated on `mustUseLLMDriverArm` matches `start.go:679-712`.
- F5: `stepstop.go:129` reads only `r.reed.Status()`, which `BrokerReed.Status` serves.
- F9: the driver's `RunUntilStop` child always passes `--until-stop`.
- F6, F11: no counter-case found.

Tool calls:
1. Grepped `arm.go`, `stepstop.go` and `client.go` for reed calls and `connLostError` sites. My context lacked them.
2. Read `client.go:225-300` to see `exchange`, because `Call`'s error paths were not in context.
3. Read `arm.go:560-710` to check whether `start`'s arming reaches `reed.Up()`. Only `loomPreRun`, for `run`, and a bootstrap helper do, so this raised no finding.
4. Read `client.go:160-222` for `CallWatching`'s dial/exchange loop. My context lacked it.

I created no throwaway repositories.
