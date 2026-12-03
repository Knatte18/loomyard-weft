```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each output and behaviour the diff changes, find what reads, asserts or describes it, and report each member the diff leaves wrong.

**Per change, the set found:**

- **The `AccountOverview` filter** (`claudeengine/accountverbs.go:286-292`). Its readers are `hubgeom.readAccounts` and `ReadAccountOverview` (`hubgeom/beammodes.go:326-353`), `boardengine.accountRows` (`boardengine/beammodes.go:406`), `battencli.AccountLines` (`battencli/overviewaccounts.go:31`, through `overview.go:730`) and `beamcli/cli.go:424-429`. None of these depends on the full registered set: the next-pick row already used `hubCandidates`, and the "no account registered" warning keys off `accounts`, not `overview.Accounts`. The code is covered. The prose describing these views:
  - **Covered by the diff:** `accountkeeper.go`, `claudeengine/doc.go`, the `hubgeom` doc and `ReadAccountOverview` doc, the `boardengine` doc and `accountRows` doc, the `battencli` file header, the `beamcli` doc, and `docs/reference/claude-accounts.md:197-205`.
  - **Not covered (stale):** `hubgeom/beammodes.go:58` (BeamModes doc), `boardengine/beammodes.go:89` (`HubAccounts.Accounts`), `boardengine/beammodes.go:275` (`settingsSection`), `boardengine/beammodes.go:339` (`hubSettingsTable`), `docs/overview.md:523` and `docs/overview.md:1857`.
- **`ShowAccounts`' new letter-map line and the unlinked-account marker** (`accountverbs.go:201-208`). Its readers are `accountverbs_test.go`, which the diff updates, and `accountletters_test.go:74`, whose row `TwoLettersOnOneNumberBothResolveToIt` still holds `"\n[1] ("`. `accountmigrate_test.go:99` checks only that no error comes back. The `claudecli` help text is updated in the diff. The `claudecli/cli.go:44` parent help ("each registered account's letters and usage") is still true. `docs/reference/claude-accounts.md:206-209` covers the letter-map line but not the marker that replaces an unlinked account's admission.
- **Removing the zero-account `registeredNumbersText` line.** It is replaced by `hubLettersText`, which still ends in the same text. No test asserts the old line on its own.
- **Stencils, PATTERN and commit trailers.** The diff changes no stencil and declares no PATTERN change. Commit trailers: one `Root-Cause:` and no `Pattern-Departure:` or `Loosened-Check:`. PATTERN-config-key-names holds: comments name `claude.account_letters` in full.

**Findings:**

1. **MEDIUM, consistency.** `boardengine/beammodes.go:89`, `:275`, `:339` and `hubgeom/beammodes.go:58` still describe the accounts as every account registered on this machine. Since `AccountOverview` now filters by the hub's letters, these doc comments are stale. Evidence: the lines read "Accounts holds each registered account.", "…and the accounts registered on this machine.", "A row follows for each account registered on this machine." and "…the accounts registered on this machine…".
2. **MEDIUM, consistency.** `docs/overview.md:523` ("a row per Claude account registered on the rendering machine") and `docs/overview.md:1857` ("Below the dobby come the Claude accounts registered on the machine") still describe the README table and the beam window as showing every registered account.
3. **LOW, consistency.** `docs/reference/claude-accounts.md:206-209` describes `lym claude account show` as printing, for each registered account, "whether it admits a session or why not". It does not say that an account no hub letter maps to shows as a bare number with "no letter of the hub maps to it, so no session of the hub runs on it" in place of its admission. The entry expects show to make that plain, and the help text (`claudecli/cli.go:191-192`) does say it.

I created no throwaway repositories.

Tool calls:
1. Grepped tests and prose for readers of the changed functions and outputs, since the manifest's grep didn't cover test files or overview.md lines 919 and 1857.
2. Grepped `accountletters_test.go`, `command_test.go` and `accountmigrate_test.go` for `ShowAccounts` assertions, since the manifest didn't cover these tests.
3. Read `accountletters_test.go:60-127` to check whether `wantShown` still holds under the new marker; the manifest only had lines 15-30.
