```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: one finding. The fix's code claims hold at HEAD; one dated Constraint claim was never observed on that date.

**[MEDIUM] The noble Constraint dates two packages nobody observed**
- **Changed text:** `decision-record.md`, Constraints, first bullet: "per packages.ubuntu.com/noble/<package> (2026-12-14): `git` 2.43, `tmux` 3.4, `build-essential`, `gh` 2.45".
- **Problem:** The new date stamp claims all four were seen on packages.ubuntu.com that day. The fixer's own lookup confirmed git 2.43 and gh 2.45. The tmux page timed out twice ("tmux, curl: not confirmed"), and nobody fetched build-essential. F8's fix says "Drop any fact the pin does not confirm".
- **Evidence:** the web-fetch report in this session lists tmux as not confirmed and never fetched build-essential. The `apt-cache policy` run here shows a resolute candidate (3.6a), which is not noble's.
- **Way forward:** put the date only on git and gh. Leave tmux 3.4 on the existing `internal/toolfloor` floor citation without the date, or mark it unconfirmed.

These claims hold at HEAD:
- **D1's registry seed write:** `registeredNumbers` calls `updateRegistry` when no record is found, so the first read writes the registry (`internal/shuttleengine/claudeengine/accountregistry.go:79-97`).
- **D6, empty registry:** `seedNumbers` returns no numbers when there is no `.claude-account<n>` directory (`accountregistry.go:131-162`).
- **D6, login verb:** `lym claude login <n>` takes an account number. Its help text shows the example `lym claude login 3` (`internal/claudecli/machine.go:159-172`).
- **D6, register verb:** `lym claude account register <n>` exists (`internal/claudecli/machine.go:53`).
- **D6, login status:** `registeredAccountNumbers` reads accounts through `shuttleengines.AccountKeeper` (`internal/machinecli/cli.go:141-157`), and `RegisteredAccount.LoggedIn` is filled by `RegisteredAccounts` (`accountregistry.go:306-318`).
- **D4, dotnet:** `internal/farmlisten/provision.go:63` says the SDK honours the `global.json` of the directory.
- **D2, pty route:** the python preset sets `shuttle.deny_python: false` (`internal/langtable/languages.yaml:203`).

I created no throwaway repositories.

Tool calls:
- I read `accountregistry.go:70-100` and `internal/claudecli/machine.go:150-185`. My context lacked `registeredNumbers`' write path and the login verb's argument form.
