# Tenting n/a without Landlock, and a tenting switch on reed's bar

On a machine whose kernel lacks the Landlock ABI tenter needs (Linux older than 7.1), a tented start used to go on with tenter's `not enforced` line, so the session looked tented but its file grants were not enforced.
The check start on lym's per-user state directory could also refuse such a start outright.
lym now runs on such a machine as it does anywhere else, with no refusal, warning or extra step.

## Three tenting states

`shuttleengine.Config.TentingState` resolves the switch to one of three states:

- `on`: `shuttle.tenting` is on and the kernel enforces tenter;
- `off`: the switch is off;
- `n/a`: the kernel cannot enforce tenter, or the host is one tenter does not run on. This holds whatever the switch says.

`tenting.KernelEnforces` asks the kernel through tenter's own `LandlockABI` and `CheckKernel`, once per process, since the answer cannot change before a reboot.

Only state `on` starts tenter.
A launch, a revival, a code run (gate tiers and the like), the Go cache pre-creation and the restart on a switch change all gate on it.
In state `n/a` none of them makes a check start, runs `tentGuards` or refuses in the prime.
The dobby's tenter upkeep (policy watch, budget alerts, login renewal, keeping creel up) gates on `on` too.
So do the operator's `lym claude` session, creel's placement check and the strand broker's start rule.

The check start no longer stands its prime refusal and code-store write refusals down when tenter reports Landlock missing.
That leniency from 38da69d6a only covered starts that can no longer happen.

## Where the state shows

- **Reed's status bar.** The toggle line ends with the hub's tenting state, pushed server-wide by the watchdog.
  While tenting can be on it is an `on` and an `off` button with the current one lit.
  A click runs the new hidden `lym shuttle tenting-set`, which writes `shuttle.tenting` in the hub's default layer from the prime.
  That is the one layer `configengine` takes the key in, so the switch is hub-wide.
  In state `n/a` the bar draws a plain `n/a` with no click range, and the verb writes nothing.
- **Hub view.** The header's tenting switch shows `n/a` and offers no buttons in that state.
- **`lym machine setup`.** For a live hub with `shuttle.tenting` on, a kernel whose Landlock tenter refuses now reads the `landlock` and `dev.tty.legacy_tiocsti` items `n/a` (a new item state).
  The report stays complete, so the command exits zero there.
  A kernel that does enforce Landlock is judged as before, so a bad TIOCSTI setting is still refused.

## Design decisions

- `n/a` wins over `off`: on a machine that cannot enforce tenter, the state shows `n/a` whatever the switch holds, as the requirement's definition of `n/a` says.
- The machine-setup requirement was read as "the report takes `n/a` into account" rather than "still refuses".
  A refusal would contradict running with no refusal or extra step on such a machine.
  Both kernel items read `n/a`, since tenter starts nothing whose terminal setting would matter.
- The Reed switch follows the farm field's pattern, a server-global option with a click verb, because the setting is hub-wide rather than per-orch.
- The hub view refuses `n/a` in its template only.
  A hand-crafted post still writes the key, which is harmless because the state stays `n/a` on that machine.

## Tests

- `TestTentReach` replaces its Landlock-missing rows with `n/a` rows for a launch, a revival in the prime and a code run.
  Each row asserts the start goes on with no check start and no socket check, even under a grant that state `on` refuses.
  The shared test seams pin the kernel as enforcing, so the remaining rows do not depend on the host's kernel.
- `TestReport` gains a row for a kernel below tenter's ABI: both kernel items read `n/a` and the report is complete.
- The reed bar tests cover the tenting push, the click dispatch on the two button words (never the `n/a` word), and the toggle line's drawing of each of the three words.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
