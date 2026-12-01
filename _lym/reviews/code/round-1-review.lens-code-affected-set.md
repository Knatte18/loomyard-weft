```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. I checked what the diff's changes force outside the lines it touches.

**Per change: the affected set and whether the diff covers it**

- **`claude.accounts` and `account_pins` replaced by `claude.registered_accounts`**
  - Covered: template.yaml, the doc.go files, configreg's classification test, docs/reference/claude-accounts.md, the battencli integration test, and the shuttleengines and tokencount tests.
  - A grep of the Go, markdown and yaml sources finds no other stale reference.
  - One stale test message is left: `shuttleengines_test.go:393,396` still says "under a listed account" (NIT).
- **`AccountKeeper` gains `CheckAccountNumber`**
  - Covered: claudeengine is the only implementer, and the board CLI is its only caller.
- **`Board.PromoteTo` takes a new `account` parameter**
  - Covered: every caller is updated (boardserve write.go and server_test, the boardengine tests, export_test).
- **`RecordStatusLine` line format and the status line on every session**
  - Covered: claudecli help and doc.go, the claudeengine doc, docs/reference, the accountenv, command and accountverbs tests.
- **New `Task.Account` field**
  - Covered: `UpsertPayloadKeys`, the replay table, the runlock doc, the upsert Use/Long help, the boardcli doc and the boardengine doc.
  - The upsert help's `run_settings` line was rewritten and is now wrong (finding 2).
- **Beam-project refusal and beam-flag refusal**
  - Both name `lym config beam --set account=&lt;value&gt;`, but beam.yaml (dobbyengine/template.yaml) has no `account` key (finding 3).
- **New names `default`, `auto` and `account`**
  - Each is declared in more than one place, against PATTERN-code-conventions (finding 1).
- **Declared PATTERN changes**
  - My directive renders no declared-changes list, so I raise nothing under that bullet.
  - `pattern/PATTERN-config-layers.md:147` still reads "No board field carries a per-task beam setting." `beam.account` is not in `beamsetting.TaskKeys` yet, so this is not yet a violation.
- **Commit messages and trailers**
  - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers in the range. Nothing to judge.

**Findings**

1. **BLOCKING, design.** `internal/boardengine/task.go:301-306` and `internal/shuttleengine/claudeengine/accountconfig.go:66-70`, plus `internal/runprofile/runprofile.go:26-28`.
   - The account names `default` and `auto` are declared twice: as `boardengine.AccountDefault`/`AccountAuto` and as claudeengine's `defaultAccountName`/`autoAccountName`.
   - The beam key `account` is declared in runprofile (`AccountSettingKey`), not in `beamsetting`. `beamsetting.go:1-4` says every package takes a beam key's name from there.
   - This breaks PATTERN-code-conventions: "a name or path that can go stale is one named constant, declared once and referenced everywhere" (`pattern/PATTERN-code-conventions.md:11`).
2. **MEDIUM, consistency.** `internal/boardcli/cli.go`, upsert Long help, the `run_settings` line.
   - The help now lists only `beam.pull_request, beam.land_notice, beam.run_watch` as per-task keys.
   - It drops `beam.autonomy`, `beam.window_placement` and `beam.plan_ahead`, which are still per-task keys (`internal/beamsetting/beamsetting.go:28-30`, `TaskKeys`). The base text at line 703 listed them.
   - No decision licenses this, and it leaves the help wrong.
3. **MEDIUM, consistency.** `internal/boardengine/task.go` `checkProjectFields` and `internal/boardengine/ownerset.go` `refuseBeamFlagOverEntrySettings`.
   - Both refusals tell the operator to set the account with `lym config beam --set account=&lt;value&gt;` (or `--set &lt;key&gt;=&lt;value&gt;`) in beam.yaml.
   - The beam module's template (`internal/dobbyengine/template.yaml`) has no `account` key, so following that way forward fails as an unknown key at HEAD.
   - No test reaches it.
4. **NIT, consistency.** `internal/shuttleengines/shuttleengines_test.go:393,396`.
   - The failure messages still say "under a listed account" after the test moved to a registered numbered account.

**Tool calls**

1. Grepped for stale old-key wording and for `AccountKeeper` implementers and callers. The context lacked a repo-wide search.
2. Read the stale-match lines, PATTERN.md and pattern/ mentions, and the record's PATTERN section. Needed to place each match and check the rule documents.
3. Read `pattern/PATTERN-config-layers.md` on board fields. Needed to judge `Task.Account` against the rule text.
4. Searched for a beam `account` key and for `AccountSettingKey` uses. Needed to judge the beam refusal's way forward.
5. Located the beam module template and the PATTERN-code-conventions rule line. Confirmed there is no `account` key and got the constant rule text.
