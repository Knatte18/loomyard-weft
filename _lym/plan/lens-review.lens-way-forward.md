```yaml
lens: way-forward
outcome: reported
```

The way-forward lens: for each refusal, stop, reset or recovery step the cards add, I checked whether the next step it names can succeed from the state the refusal leaves. I found two BLOCKING dead ends, one BLOCKING race and several gaps.

**BLOCKING**

1. **Area file gone: `lym area stop` cannot find the hub (cards 12, 13, 17).**
   - Card 17 refuses over a hub whose area file is gone and names `lym area stop`, as D2 requires.
   - Card 12 says every `lym area` verb but `init` takes its hub from `FindAreaHub`, which "answers the first whose hub key has an area file". Card 13's `stop` resolves its hub that way.
   - Card 14's `--hub` is added to `start` alone, and it refuses a path with no area file.
   - So in this state `stop` finds no hub and cannot clear the scopes, and the next step never progresses. The `TestArea` subtest card 17 plans ("after `lym area stop`, every registry reader drops it") cannot pass as written.
   - Fix: `stop` (and `FindAreaHub` for `stop`) also takes a hub whose area scopes hold a process (`Proc.ScopeHoldsProcess`) or whose area-registry entry lists it, or `stop` takes `--hub` with no area-file requirement.

2. **A missing ruleset path leaves a stop-then-start loop (cards 3, 4, 11, 12, 21, 22).**
   - Card 4 says "A missing rule path fails the restriction naming the path". The launcher applies it inside `supervise` (card 11), after `start` has spawned and released the supervisor (card 12).
   - Card 3's ruleset carries paths that card 12's `start` never creates or checks:
     - the token directory `~/.config/lym/area-token-<key>/` (card 21 leaves writing the token to the operator);
     - the area Slack directory `<area state dir>/slack`;
     - the area's Go caches under `<hub>/.lym/area`.
   - Card 12's `init` also writes `~/.gitconfig`, `~/.config/git` and `~/.config/lym/machine.json` with no existence check. "each one when it exists" covers the system directories alone.
   - On a machine lacking any of these, the launcher dies, every `boot` refuses naming "`lym area stop`, then `lym area start`", and the next `start` fails the same way. The refusal never names the missing path as the thing to fix.
   - Fix: `start` creates the derived directories (token dir 0700, Slack dir, Go caches) before spawning, and checks every `read`/`exec`/`write` entry for existence among the file checks, refusing naming it as it does a missing `connect` entry. `init` writes the three host files only when they exist.

3. **Race between `wait` and `enter` in the attach (card 16).**
   - `Attach` starts the child, then sends `attach-scope wait` with the child's pid.
   - `wait` "is accepted only from the recorded parent of a recorded attach client". The child records itself only when its own `enter` lands, concurrently.
   - When `wait` arrives first it is refused, and the card names no next step: the attach exits or loses its wait, with the client still running in the terminal.
   - Fix: `wait` blocks until the pid is recorded or exits, or the child signals its parent after `enter` before the parent sends `wait`.

**MEDIUM**

4. **`lym area start` and `stop` run inside an area take a step that cannot succeed (cards 12, 13, 17).**
   - `RootCheck` exempts every `lym area …` verb, even inside an area.
   - Inside, `Dial` cannot read the state directory, so `start` reads "no live supervisor while a scope holds a process" and names `lym area stop`.
   - `stop` inside reaches no user bus (D5), so its step 2 fails after step 1 has already ended the runs.
   - Neither card refuses inside an area naming "from a host shell". D3 states that host shell for the way forward; card 12's text drops it.

5. **No user bus leaves `stop` and `start` stuck (card 13).**
   - `UnitsWithPrefix` and `StopScope` fail wrapping `ErrNoUserBus` on a host shell with no user bus.
   - Card 13 says neither whether `stop` goes on or fails, nor what it names. `start`'s scope-held refusal then names `stop` forever.
   - Fix: `stop` fails naming the way forward, run it from a desktop terminal such as a Konsole window where the user bus is reachable, after doing what it can.

6. **`Dial` names no next step when there is no record or a dead socket (cards 7, 16).**
   - Card 7 says `Dial` "refuses with no record" and names no next step; only the peer mismatch names one.
   - `lym reed attach` of an area hub whose area was never started, or whose supervisor died (connect refused), hits these first.
   - The ways forward should be `lym area start`, and `lym area stop` then `lym area start`, from a host shell.

**LOW**

7. **Card 2:** `LoadFile`'s refusal names "rewrite it with `lym area init`", but card 12's `init` refuses while the area file exists, so that way forward cannot succeed. Name removing the file first, or correcting it by hand only.
8. **Card 12, `init`:** its refusals (file exists; a scope holds a process) name no way forward. They should name editing or removing the file, and `lym area stop`.
9. **Card 12, `start`:**
   - "a scope that cannot be made kills the child and refuses the start" names no next step, such as needing the user bus or a Konsole window.
   - The bounded wait for the record and the socket has no stated refusal or next step on timeout; it should name `lym area stop`, then `lym area start`.
10. **Cards 1 and 12:** a refused area root, creel root or creel directory (link, wrong owner or mode) fails the start naming the path only. Add the next step: remove the directory or fix its owner and mode, then `lym area start`.
11. **Cards 7, 11, 23:** these refusals name no next step:
    - an unknown verb (card 7) should name `lym area stop`, then `lym area start`, to run the current supervisor binary;
    - `boot`'s "worktree elsewhere" refusal (card 11) only names the rule; it should say to run from a worktree directly under the hub root;
    - `lym area exec` run alone (card 11) should name `lym area start`;
    - `slack-relay start` with a bad prime (card 23).
12. **Card 16:** when the supervisor's socket closes and `proc.StopScope` itself fails (no bus), the card does not say what attach does. The terminal may still be held by the scope's processes, against D6.
13. **Cards 15, 22, 23 (dead supervisor):** in-area `EnsureRelay`, `StopRelay`, `slack away` and `status` through `DialInside` fail with no named next step. D3: the hub restarts with `lym area stop` and `lym area start` from a host shell, and the messages should say so.
14. **Outside my lens, cards 16 and 17:** with the area file removed while scopes live, `FindAreaHub` finds nothing. `lym reed attach` (exempt from `RootCheck`) then takes the host path, reading hub config and running tmux from it, which D6 and D7 forbid. It should use the same "area hub" test as `IsAreaHub`.

Further tool calls made: none.
