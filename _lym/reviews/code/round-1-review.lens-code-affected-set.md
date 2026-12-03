```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I traced every signature, key, message and behaviour the diff changes to the code, tests, docs and rules that read or describe it.

**Per change, the affected set and whether it is covered:**

- **`rateTally.rate` removed; `windowRates.rateOf` rewritten** (`forecast.go:103-113`). It is read by `forecastAccount` for burn and `rated`, `refusal`, `windowRoomScore`, `forecastText` in `accountreserve.go:105` and the window views in `accountadmit.go`. All of these call `rateOf` and go through no other path. `rated` still needs only `account.active`, which matches the new account branch. Tests: `TestMeasureRates` has new rows, and the doc comment is updated. Docs: `claude-accounts.md:141-147`, package `doc.go:121-123` and the template's `minimum_active_time` comment. **Covered.**
- **`claude.pacing.target` replaced by `claude.pacing.five_hour_target`** (Go names `pacingTargetKey`→`pacingFiveHourTargetKey`, `PacingConfig.Target`→`FiveHourTarget`, `pacingSettings.target`→`fiveHourTarget`). Readers: `resolvePacing`, `refusal`, `weeklySpendScore`, `windowRoomScore`, `template.yaml`, `config_test.go` `templateConfig`, `docs/overview.md`, `claude-accounts.md` and `doc.go`. A grep finds no remaining reference to the old key or field in code, the template or current docs; research reports under `docs/research` are measurement records. `configreg_test.go:249,304` lists `pacing` as a unit and is unaffected. The `claudecli/cli.go:202` help says only "tune claude.pacing". **Covered.**
- **Retired key `retiredPacingTargetKey` added to `ConfigSpec().RetiredKeys`** (`config.go:92`). `ValidateMachine` admits it through `retiredCovering` (`layers.go:260`). `warnUnknownKeys` skips the machine layer (`configengine/config.go:346-347`). The claude-specific retired-key warnings cover only the account keys: `machineAccountKeys.held` at `accountconfig.go:85` feeds `warnRetiredAccountKeys` and the `AccountOverview` warning (`accountverbs.go:297-302`). Neither is extended, so the retired pacing key is never warned of. `LoadConfig`'s doc (`config.go:~107`) still speaks only of a retired account key warning. **Partly covered:** see finding 1.
- **Admission narrowed to the five-hour window** (`refusal`). Its consumers are `orderCandidates` (pick, `ReserveAccount`, `accountswitch`, `accountrow`, `ShowAccounts`/`AccountOverview` next pick), `accountadmit.go:36` for the dobby admit, and dobby's hold line at `dobbyengine/starts.go:642-659`. That hold line prints `forecastText`, which still lists every window and stays accurate. The refusal message's shape is unchanged apart from the window name and target. Tests: `TestAccountForecast_Refusal`, `TestOrderCandidates`, `TestPrepare_RecordsTheAutoPick`, `TestClaude_ReserveAccount` and `TestClaude_ShowAccounts`, all re-seeded. Docs: `claude-accounts.md` "Admission", `overview.md` and the `accountreserve.go` doc comment. **Covered.**
- **`window_room` and `weekly_spend` now pace to the five-hour target.** Docs: `claude-accounts.md:156-158`, `doc.go:128-131` and the template comments. Test: the `TestClaude_AccountOverview` total moved 90→110. **Covered.**
- **Template `horizon` comment trimmed.** Nothing reads the comment. **Covered.**
- **Rule documents.**
  - `PATTERN-config-layers` "Config reinterpretation" (a key move ships a move table) does not reach the machine layer, which no reconcile touches. So retiring the key rather than adding a move table is consistent with it.
  - `PATTERN-config-key-names`: every key the new comments and docs name is written in full as `claude.pacing.&lt;key&gt;`, and the refusal renders it through `keyName`.
  - Declared PATTERN changes: none declared.
- **Commit messages.** There is no `Pattern-Departure:` or `Loosened-Check:` trailer. The `Root-Cause:` trailer on 02efd702e names the floor in `rateTally.rate`, which the diff removes. No assertion was loosened: the 95 % no-rate refusal row became a 96 % row asserting the full message. **Covered.**

**Findings:**

1. **LOW, consistency.** `internal/shuttleengine/claudeengine/config.go:92`: a machine file that still sets `claude.pacing.target` is read as absent and never warned of. Every other retired machine key in this module warns once per process with an `--unset` way forward, and `lym claude account show` warns of it too. An operator who tuned the old target, for example to 70, silently gets 95. The retired-key warning set (`machineAccountKeys` and `held` in `accountconfig.go:72-90`) and the `LoadConfig` doc comment (`config.go:~107`, "A machine file still holding a retired account key loads as if it did not, and the load warns of it") are left out of the change. Evidence: `configengine/config.go:346-347` (`warnUnknownKeys` skips the machine layer) and `accountconfig.go:85` (only the three account keys are held).

Tool calls (none created a throwaway repository):
1. grep for every file mentioning pacing, plus stale "85 %" or "every window" wording, to find readers outside the manifest.
2. grep over the pacing callers' comments and dobby's `starts.go`, to check the consumers' wording against the narrowed admission.
3. grep over caller comments in shuttleengine and claudeengine for stale target or window wording, plus the pacing lines of `claudecli/cli.go`, which the manifest lacked.
4. Read `claudecli/cli.go`'s pacing help and `configreg_test.go`'s pacing rows, which the manifest lacked.
