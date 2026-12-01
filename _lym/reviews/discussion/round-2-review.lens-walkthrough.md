```yaml
lens: walkthrough
outcome: reported
```

Task: walkthrough lens. I ran each decision's mechanism on one concrete case, using the data each step actually receives.

**Walkthrough list**

- **D1** — Case: `lym board upsert` sets `account: 3` on a task whose owner machine lists only `1` and `2`, written from that owner machine. The value passes the form check, then the owner-machine registration check refuses it with its way forward, then `refuseRunSettingsCaller` gates the caller. **Purpose met.**
- **D2** — Case: a task under a plain project under P0, where the project's `run_settings` sets `beam.autonomy`. The chain is the entry, then the project's entry, then P0's prime files, and the project's value wins. **Purpose met.**
- **D3** — Case: the prime's `beam.yaml` sets `beam.account: auto`, and a task under P0 leaves it unset. The task's worktree files are skipped for this key, then the entry, then P0, which gives `auto`. **Purpose met.**
- **D4 and the added entry "Old account keys read as absent with a warning"** — Case: neve's machine file `claude.machine.yaml` still holds the old `accounts:` list (name, config_dir, weight) and `account_pins.beams`, after the landing.
  1. A launch calls `loadConfigOrRefuse`, then `LoadConfig`, then `configengine` `readLayers`.
  2. For `LayerMachine`, `ValidateMachine` runs first. The old `accounts` value is a sequence while the new template's is a mapping, so it is refused with "the claude template holds a different shape; way forward: remove it from the machine override". `account_pins` is gone from the template, so it is refused as "not in the claude template" unless it is declared in `RetiredKeys`.
  3. The error comes back marked `ErrInvalid` before the claude engine reads any key.
  - End state: every launch is refused, with a generic way forward that names no `--unset` command. **Purpose missed.** The added entry wants a warning and a launch, and D4's own claim that the claude engine's load check does the refusing is also wrong.
- **D5** — Case: a new task worktree under P0 set to `1`, with `~/.claude-account1` logged in and `1` listed. Batten resolves through D2, the registration and login checks pass, and the `rows` entry is written as value `1`, account `1`. **Purpose met.**
- **D6** — Case: P0 changes from `1` to `auto`, and the prime row says `1`. At the next launch the value differs and is `auto` while the row is not, so D8 picks and the row is rewritten. **Purpose met.**
- **D7** — Case: a task launch with row `2`. `EngineWorktree` hands over the resolved value, the launch reads the row, exports `~/.claude-account2`, and records `2` in `account.json`. **Purpose met.**
- **D8** — Case: account 2 at 5h 85% / 7d 5% against account 1 at 7d 40% with no 5h window. Use is 85 against 40, so account 1 is picked. **Purpose met.**
- **D9** — Case: a fixed row `1` hits a usage limit in the Wait path, and `SwitchAccount` returns an error (for example, a failed account-file lock). `switchAccountAtLimit` logs at Warn and returns `handled=false` "as it is without a switch". D9 places the wait at the sites that "take a false switch" but never says whether an error takes the wait or `retryAPIError`. If it takes `retryAPIError`, the fixed-account run ends as `OutcomeAPIError` instead of waiting. **Purpose missed on the error path only.**
- **D10** — Case: the operator runs `env -C &lt;taskwt&gt; lym claude account set 2` with `2` listed. The row is written, and the next launch copies the transcript into the new account's directory. **Purpose met.**
- **D11** — Case: an entry set to `1` after its row was written with `2`. `--text` shows the resolved `1` and adds the row's `2` because they differ. **Purpose met.**
- **D13** — Case: launched account `2` with both windows read. The line is `account2: [5h: x%] [7d: y%]`. **Purpose met.**
- **Added entry "Every session shows the account line"** — Case: a hub with no `claude.accounts`, session on `default`. D7 installs the status line on every account and records `default`. **Purpose met.**

**Findings**

1. **BLOCKING, design**
   - Location: `_lym/discussion/decision-record.md:109`, D4's refusal sentence. The same refusal also appears at Constraints line 291, Open risks lines 308–309, and in the D4 acceptance criterion at line 320.
   - Summary: the added entry "Old account keys read as absent with a warning" is not folded in, and its mechanism cannot run as the record stands:
     - D4 still refuses the old shape and `account_pins`, and its criterion pins that refusal.
     - Even a claude-engine fix could not read the keys as absent. `configengine`'s machine-layer read runs `ValidateMachine` before the engine sees the file, and refuses a list where the template holds a map ("holds a different shape") and a key the template lacks.
     - `RetiredKeys` cannot cover `accounts`, because `accounts` stays a live template key.
   - So every launch stays refused, with the generic message "remove it from the machine override".
   - Evidence: `internal/configengine/layers.go:511-517` (`readLayers` validates the machine layer), `:367-369` (shape refusal), `:363-365` (key the template lacks), `:211-224` (`retiredCovering`); `internal/shuttleengine/claudeengine/claudeengine.go:100-105`.
2. **LOW, design**
   - Location: `_lym/discussion/decision-record.md:198`, D9.
   - Summary: D9 says a fixed, missing or candidate-less `auto` row "does not switch and waits", but a `SwitchAccount` that errors is logged and handled "as it is without a switch". The record does not say whether that error path waits, so a fixed-account run whose switch errors may still go to `retryAPIError` and end as `OutcomeAPIError`.
   - Evidence: `internal/shuttleengine/accountrelaunch.go:137-143` and `:50-54`.

**Tool calls:** none made; my context already held everything this lens needed.
