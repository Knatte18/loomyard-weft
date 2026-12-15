```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes, ran one concrete case through each, and report the results.

**Functions and branches, with the case run:**
- `writeStandInLogin`:
  - `{"claudeAiOauth":null}` → `oauth` stays nil and the start is refused. Correct.
  - `claudeAiOauth` missing → `json.Unmarshal` of nil fails and the start is refused. Correct.
  - `claudeAiOauth` holding a string → refused. Correct.
  - Real file missing → refused with a way forward, and the error holds no login content. Correct.
  - Default account → the way forward names `&lt;account&gt;`. Correct.
- `seedClaudeState`:
  - Target present, or a planted dangling link → no copy. Correct.
  - Source missing → nil. Correct.
  - Lstat error other than not-exist → error. Correct.
- `readyTentConfigDir`:
  - `loginDir` resolves to `~/.claude` → state is copied from `~/.claude.json`. Correct.
  - Numbered account → state from `&lt;dir&gt;/.claude.json`. Correct.
- `confinedLaunch`:
  - `Account` empty → `claude-tent/default`. Correct.
  - Account 1 linked to the default dir → `claude-tent/1`, `LoginDir=~/.claude`. Correct.
- `tentAccountOf`, `numberedTentAccount`, `defaultTentAccount`, `LaunchedTentAccount`:
  - Record `{Account:"2"}` → confined `/2` and the real login of account 2. Correct.
  - Legacy `default` → `claude-tent/default` and `~/.claude/.credentials.json`. Correct.
- `NextTentAccount` and `accountOfConfigDir`:
  - Account 1 linked to the default dir → now account 1, where it was default before. This matches `Prepare`. Correct.
  - Unregistered dir → refused with the register verb. Correct.
- `resumeConfigDir(confined=true)`:
  - Record `{Account:"2"}` → `recordedAccountLaunch` → account dir 2 → `accountOfConfigDir` → confined `/2`. Correct.
  - Board not told → `known[0]` (`$CLAUDE_CONFIG_DIR` or `~/.claude`) → accounts or default. Correct.
  - The confined branch writes the stand-in during a check. Acceptable.
- `CarryTranscript` and `CheckResume` with the flag: a transcript in account 2's own dir and a confined resume → copied into confined `/2`, then found. Correct.
- `accountGuardedPaths`:
  - `LoginDir` set → plugins and settings only. Correct.
  - Empty `ConfigDir` → nil. Correct.
- `accountGuardedLinks` on a confined dir → links with an empty `Remake`. `checkGuardedLinks` then renders "make each link again", which the next start does. Correct.
- `launchedAccount.loginDir()`:
  - `LoginDir` empty → `ConfigDir`. Correct.
  - `renewalAccount` and `LoginFile` read the real dir. Correct.
- `tenting.forAgent`:
  - Declares `account_dir` only → refused before the account resolves. Correct.
  - Declares `login_file` only → only `login_file` is set. Correct.
  - Account with an empty `LoginFile` → refused. Correct.
  - Resolve error → wrapped. Correct.
- `operatorLaunchInTenter`:
  - Policy declares no account → the closure is never called, `account.Env` is nil, and `inside` equals `launch.Env`. Correct.
  - `Tent` nil → zero `Account` → `declaredAccount` refuses. Correct.
  - Default-dir account → `CLAUDE_CONFIG_DIR=""` is overwritten by the confined dir. Correct.
- `runOperatorSession(mayConfine=false)` → login never wrapped in tenter. Correct.
- `addAccountConfigDirs`:
  - Registry read fails → only `default`'s confined dir is added. Correct.
  - `tentConfigDir` fails → warning, then break. Correct.
- `Runner.launchConfined` together with `launchWithTenter`: the two read the switch separately. **Incorrect when the switch flips between the reads** (finding 2).
- `prepareLaunch`, `relaunchForReprompt` and `Open` all set `Confined`, and `checkResume` passes the same flag. Correct.
- `RenewLogin` reached from `restartAfterLoginFailure` on a confined run, with the real token unexpired but refused by the provider. **Incorrect** (finding 1).
- `restartAheadOfLoginExpiry`: the held stand-in expires a year ahead, so it never acts. That matches the stated design. Correct.

**Findings:**

1. **MEDIUM, design.** `internal/shuttleengine/claudeengine/loginrenew.go:151-191`, together with `recordLaunchLogin` at `claudeengine.go:409`.
   - The repeat-refusal check in `RenewLogin` compares the real login against the stand-in's digest, so a confined session whose real token the provider refuses is restarted again and again with no renewal and no error.
   - Evidence:
     - A confined launch records the stand-in's digest as held: `recordLaunchLogin(runDir, launched.ConfigDir)` with `ConfigDir` set to the confined dir.
     - `RenewLogin` reads `before` from `launched.loginDir()`, the real login, and takes `refused := held.TokenSHA256`, the stand-in.
     - On `again=true`, `before.usableAt &amp;&amp; loginTokenDigest(before.accessToken) != refused` is always true, so it returns nil without running `claude auth status`.
     - `restartAfterLoginFailure` (`loginrestart.go`) then relaunches. `Prepare` records the stand-in again, and the cycle repeats.
   - The "refused again" error at `loginrenew.go:186` can never fire for a confined run.
   - This contradicts the change description's claim that a failed login still renews the real login.

2. **LOW, design.** `internal/shuttleengine/tenter.go:570-578` (`launchConfined`) against `tenter.go:616-640` (`launchWithTenter`).
   - `Spec.Confined` and the tenter wrap each come from a separate `tentingNow()` read, so a switch flip between `Prepare` and the wrap gives a mismatched launch:
     - confined but not wrapped: the session sends the stand-in token straight to the provider and every request fails;
     - wrapped but not confined: the session exports the real account dir, which no grant reaches, and the start fails.
   - Callers at `tenter.go:555`, `relaunch.go:67` and `open.go:208` decide once and wrap later.
   - A fix passes the one decision through to the wrap.

Tool calls:
1. `loginrenew.go:140-192` and `loginrestart.go:60-200`: the `RenewLogin` refusal logic and its restart callers were outside the manifest.
2. `resume.go:60-100` and `transcriptread.go:55-86`: the fallback in `unconfinedResumeConfigDir` and the order of the known dirs were outside the manifest.

I created no throwaway repositories.
