---
verdict: APPROVED
prior:
  - id: F12
    status: open
    answer: "No commit since round 2 touches the Windows path: linkSharedEntries still calls fslink.CreateFileLink, which refuses unconditionally on Windows, and no register text states that limit. The parent's ruling (creel #4809, operator, 2026-12-02) drops native Windows support and settles the choice as option (b), so the finding is carried with that fix alone and lowered to MEDIUM, since the code is now right and only its stated way forward is missing."
findings:
  - id: F13
    carries: F12
    severity: MEDIUM
    class: consistency
    location: internal/shuttleengine/claudeengine/accountregistry.go#RegisterAccount
    summary: "On native Windows register refuses every number whose account directory lacks settings.json or CLAUDE.md while ~/.claude holds it, since fslink.CreateFileLink always refuses there; neither the RegisterAccount doc comment, the Long text of accountRegisterCmd in internal/claudecli/machine.go, nor the register bullet of docs/reference/claude-accounts.md states that limit or its way forward, and the refusal itself points at fixing the cause or moving to Linux or macOS"
    fix: "Option (b) of the parent's ruling only: change no code, keep the refusal and the RegisterAccount signature in internal/shuttleengine/accountkeeper.go, and keep TestClaude_AccountRegistry's Windows skip. Add the limit with its way forward in three places. (1) In the RegisterAccount doc comment in internal/shuttleengine/claudeengine/accountregistry.go, after the line 'A link that fails removes a directory this call created and registers nothing.', add the line: 'On Windows a file cannot be linked, so it refuses while the directory lacks a shared file `~/.claude` holds; copying that file into the directory by hand and registering again passes.' (2) In the Long text of accountRegisterCmd in internal/claudecli/machine.go, after the sentence ending 'an entry already there is never replaced.', add: 'On Windows a file cannot be linked, so register refuses while that directory lacks settings.json or CLAUDE.md and ~/.claude holds it; copy the file into ~/.claude-account<n> by hand, then run register again.' Keep the Long text's existing wrap width. (3) In docs/reference/claude-accounts.md, in the register bullet under '## Registering accounts on a machine', after the line 'A number whose directory resolves to `~/.claude`, or exists and is no directory, is refused.', add an indented line: 'On Windows a file cannot be linked, so register refuses while the directory lacks `settings.json` or `CLAUDE.md` and `~/.claude` holds it: copy the file into `~/.claude-account<n>` by hand, then run register again.'"
---

### [MEDIUM] Register's refusal on native Windows is stated nowhere, and its way forward is not the one the parent ruled

**Location:** `internal/shuttleengine/claudeengine/accountregistry.go#RegisterAccount`, with the same gap in `internal/claudecli/machine.go#accountRegisterCmd` and `docs/reference/claude-accounts.md`.

**Issue:** `fslink.CreateFileLink` in `internal/fslink/fslink_windows.go:102` returns an error on every call.
`linkSharedEntries` walks `settings.json`, `plugins` and `CLAUDE.md` in that order and calls `CreateFileLink` for each file entry that `~/.claude` holds and the account directory lacks,
so on native Windows `RegisterAccount` refuses any such number.
A directory it created is removed before the refusal, and the registry is left unchanged, so the failure leaves no half-made account directory and no registry entry.
An existing directory that already holds `settings.json` but lacks `CLAUDE.md` keeps the `plugins` junction made before the refusal;
that junction is the entry a later register would make anyway and is skipped on the next run, so it is no defect.

The refusal's text joins fslink's "run a session that needs one on a Linux or macOS machine" with register's "fix the cause and run `lym claude account register <n>` again".
Neither names the way forward the parent ruled for: copy the file into the account directory by hand, then register again, which passes because `linkSharedEntries` skips an entry the directory already holds.
The three texts that describe register state that each absent shared entry is linked and say nothing of Windows.

No change since round 2 touches this path, and `round-3-changes.md` is empty.
The `AccountKeeper.RegisterAccount` signature, its callers in `internal/claudecli/machine.go`, and the test callers in `internal/boardcli`, `internal/battencli`, `internal/shuttleengines` and `tools/tokencount` are unchanged and agree with each other.
With native Windows unsupported, the code's behaviour is what the operator wants; the gap is only the documented limit and way forward, so the finding drops from BLOCKING to MEDIUM and from `decision` to `consistency`, as the parent ruled it in scope.
