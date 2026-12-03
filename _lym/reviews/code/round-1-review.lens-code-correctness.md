```yaml
lens: code-correctness
outcome: reported
```

I ran each function and branch the diff changes through the correctness lens. None gave a wrong result, a swallowed or misreported error, or inconsistent state, so I have no findings.

**Per function or branch: the case I ran, and the result**

- **`farmlisten.TestWait`** (`internal/farmlisten/drain.go:30-42`): correct for every case.
  - Unset or `""` returns 0 with no warning.
  - `"100ms"` returns 100ms.
  - `"abc"` fails to parse, logs a warning and returns 0.
  - `"0"` parses to 0, logs a warning and returns 0.
  - `"-1s"` parses to a negative value, logs a warning and returns 0.
- **`drainWhen` with `DrainWait`** (`drain.go:66-87`): correct.
  - With 0 or a negative value, the base stays 1s and the ceiling 8s, which is the production behaviour.
  - With 100ms, the base, the floor and the ceiling are all 100ms. Doubling is capped at 100ms, a changed drain file resets the wait to 100ms, and the floor channel is made from the same base.
  - When ctx ends, the function returns on either select.
- **`awaitListenerDrain`** (`internal/gatecli/pair.go:455-469`): correct.
  - With the env value unset, waits run 1s, 2s, 4s, then 8s and stay there.
  - With 100ms, every wait is 100ms.
  - An error from `Held` is returned and wrapped by the caller at `pair.go:419-421`.
  - Once `held` is false, it returns nil.
- **`runFarmListen`, `DrainWait: farmlisten.TestWait()`** (`internal/gatecli/farm.go:172`): correct. An invalid value logs a warning once and falls back to the production waits.
- **`serveOptions`, `-test-backoff`** (`cmd/lymfarm/main.go:218,236-240`): correct.
  - Absent or 0 gives `DefaultBackoff`.
  - A negative value fails the `&gt; 0` check and also gives `DefaultBackoff`.
  - An unparsable value fails `flags.Parse` and goes to `exitUnknown`, the same as every other `-test-` flag.
  - `serve` no longer overwrites `Backoff`, so the flag reaches `dialer.loop` (`dial.go:114-124`).
  - Probe mode also parses the flag, and a probe of an update built from the same source accepts it.
- **`runProbeUntilStarted`** (`internal/farmserve/update.go:456-477`): correct.
  - A first start that does not fail with ETXTBSY returns at once.
  - A start that keeps failing with ETXTBSY waits 100, 200, 400 and 800ms, then 1s each time, until ctx ends. It then returns the last ETXTBSY error, which `probe` reports as "its probe failed".
  - If ctx is already done when `cmd.Run` is called, the call fails with the context error rather than ETXTBSY, so the function returns.
  - ctx is bounded by `updateProbeBound`, which is derived from `u.ctx`, so a server shutdown also ends the loop.
- **Fake `After` in the test** (`update_integration_linux_test.go:230-246`): correct.
  - The first five refusals are deterministic, because the test's own writer holds the file open.
  - On the fifth wait it closes the writer and sends the five waits on a buffered channel of size 1.
  - Any later wait falls through to the real `time.After`. Those waits stay under the probe's two-minute bound, and the later `awaited` gets its own 10s deadline.
  - After the send, the slice is only read, never appended to, so there is no data race.
  - Against the old code, which made five starts in all, only four waits happen. `released` never fires and the test fails, as intended.
- **`callEnv` and the pair env** (`farmrun_integration_linux_test.go:265-273,197,563`): correct.
  - `callEnv` lists the cleared `LYM_*` entries before `farmWaitEnv`, and `os/exec` keeps the last duplicate, so 100ms wins.
  - `RunWithEnv` appends to the inherited environment (`lymbin.go:169`).
  - The detached listener started by `startFarmListener` inherits that environment, because `cmd.Env` is nil there. The detach front only strips the strand name (`detachfront.go:163`).

No throwaway repositories created.

Tool calls:
1. I grepped the env handling in gatecli's detach and farm files, and `lymbin.RunWithEnv`, to confirm the test env value reaches the detached listener. My context did not show how env passes through those spawns.
