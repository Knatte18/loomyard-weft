```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

**Per function or branch: the case I ran, and whether it is correct**

1. `awaitsOwnRelease` (`lymnet/farmlisten/update.go:241`):
   - **`machine == nil`** (a listener that takes no releases, through the `update` path): returns false. Correct.
   - **`!machine.Production`** (dev build): returns false. Correct.
   - **Production signer after the deploy's install:**
     - `heldRelease` reports `holds=false`, since the installed lym no longer matches the held manifest.
     - Trust is `linked` and `Own`, so it returns true.
     - Correct for the release-gate moment.
   - **Production signer whose installed lym is its signed release** (`holds`, `LymSHA256 == own`): returns false. Correct.
   - **`lymrelease.Trusted` errors:** it logs a warning and returns false, so the refusal falls back to the old fail path and nothing is swallowed into a wrong true. Correct.
   - **Pin-only machine** (`linked`, `!Own`): returns false. Correct.
   - **Farm running a newer serial:**
     - Only the machine's own key signs, so the next serial exceeds every serial the farm can run under that pin.
     - A farm on the operator's newer unsigned lym reports `ReleaseRunning=0`, and the next signed release (serial > 0) is pushed to it.
     - Correct.
   - **Failed-check serial:** `failedSerial` ≤ the last signed serial, which is below the next serial. Correct.
2. `update`, the no-releases farm branch (`update.go:66-67`):
   - With `holds=false` on a signer, the farm is marked awaiting. After signing, `holds` is true and `LymSHA256 != hello.BuildID`, so a later Hello sends the lym. Correct.
   - With `holds && LymSHA256 == hello.BuildID` (the farm already runs the held release's lym) and `own` different, it returns true. That is correct only if `own` has not yet been signed.
3. `report`, the build-down branch (`update.go:233`):
   - **`otherPin`:** `setPinDown` sets `ReleaseDown` and `markBuildDown` also writes `AwaitsOwnRelease=true`, so the record holds a true flag while the farm also pins another key. The leaser skips its `BuildDown` case whenever `ReleaseDown != ""`, so routing is correct. The record's field contradicts its own doc (`state.go:250`, "BuildDown's one lack"). LOW.
   - **`refused`:** this needs `holds`, which is false after the install, so the case is not reached at the gate. Correct.
4. `markBuildDown` (`update.go:333`): writes the flag together with `BuildDown` every time, so each Hello recomputes it. Its staleness on a connection that stays up is covered in finding 1.
5. `listenerLeaser.Farm` (`internal/gatecli/farmroute.go:122`):
   - `AwaitsOwnRelease && Down == ""`: a farm whose `Down` is set (an update under way, an unreadable binary) gives false. Correct.
   - The `Queue.Refusal` case is reached only when `BuildDown` is empty, so it never needs the flag. Correct.
6. `decideRoute` (`internal/gatecli/farmchoice.go:416-422`):
   - A refusal not past its grace still carries `AwaitsRelease`, and `ReleaseGate` is set from the gate key.
   - An `errListenerPending` or `errFarmExpected` peer becomes `Expected`, so `awaitsOnlyTheRelease` is false and the call waits.
   - Correct.
7. `farmcore.DecideRoute` and `awaitsOnlyTheRelease` (`lymnet/farmcore/route.go:113`, `:143`):
   - **Empty `Peers`:** false, so the call stays pinned. Correct.
   - **One peer `Expected`:** false, so the call waits. Correct.
   - **All peers refused and awaiting, one of them `Failed`:**
     - `LocalCandidate = !KeptOff && (… len(Candidates)==0)` is true.
     - `holds` is false because `LocalCandidate` is set, so the route is `RouteHere`.
     - Correct.
   - **`KeptOff`:** stays barred. Correct.
   - **Refused and awaiting but not past grace:** the route is `RouteHere` at once, since `holds` is false. Correct.
8. `placeTier` `RouteHere` cause (`farmchoice.go:150-157`): `farmPinned` together with `RouteHere` is reachable only through `awaitsOnlyTheRelease`, so the wording is accurate. Correct.
9. Race between the Hello record and `markBuildDown`:
   - A Farm read in between sees an up farm, the lease is refused through `causeRefusal`, and the peer is marked `Failed`.
   - The next decision has the peer refused, awaiting and failed, so `awaitsOnlyTheRelease` is true and the route is `RouteHere`.
   - This assumes the failed-lease path re-decides rather than failing outright. Correct as far as I read.

**Findings**

1. **BLOCKING · design**
   - **Location:** `lymnet/farmlisten/update.go:233` (also `:67`), with `state.go:250`.
   - **Summary:** `AwaitsOwnRelease` is computed once per Hello and stays true after the deploy signs the release. The listener that holds it is never replaced, so the signed release is not pushed and the record stays wrong.
   - **Trace:**
     - Every non-local gate call runs `ensureFarmListener` (`internal/gatecli/run.go:253`).
     - So the deploy's release-gate call itself starts the listener on the new build, which greets the farm and marks the flag.
     - The deploy signs the release, then runs `replace-listener`.
     - `farmcore.ReplaceListener` returns `ReplaceStart` for a live listener on the same binary and config (`lymnet/farmcore/listener.go:124`).
     - "ReplaceStart … starts a listener only when none is live" (`listener.go:109`), and `startFarmListenerUnderStartLock` returns nil (`internal/gatecli/pair.go:684-686`).
     - `report` runs only on a Hello (`channel.go:92`), and the farm sends a Hello only when it dials (`lymnet/farmserve/dial.go:365`). The listener re-reads nothing in the release directory.
   - **Consequences:**
     - The farm stays on the old build until its connection drops.
     - Meanwhile the record still says the farm awaits a release this machine "has yet to sign", though it is signed.
     - So any later `--gate release` call falls back to this machine, against the goal's "Every other gate call … never falls back".
     - The change description's claim that the deploy "replaces each hub's listener … and the new listener pushes the release" is false on this path.
2. **LOW · consistency**
   - **Location:** `lymnet/farmlisten/update.go:233`, with `release.go:205`.
   - **Summary:** In the `otherPin` case the record stores `AwaitsOwnRelease=true` beside a `ReleaseDown` pin cause. The field's documented contract (`state.go:250`, "BuildDown's one lack") does not hold there.
   - **Impact:** Routing is unaffected, since the leaser gates on `ReleaseDown == ""` (`farmroute.go:122`).

No tool calls made; no throwaway repository created.
