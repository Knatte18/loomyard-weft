```yaml
lens: way-forward
outcome: reported
```

Lens: way-forward. For each refusal, stop or recovery step the plan adds, I checked whether the next step it names can succeed from the state that refusal leaves. I found two blocking and two medium findings.

1. **BLOCKING — Card 16, `pickListenAddress` and `TestFarmPair`: a second pair changes the address when it should keep it.**
   - Pair keeps a written `gate.farm.listen` only when it can bind the port itself.
   - After the first pair, the hub's own live listener holds that port, so the second bind fails.
   - Pair then picks a new port, writes it and restarts the listener.
   - Card 16's own row says the opposite: "a second pair keeps the token and the address".
   - So every re-pair moves the port, which breaks the farm's stored candidates. The next step pair names, pasting the new command, is then needed every time, and finding 3 shows it cannot succeed.
   - Evidence: card 16 Intent, "`pickListenAddress` keeps a written `gate.farm.listen` whose port it can bind"; the `TestFarmPair` row "a second pair keeps the token and the address"; the `startFarmListener` text "live listener on the address".
   - Fix: when `farmlisten.ReadState` shows the hub's live listener on the written address, keep that address without binding.

2. **BLOCKING — Card 3, `decodeConfig` refusal of a malformed `gate.farm.listen`: the first way forward it names cannot run.**
   - The refusal names `lym gate farm pair` from the prime.
   - Pair (card 16, `runFarmPair`) loads the gate config first, and that load fails with this same refusal, so pair never reaches `pickListenAddress`.
   - Only the second step it names, `lym config gate --layer machine --unset farm.listen`, can progress.
   - Evidence: card 3 Intent, "The refusal names ... `lym gate farm pair` from the prime or `lym config gate --layer machine --unset farm.listen`"; card 16 Intent, "`runFarmPair` resolves the hub and loads the gate config"; `internal/gateslot#LoadConfig` returns the `decodeConfig` error.
   - Fix: drop pair from this refusal's way forward and name the `--unset` alone. Or have pair read the machine key without the strict decode.

3. **MEDIUM — Cards 11, 12 and 16, D6's "pair picks a new port and prints a new command": that command cannot reach a farm that is already running.**
   - With the server up, the pasted command's start script runs `lymfarm serve`.
   - `farmserve.Run` finds the lock held and returns `ErrRunning`, exit 3, without reading the pairing.
   - The running server keeps its stored candidates on the old port, and the listener sends new ones only on connect, which never happens.
   - The same dead end follows a token change, card 15's row "a listener restarted over a different token file". The farm redials forever with the old token, and re-pairing cannot fix it.
   - The only next step named is "stopping that server first" (card 11). Neither card 11 nor card 12 says how the operator stops a root server inside WSL2.
   - Evidence: card 11 Intent, "A lock held by another server returns `ErrRunning` ... the way forward of stopping that server first; the start reads no pairing"; Shared Decisions, "a start that finds the server's lock held exits naming the running server".
   - Fix: name a concrete stop step, for example a `wsl` command that kills the pid the lock file records. Or record that a changed port or token needs the server stopped by hand until farm-pair-bootstrap adds the handoff.

4. **MEDIUM — Cards 13 and 15, the `TestFarmListenAuthenticatesTheFarm` row "a second listener started on the held port exits, its status cause naming `lym gate farm pair`": the row cannot reach the bind-failure branch.**
   - `farmlisten.Run` takes the hub's listener lock before it binds, and the first listener holds that lock.
   - The second listener therefore returns `ErrRunning` and never binds or writes a cause.
   - If it did write one, it would overwrite the live listener's state.
   - So D6's bind-failure cause naming pair is not tested through the real verb. Only card 13's tier0 `TestRun` row covers it.
   - Evidence: card 13 Intent, "`Run` takes the listener lock ... a held lock returns `ErrRunning` ... It then calls `Options.Register` ... and binds"; the card 15 row quoted above.
   - Fix: hold the port with a foreign socket while no listener of the hub runs, then start `listen`.

5. **LOW — Card 15, the `runFarmListen` refusal for `gate.farm.enabled` false: the step it names refuses in turn.**
   - It names `lym gate farm pair`, and pair refuses again, naming `lym config gate --set farm.enabled=true` (card 16).
   - The chain progresses, but in two hops. The outside-a-hub refusal also names pair, which refuses outside a hub too.
   - Evidence: card 15 Intent, "Outside a hub, with `gate.farm.enabled` false, or with `gate.farm.listen` empty, it refuses, naming `lym gate farm pair`".
   - Fix: name the config set for the disabled key, and running in a hub for the outside-a-hub case.

6. **LOW — Card 12, the `ErrRunning` exit 3: the operator may never see its message.**
   - The start script execs `lymfarm`, so the shortcut's console window closes as soon as it exits.
   - D2 keeps the window open only for the probe's machine failure, which is a later part's.
   - Evidence: card 12, "An `ErrRunning` exits 3 with the error on stderr naming the running server"; card 16, `renderStartScript` "runs `exec <install dir>/lymfarm serve`".

I made no further tool calls.
