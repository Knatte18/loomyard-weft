```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff changes through a concrete case.

**List: function or branch, the case I ran, correct or not**

- `shuttleengine.TentingUnreadable(err)` (`internal/shuttleengine/tenter.go:51`):
  - Case: err is `shuttle config: ... must not be negative ...; way forward: set it to 0 ...` (`config.go:199`). No second way forward is added. Correct.
  - Case: err is a YAML error with no way forward. The text gets `; way forward: fix the config file the error names`, and err stays wrapped through `%w`. Correct.
  - Case: nil err. It would panic, but neither caller passes nil; both call it only under `err != nil`. Correct.
- `CodeRunConfinement`, load-failure branch (`tenter.go:41-43`): it gives the same text through the helper, so the gate's refusal (`gatecli/tenting.go:24`) is unchanged. Correct.
- `operatorLaunchInTenter`, load-failure branch (`claudecli/machine.go:329-331`):
  - Case: the default layer has `tenting: true`, and a local file sets `tenting: false`, so the load fails. It returns the zero `OperatorLaunch` and the error `the session does not start: shuttle: read shuttle.tenting: …; way forward: …`.
  - It writes nothing to stderr. `runOperatorSession` (`machine.go:232-235`) prints the error through `output.Err` and never calls `startOperatorSession`. Correct.
  - Case: nil location. It returns before the load, as before. Correct.
  - Case: default `tenting: false` with a broken local file. It now refuses where it used to start unconfined. The summary records this as a design choice. Correct as written; scope is not my lens.
- `runTest` sets `request.goNotices = cfg.GoExtras()` (`gatecli/run.go:124`):
  - Case: Go hub. The flag is true and is set before `exe := &amp;execution{…request…}` (`run.go:187`), so every path built from that execution inherits it. Correct.
  - Case: the lints-only early return (`run.go:104-118`) builds an execution before line 124 with `goNotices` false, but that path runs no tier, so it prints neither line. Correct.
- Routes that reach the notice printers on a Go hub:
  - CLI `test` (`cli.go:134`) and `RunGate` (`rungate.go:33`) both go through `runTest`.
  - All three red-first kinds have `runTiers: runTest` (`redfirst.go:272,281`, `redfirstcheckout.go:69`), so their hand-built `request.run` gets the flag set inside `runTest`.
  - The detached runner re-runs `lym gate test` over the request's words (`detachrun.go:64-65`).
  - Copies use `copyRequest := request` (`copies.go:75`), which keeps the flag.
  - The farm route passes `e.request` (`farmroute.go:393,449`).
  - Every route that printed or logged the `-trimpath` line or a started line before still does. Correct.
- `runTierCommands`, trimpath gate (`tierrun.go:228`): with no invocations, or with `goNotices` false, the note is empty and nothing is logged or returned. With both set, it behaves as before. Correct.
- `runFarmAttempt`, trimpath gate (`farmattempt.go:593`): with `goNotices` false the env line still prints and the trimpath note stays empty. Correct.
- `report` → `printStartedLines` (`run.go:823`):
  - Case: dotnet hub, a tier that passes. No started line; the summary line and failed-run bookkeeping are unchanged.
  - The refusal and buildFailed branches return before this point, as before. Correct.
- `hardenLiveRun` (`loomcli/hardenwiring.go:276-291`):
  - Case: Go hub, a failed run with a started line. `Refused` stays empty, as before. Correct.
  - Case: hub of another language. A tier runs and fails, then a later step halts the call with an `ok:false` envelope on stdout, such as a refusal in a later tier's `report` (`run.go:792`) or a failed slot acquisition (`run.go:909`). Before the diff, that tier's started line kept `Refused` empty. Now there is no started line, so `Refused` is set.
  - `NewLiveGate` (`hardenshed/live.go:177-178`) then returns an error and writes no live report, where before it wrote a red report with deferred lines. See finding 1.
- `reportRun` (`hardenshed/live.go:113-117`): case, hub of another language. `Started` reads 0 now, and it already read 0 before, since the line counted Go test binaries. The red mark at `live.go:195` is unchanged. Correct.
- `TestOperatorLaunchInTenter_AShuttleConfigThatFailsToLoadRefusesTheStart`: case, the gating line removed (the old warn-and-return). err is nil and stderr is not empty, so both assertions fail. The test catches the regression. Correct.

**Findings**

1. LOW, design, `internal/loomcli/hardenwiring.go:279`. On a hub whose language row takes no Go extras, a live gate call that ran tiers and then halted with an `ok:false` envelope now reads as `Refused`. `NewLiveGate` then returns an error and writes no report, instead of a red report naming the failed tier. The new doc comment only describes the Go-hub case and is silent on this one.
   - Evidence: `hardenwiring.go:279-289`, `hardenshed/live.go:177-178`, `gatecli/run.go:792`, `gatecli/run.go:823-825`.
   - Why LOW: the hardener's stray-cover check reads `tmuxkit.Main(` (`hardenshed/live.go:27`), so in practice a harden campaign runs only on Go hubs. The summary's design decisions name this effect.

No other wrong result, swallowed error or inconsistent state turned up on the changed paths.

I created no throwaway repository.

Tool calls:
1. `run.go:100-127`, `pool.go:560-592`, `runFront`, `errors.Is` in claudecli: to see whether any execution is built before `goNotices` is set, where tiers get `-trimpath`, and the front path. The manifest did not cover these spans.
2. Grep of every production caller of `runTest`, `runTierCommands`, `runFarmAttempt` and `printStartedLines`: to list every route to the notice printers, including the detached runner.
3. `detachrun.go` grep and `copies.go:75-90`: to see how the detached runner and copies build their request.
4. `run.go:186-260` grep: to see what `runTest` writes to stdout after its tiers, for the `hardenLiveRun` case.
