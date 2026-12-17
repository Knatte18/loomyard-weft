```yaml
lens: way-forward
outcome: reported
```

Task: review the plan through the way-forward lens, covering refusals, stops, resets and recovery steps.

**Findings**

1. **BLOCKING: card 18 and the overview's `overview-headroom` decision.** The plan knows its own gate will refuse it, and it takes no step that clears the refusal.
   - `PATTERN.md` is 15568 bytes. `internal/pattern/headroom.go:12` sets the limit to the larger of the base size and `HeadroomBytes`, barring merged growth. Card 18 adds a whole entry line plus about 90 bytes, so both `pattern-headroom` and `pattern-card-headroom` fire.
   - The way forward (`internal/loomshed/patternplan.go:25`) is to shorten lines, or to ask the parent to record a `changes` decision.
   - The overview only says that this "is a `changes` decision the parent records". No card shortens an entry, and the plan does not say the parent was asked.
   - From this state the gate can only refuse again. The writer has to post the request to `ly:orch`, and card 18 (or one before it) must then carry the shortened lines.

2. **BLOCKING: cards 12 and 14, the `UseLanguages` panic.** Card 12 makes `servedLanguages` panic when no facts were handed in, and treats that as unreachable because `runFarm` and `farmserve`'s `TestMain` hand them in.
   - Card 14's own-user flows in `internal/farmlive` call `farmserve.Run` inside the test process, with neither of those on the path.
   - Card 14 describes `testmain_test.go` only as "the hermetic entry point". It mentions neither `UseLanguages` nor `Options.TempDir`.
   - The first served connection therefore panics. The rows that push a release also reach `checkPlugin(tempDir)` with a nil function.
   - Evidence: `internal/farmserve/installedrelease_integration_linux_test.go:52-66` builds `Options` by hand and calls `Run`; `internal/farmserve/language.go` `servedLanguages`.
   - Fix: card 14's `TestMain` calls `farmserve.UseLanguages(gateslot.FarmFacts(langtable.Shipped()))`, and its options set `TempDir`.

3. **MEDIUM: card 14, storing the pairing through "a first start with the farm user's options".** This can replace the test process.
   - In the pushed-release rows the listener already holds a newer release. If it is live during that first start, a farm-user server takes the push.
   - `Run` then ends in `restartAs` (`internal/farmserve/serve.go`, the end of `Run`), which execs over the test binary. Only own-user mode returns `ErrRestart`.
   - The card sets no order. It should store the pairing and end the first start before the listener runs, or before it holds the release.

4. **MEDIUM: card 17, the container root.** The forced command cannot succeed from the state the card builds.
   - The root is a tmpfs holding `/usr`, its own `/etc`, `/run/sshd`, the login user's home and the `lym` script.
   - That script executes the test binary and passes `SSHD.EntryFlags`, which must name the policy file. The card binds neither file into the root, nor the directory for the init's unix socket that "both see".
   - It also does not say that `lymfarm`, a mapped subordinate id, can read and execute them. `MountOwnUser` has an explicit check for the same problem (`internal/farmserve/ownuser_linux.go`, the `0o005` mode check).

5. **LOW: card 17, `sshdSkip`.** Its signature, `(lookPath, hasIDs bool)`, cannot express the outcomes the card gives it.
   - The text depends on being inside a farm run and on `no_new_privs`, and neither is a parameter.
   - Outside a farm run, a `no_new_privs` skip would "name the missing range". That sends the reader to fix `/etc/subuid`, which is not the cause. `requireSubordinateIDs` in `ownuser_integration_linux_test.go` words the two causes apart.

6. **LOW: card 14, `storeOnFarm`.** The card keeps it in `farmserve`, but two `TestUpdate` rows that move also need it (`internal/farmserve/update_integration_linux_test.go:720` and `:750`).
   - It uses the unexported `pinRelease` and `releaseDirs`, and the card names no replacement write for `internal/farmlive`. It lists replacements only for the reads.

7. **LOW: cards 11 and 18, messages with no stated next step.**
   - The stand-in's `Refusal` only "names the stand-in". That the test belongs in lym is in the card's prose, not in the refusal.
   - Card 18's guard lists four failures and no fix text. Its neighbours in `cmd/lym/networkmodule_test.go` name the fix in every failure. For an unlisted package, the message should say to add it to one of the two layer lists.

**Per refusal: does the next step progress?**

| Refusal or stop | Next step | Progresses |
|---|---|---|
| Card 18 headroom | parent records a `changes` decision | no, never asked for (1) |
| Card 12 `servedLanguages` panic | wire `UseLanguages` | no, for `farmlive` (2) |
| Card 14 first start under a push | none named | no (3) |
| Card 17 forced command | entry serves the word | not as built (4) |
| Card 17 skip, missing program | hub's machine reruns the test | yes |
| Card 17 skip, `no_new_privs` outside a farm | names the wrong cause | no (5) |
| Card 11 stand-in refusal | not in the message | partly (7) |
| Card 18 guard failures | not stated | partly (7) |
| Card 9 bind refusal through `AddrKey` | `lym gate farm pair` | yes |
| Card 9 duplicate channel or frame type | wiring guard, exempt | n/a |
| Card 12 tool floors | install the floor version or newer | yes |
| Card 4 failed pack or checkout | `discardBroken`, next run makes the store anew | yes |
| Card 13 unknown mode, exit 2 | lists the modes | yes |

**Tool calls**
- `PATTERN.md`'s size and the headroom code: my context had only the overview's claim about the limit.
- `farmlisten/repin.go` and `update.go`: I needed to see what a nameless listener does today, and only their signatures were in context.
- `gateslot`'s slot inheritance: to check card 12's claim that nothing reads a holder record. I found no defect.
- `gatecli/counters.go` skip patterns: to check that card 17's skip reasons match, since the regexes were not in context.
- `storeOnFarm` and `buildOf` users, `gitrepo.InitEmpty` and the installed-release test body: the context lacked their callers and that test's `Options`.
