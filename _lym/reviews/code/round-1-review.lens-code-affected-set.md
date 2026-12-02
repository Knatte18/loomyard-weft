```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each change the diff makes, find what calls, reads, asserts or describes it, and flag every member the diff leaves wrong.

**The list, per change**

- **The auto pick now takes the forecast order instead of the expiring-quota rule** (`accountpick.go`, `pickorder.go`, `accountrow.go`, `accountswitch.go`, `accountverbs.go`).
  - Callers updated: `pickRow`, `unboundAccount`, `SwitchAccount`, `ResolveAccount`, `ShowAccounts`, `AccountOverview`, `launchConfigDir` (its caller is `resume.go:50`).
  - Tests updated: `accountpick_test.go`, `accountverbs_test.go`, `accountletters_test.go`.
  - Docs updated: `claudeengine/doc.go` and `docs/reference/claude-accounts.md`.
  - **Left stale:**
    - the `SwitchAccount` doc comment in `accountswitch.go:30`;
    - the `beamsetting.AccountAuto` comment in `beamsetting.go:66`;
    - the operator-facing `account:` comment in `dobbyengine/template.yaml:14`.
- **`AccountKeeper` gains `AdmitAccount`, `AccountOrder` and `ExplainPicks`** (`shuttleengine/accountkeeper.go`).
  - The only implementation is the Claude engine, which has all three. No fake implements the interface.
  - `shuttleengines_test` only type-asserts the keeper.
  - `claudecli` calls `ExplainPicks`. `AdmitAccount` and `AccountOrder` have no caller, which is expected: the follow-on task uses them.
  - Covered.
- **`AccountUsage`/`UsageWindow` gain fields, mirrored in `boardengine.HubAccount`/`HubAccountWindow`** (the `hubgeom` conversion relies on the two window types having identical fields).
  - Both structs gained the same fields in the same order, so the conversion still compiles.
  - `hubgeom` copies `BlockedUntil` across.
  - No existing `boardengine` or `hubgeom` test asserts the account rows.
  - Covered.
- **The overview names accounts `A, B [1]` instead of `account1`, and the next-pick reason text changed.**
  - Updated: `accountverbs_test.go` and `accountletters_test.go`.
  - The README's Settings rows pick up the new name through `boardengine.accountRows`.
  - `docs/reference/claude-accounts.md` is updated.
  - Covered.
- **New account block in the batten overview window and in `lym beam status` (JSON key `accounts`).**
  - Updated: `battencli/overview.go` long help, `beamcli` help and `doc.go`, `docs/reference/claude-accounts.md`.
  - **Left stale:** `docs/overview.md:904` (what Status prints) and `docs/overview.md:1838` ("Below the dobby come the orch lines…").
  - Readers of the status JSON elsewhere (`orch-role.md:520`, `README.md:95`) describe it only in summary; the new key is additive.
- **README per-account Settings rows now show forecast, stale, absent and block** (`boardengine`).
  - Updated: `boardengine/doc.go`, `docs/reference/claude-accounts.md`.
  - **Left incomplete:** `docs/overview.md:521` still says only "a row per Claude account registered on the rendering machine", which is not wrong, just less detailed. NIT at most; I raise no finding.
- **New `claude.pacing` key block** (`template.yaml`, `config.go`, `pacing.go`).
  - Classified `CategoryMachine` in `ConfigSpec`, and the template carries its defaults.
  - Fixtures updated: `config_test` and `prepare_test`'s `ttlConfig`.
  - **Rule miss:** the reference doc names the keys bare instead of in full (PATTERN-config-key-names).
- **Window-name constants `fiveHourWindow` and `sevenDayWindow`** (`forecast.go:25-28`).
  - **Rule miss:** `accountverbs.go:18-31` still spells `"five_hour"` and `"seven_day"` as literals in three maps (PATTERN-code-conventions).
- **Session ledger gains `Reservations` and `Picks`.**
  - Reads and writes go through `readCacheRecord`/`updateCacheRecord`, which use `internal/state`, so unknown keys survive (PATTERN-tolerant-records).
  - `doc.go` and the reference doc describe both. Covered.
- **`claude account show --explain`.**
  - Updated: `claudecli` Long and `doc.go`, `docs/reference/claude-accounts.md`. Covered.
- **Commit messages:** no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer in the range. Nothing to judge.
- **Declared PATTERN changes:** the directive declares none. Nothing to check.

**Findings**

1. **MEDIUM · consistency** · `internal/shuttleengine/claudeengine/accountswitch.go:30`
   - The `SwitchAccount` doc comment still says "it picks the account whose quota would go unused first". The diff replaced that pick with the forecast order: `pickAccount` over `orderCandidates` at `accountswitch.go:91-101` of the diff.
   - Evidence: `accountswitch.go:24-34` (read).
   - Fix: say it takes the first other unblocked logged-in account of the pick's candidate order.

2. **MEDIUM · consistency** · `internal/dobbyengine/template.yaml:14`
   - The operator-facing comment on the `account` key still defines `auto` as "the account whose quota would go unused first among those the hub's letters map to". The diff removed that pick (D9).
   - Evidence: `dobbyengine/template.yaml:14`.
   - Fix: describe auto as the account the forecast pick takes first among those the hub's letters map to.

3. **LOW · consistency** · `internal/beamsetting/beamsetting.go:66`
   - The `AccountAuto` doc comment still says the owner machine picks "the account whose quota would go unused first", which the diff no longer does.
   - Evidence: `beamsetting.go:62-68`.
   - Fix: reword it to the forecast pick.

4. **MEDIUM · consistency** · `docs/overview.md:904` and `docs/overview.md:1838`
   - The overview doc still says beam status prints the dobby section, the orch and the adopt checks, and that "Below the dobby come the orch lines". The diff inserts the accounts block between the dobby and the orch lines (`battencli/overview.go` `frame`) and adds `accounts` to the status envelope (`beamcli/cli.go`).
   - Evidence: `docs/overview.md:902-906` and `1826-1840`.
   - Fix: name the accounts block in both places.

5. **BLOCKING · consistency** (PATTERN-config-key-names) · `docs/reference/claude-accounts.md`, new Admission and Settings text (diff 001, lines 37-68)
   - The changed doc names config keys bare: `horizon`, `rate_span`, `minimum_active_time`, `fallback_cap`, and the list `enabled`, `target`, … `weights`.
   - The rule says a key named in a doc is written in full, `&lt;module&gt;.&lt;dotted path&gt;`, such as `claude.pacing.rate_span`.
   - Only `claude.pacing.target` is written in full.
   - Evidence: diff `001-docs-reference.diff:37,43,47,49,67-68`.
   - Fix: write each key in full.

6. **BLOCKING · consistency** (PATTERN-code-conventions, named constants) · `internal/shuttleengine/claudeengine/forecast.go:24-28` against `accountverbs.go:18-31`
   - The diff declares `fiveHourWindow` and `sevenDayWindow`, but the same names stay literals in `accountWindows`, `statusLineWindowLengths` and `statusBarWindowLabels`.
   - The window name is now declared twice instead of once and referenced everywhere.
   - Evidence: `accountverbs.go:18-31` (read), `forecast.go:25-28` (diff 010).
   - Fix: use the constants in those three maps.
   - The repeated literal predates the diff, so the handler may weigh the severity; the duplicate declaration is new.

**Tool calls**

1. A repository grep for stale pick wording, docs that describe the views, old `account&lt;n&gt;` labels, key docs and account-row fixtures. The manifest had no repository-wide search for readers outside the diff.
2. `accountswitch.go:24-34`, `beamsetting.go:62-68`, and docs, templates and fixtures that describe the pick. These are the stale hits from call 1, outside the manifest.
3. The overview, README and orch-role lines that describe beam status and batten overview, plus a search for the key-name rule's test. This checks the readers of the changed window and status output.
4. `docs/overview.md:902-910` and `1826-1845`, plus account mentions in `overview.md`. This reads the stale descriptions call 3 located.
5. `docs/overview.md:518-526` and pick or pacing wording in `overview.md`. This checks the README Settings-row description and any pick description.

I created no throwaway repository.
