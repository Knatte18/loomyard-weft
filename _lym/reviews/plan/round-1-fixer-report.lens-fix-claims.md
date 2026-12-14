```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims lens, checking the claims in the fixer's added and rewritten plan text against the code at HEAD.

1. **MEDIUM.** Changed text: card 7, the inbox bullets and `circlingSettles` ("An A1 item with `Circling` set also offers `circling-continue` and `circling-accept`"; blocked `Finalize`, "where the circling verbs settle a run whose fix reviews ran out"; `TestInboxPanel` "also holds both circling forms").
   - `circling continue` is always refused on a blocked `Finalize` halt. `finalizeCirclingVerb` (`internal/loomcli/circling.go:483-485`) refuses any decision but accept: "where only accept settles fix reviews that ran out of rounds".
   - A `Finalize` halt therefore shows a button that can never work. It should offer `circling-accept` only.

2. **LOW.** Changed text: card 7, "It keeps `resume`, which the circling verbs leave to be run once they recorded the decision; before that the verb refuses and names them."
   - This holds only for an awaiting Bouncer halt. `resume` calls `awaitingResumability` only for `StateAwaiting` (`internal/loomcli/resume.go:100-104`).
   - On a `Circling` item at a blocked `Finalize`, `resume` before any decision is not refused and names no circling verb.

3. **MEDIUM.** Changed text: card 7 `watchServer`, "stops calling `Replaced` once it answered true" together with "A `CheckBinary` that returns, on a failed exec or because the binary is the starting one again, ends the loop with `exitReplaced`".
   - There is a third way it returns. If the binary is replaced again while the server waits for actions (two deploys during one long action), `CheckWith`'s `changedTwice` sees `current != previous` and returns without exec (`internal/selfexec/selfexec.go:84-86,128-131`). `previous` is stale because `Replaced` is no longer called.
   - The server then exits with no re-exec, so open pages die, against D1. The fix combined F17 and F18 into this: calling `Replaced` every wake would have kept `previous` current.

4. **MEDIUM.** Changed text: card 7 `lifecycle.begin(key, note)` ("takes `lifecycle.begin` with the item's key"; "While an action of the same hub and key is in flight it refuses with 422") and card 8 ("takes `lifecycle.begin` with the key `autonomy`"; "while a write of this hub still runs").
   - `begin` takes only `key`, and both cards pass a key with no hub in it. `itemKey` is `<kind>/<slug>/<ask>`, and the switch keys are fixed strings.
   - There is one `lifecycle` per server, so an `autonomy`, `tenting` or `farm` action in one hub would 422 the same action in another hub. The claimed per-hub bound does not follow. `begin`'s key has to include the shortname.

5. **LOW.** Changed text: card 7 `sessionEnvNames` ("The search behind the set is … then each name's setter: a session, a tented session or a gate run").
   - A farm gate run also sets `LYM_FARM_RUN`, `LYM_JUNIT_FILE` and `LYM_RESULTS_CONFIG_FILE` (`internal/farmserve/runner.go:189-197`). The same search finds them, and the list omits them.

These claims held: paused ranks ahead of halted, so a `goto`'d run leaves the inbox (`internal/runfsm/state.go:88-93`); the `State.Port` readers card 11 lists (`WriteLauncher`, `handHub`, `runOpen`) are complete; a closed Code-Review scope refuses `decision add` (`decision.go:421-427`).

Tool calls (none created a throwaway repository):
- `grep`/`sed` of `finalizeCirclingVerb` and `scopeClosedRefusal`: neither body was in context.
- `grep` of `runfsm/state.go` states and `State.Port` readers: the state order and the full reader set were not shown.
- `grep` of environment setters: the inherited context showed names and only some setters.
