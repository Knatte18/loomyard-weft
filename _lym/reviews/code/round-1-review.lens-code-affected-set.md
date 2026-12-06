```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I found what depends on it and checked whether the diff keeps it right.

**Per change: the set found, covered or not**

- **`StartupSetup` state added to `Startup`'s answers** (`engine.go`, claudeengine `startup.go`):
  - `checkLivenessTick` switch: covered.
  - `AcceptStartupGate` at `run.go:1557` reads `!= StartupTrustPrompt`, so a setup screen is never dismissed: covered.
  - `requireReadyAgentPane`, `readiness.go:204`, `send.go:292` and `:1081`, `interruptguard.go:98` and `replyhold.go:67` all compare against `StartupReady`, so `StartupSetup` reads as not ready: covered.
  - codexengine's `pane.go` never returns the new state: covered.
- **Setup-screen error wraps `ErrNotStarted`** (`startupsetup.go`, `abandonStartup`):
  - `RunGated` (`run.go:1258`) folds it into `Result.StartError`, so the way forward is kept: covered.
  - `burlerengine/fix.go:333`, `review.go:280` and `landingshed/fixerrun.go:337` branch on `ErrNotStarted`: covered as not-started.
  - `shedtransient.Class` (`shedtransient.go:41`) classes it as `TransientAgentStart`: **NOT covered, finding 1.**
- **`StartupSetup` is never relaunched** (`startRetryable`): shuttle-level start retry is covered, but the shed driver's bounded retry is left out (finding 1).
- **Login way forward now built by `loginStep`** (`accountrow.go`, `accountenv.go`):
  - `checkLogin`, `noLoginRefusal`, `unboundAccount` and `SetupWayForward`: covered.
  - `claudecli/operator_test.go:102` expects the text outside an area, unchanged: covered.
  - `ResolveAccount`'s auto refusal at `accountverbs.go:119` still hard-codes `` `lym claude login <letter>` ``: **NOT covered, finding 2.**
  - `desktoplauncher/doc.go:3` runs on the host, outside any area: covered.
- **`registeredAccounts` returns area directories inside an area:**
  - Login check, `accountAccessToken` (`selfreading.go:137`), `addAccountConfigDirs` and `areaKnownConfigDirs` (transcriptread), `RegisteredAccounts` listing (`claudecli/machine.go:282` prints `Dir`), the `accountverbs.go:217` forecast line and the `accountrenew.go:130` message all now name the area directory inside an area: covered.
- **`checkLogin` became a method:** every caller in `accountrow.go` and `accountregistry.go` is updated, and the build compiles: covered.
- **`shellOptionArgvs` signature gained `noStartupFiles`:**
  - `pinGeometryOptionsLocked`, `attach_test.go` and `serverconfig_integration_test.go` are updated: covered.
  - tmuxkit (`tmuxkit.go:476-480`) pins `default-command` equal to the shell and is compared only on the non-area path (`false`): covered.
  - The tmuxrec recordings are not an area session: covered.
- **`markOnboardingDone` writes `.claude.json`:**
  - The rewrite goes through `internal/state`, which keeps unknown keys, per PATTERN-tolerant-records: covered.
  - The lock path comes from claudeengine's own `lockPathOf` helper (`accountstore.go:60`), which the package already uses: covered.
- **Docs:**
  - `area-contract.md`, `overview.md` and the claudeengine, shuttleengine and reedengine `doc.go` files are updated.
  - The `overview.md:825-826` shuttle startup sentence stays true.
  - The `docs/research` mentions of "never became ready" are measurement reports, exempt.
  - Covered.
- **Rules and trailers:**
  - PATTERN-refusal-way-forward binds only webster, shed and loom, so it does not reach claudeengine: n/a.
  - No declared PATTERN changes and no stencil changes: n/a.
  - No `Pattern-Departure:` or `Loosened-Check:` trailers in the range: n/a.

**Findings**

1. **MEDIUM — design.** `internal/shuttleengine/startupsetup.go:181` (`setupScreenError.Unwrap`), affecting `internal/shedtransient/shedtransient.go:41-42`.
   - A setup-screen start still matches `ErrNotStarted`, so `shedtransient.Class` labels it `TransientAgentStart`.
   - `TransientAgentStart` is `DriverBounded` (`internal/shedengine/transient.go:45`), and `sheddriver/driverules.go:388` maps it to `ClassAgentFailure`. The shed driver therefore relaunches a step stuck on Claude's first-run or login screen within its bound, onto the same screen.
   - That contradicts the diff's own claims: `shuttleengine/doc.go` says "torn down at once and never launched again", and `engine.go` says "the start ends at once and is not launched again".
   - It also stops the setup screen from surfacing as an operator step through the stop classes.
   - Fix: give a setup screen its own non-transient class (for example a sentinel that `shedtransient.Class` checks before `ErrNotStarted`), or have `setupScreenError` not count as transient.
   - Evidence: `internal/shedtransient/shedtransient.go:41`, `internal/shedengine/transient.go:41-48`, `internal/sheddriver/driverules.go:388`.

2. **LOW — consistency.** `internal/shuttleengine/claudeengine/accountverbs.go:119`.
   - `ResolveAccount`'s auto refusal still hard-codes `` `lym claude login <letter>` `` instead of `c.loginStep("<letter>")`.
   - Inside an area, this refusal is now judged by area directories, yet it omits the area-shell location that every other login refusal now names.
   - Fix: route it through `loginStep`.
   - Evidence: `internal/shuttleengine/claudeengine/accountverbs.go:119`.

**Tool calls**

1. grep for `StartupState` consumers, login-text producers and tests, and docs naming the changed outputs: the manifest lacked the consumer sweep.
2. grep for `ErrNotStarted` matchers, the "never became ready" text, the accountverbs and desktoplauncher login text, and docs and tmuxkit for the shell pins: one hop beyond the manifest.
3. Read `RunGated`, the `Result.NotStarted` doc, `shedtransient.Class` and the `ResolveAccount` refusal: these consumers were not in the manifest.
4. grep for `TransientAgentStart` handling: needed to see what the shed does with the class.
5. grep in `docs/overview.md` for its startup and retry description: needed to check the overview against the new behaviour.
6. Read `overview.md:822-832` (I also read `driverules.go:375-400` and `transient.go:38-55` here): needed to confirm the retry bound and the overview text.

I created no throwaway repositories.
