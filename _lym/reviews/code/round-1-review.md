---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/claudeengine.go:409
    summary: A confined launch records the stand-in's digest as the held login, so RenewLogin's refused-again check compares the real token with the stand-in and a provider-refused real token restarts the session in a loop with no renewal and no error
    fix: "In Prepare at claudeengine.go:409, record the token tenter injects, not the stand-in. When launched.LoginDir is set, record the digest of the access token in launched.loginDir()'s credentials file with ExpiresAt left 0, so HeldLoginExpiry answers known=false and restartAheadOfLoginExpiry still never acts on a confined session. For example, give recordLaunchLogin a flag that drops the expiry and call it with launched.loginDir() for a confined launch. RenewLogin (loginrenew.go:151-191) then takes refused as the real token's digest, and a second refusal of an unchanged real token reaches `claude auth status` and the refused-again error. Add a row to the RenewLogin table in loginrenew_test.go (unverified: that its table builds a run record with login_dir) for a confined run refused twice on an unchanged real login, wanting the refused-again error. Check that OpenLaunch records no held login of its own; grep found recordLaunchLogin only at claudeengine.go:409."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:850
    summary: The overview still says the tenting switch starts both `lym claude run` and `lym claude login` under `lym tenter run`, but login now always starts outside tenter
    fix: "Replace the sentence at docs/overview.md:850 with one saying the same switch starts the operator's own session from `lym claude run` under `lym tenter run`, on the account's confined config directory, while `lym claude login` always starts outside tenter, since the login it stores belongs in the account's own directory."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The change description calls the door two-way, but reverting the landing commit does not undo its effect, since each hub's approved `_tenter/grants.yaml` must declare login_file, which the reverted code never fills, and confined runs' account.json records carry login_dir"
    fix: "In the `## Merge danger` section of _lym/landing/summary.md, change the line to `**Door:** one-way` and leave `**Blast radius:** tenting` as it is. The reason: after landing, every hub's approved policy declares login_file. The reverted code (tenting.forAgent fills only account_dir) leaves that placeholder empty, so tenter refuses every tented start until the operator copies and approves the older policy again."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tenter.go:570
    summary: launchConfined and launchWithTenter each read the tenting switch on their own, so a switch flip between Prepare and the wrap starts a confined launch outside tenter, which sends the stand-in token to the provider, or an unconfined launch inside tenter on a config dir no grant reaches
    fix: "Decide once per launch. In prepareLaunch (tenter.go:548-565), relaunchForReprompt (relaunch.go:64-72) and Open (open.go:205-212), keep the value launchConfined returns. Have launchWithTenter take that decision in place of reading tentingNow again: wrap exactly when the confined flag is set, and keep its RequireTenter refusal when the switch is on and no tenter is found. Every launchWithTenter caller then passes the flag, with the variable name chosen by the fixer."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-tent-git-writes.md:82
    summary: The background gives an operator's `lym claude login` under tenter as an example of an unplaced session, but login never runs under tenter now
    fix: At pattern/PATTERN-tent-git-writes.md:82, drop the words naming `lym claude login` from the example, so it reads that a session with no pane identity record, such as an operator's `lym claude run` under tenter, is not placed.
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/claudeengine.go:198
    summary: The Prepare and OpenLaunch doc comments say the launch names the account's real credentials as a guarded path, but accountGuardedPaths names no credentials for a confined launch
    fix: "In the Prepare doc comment (claudeengine.go, the line `The launch names the account's plugin tree, settings and real credentials as paths its session must not write.`) and the matching OpenLaunch doc comment line in command.go, say it names the plugin tree and settings, plus the credentials only when the session runs on the account's own directory."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/loginreplaced.go:2
    summary: The loginreplaced.go header, the DeathCauseLoginReplaced comment and the ErrAgentDiedOnLoginReplaced text still say in the present tense that tenter holds a session's login file read-only, which the shipped policy no longer does
    fix: "Reword loginreplaced.go lines 2-3 and the DeathCauseLoginReplaced comment at line 17 as the diff reworded shuttleengine/doc.go:236: tenter ended such a session under a policy that held its login file read-only. Leave the ErrAgentDiedOnLoginReplaced text (line 23) as it is, since a session under such an older policy is what prints it."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-lym-files.md#Machine-wide state
    summary: The Machine-wide state section lists each per-user state directory lymdirs names and who may reach it, but has no bullet for the new claude-tent directory, which confined sessions write
    fix: "Add a bullet to the Machine-wide state list in pattern/PATTERN-lym-files.md. It says the Claude tent directory `lymdirs.ClaudeTentConfigDirName` holds one Claude config directory per account, which a confined session on that account runs on and writes. Each holds a stand-in login and links to `~/.claude`'s shared entries, never the account's real login. No unconfined session runs on it, and its name matches no grant on a hub's directory pattern."
---

### [MEDIUM] A provider-refused real login restarts a confined session in a loop

**Location:** internal/shuttleengine/claudeengine/claudeengine.go:409

**Issue:** `recordLaunchLogin(runDir, launched.ConfigDir)` records the digest of the confined directory's token, the stand-in, as the token the session holds.
`RenewLogin` (`loginrenew.go:151-191`) reads `before` from `launched.loginDir()`, the real login, and takes `refused` from that record.
With `again` set, `loginTokenDigest(before.accessToken) != refused` holds for every real token.
So a real token the provider refuses a second time counts as renewed without `claude auth status`.
`restartAfterLoginFailure` (`loginrestart.go`) then relaunches, `Prepare` records the stand-in again, and the cycle repeats.
The refused-again error never fires for a confined run.
The change description says a failed login still renews the real login from outside, which this path disproves.

### [MEDIUM] docs/overview.md still starts `lym claude login` under tenter

**Location:** docs/overview.md:850

**Issue:** The line says the switch starts the operator's own session from `lym claude run` and `lym claude login` under `lym tenter run`.
`runOperatorSession` now passes `mayConfine=false` for login, so login always starts outside tenter.

### [MEDIUM] The change description's door should be one-way

**Location:** _lym/landing/summary.md#Merge danger

**Issue:** The change description itself says the operator has to copy the shipped policy into each hub's `_tenter/` and approve it.
That policy declares `login_file`.
After a revert, `tenting.forAgent` fills only `account_dir`, so tenter refuses every tented start on a declared placeholder with no value.
The revert therefore does not undo the change's effect, and the door is one-way under the spec's definition.

### [LOW] The confined flag and the tenter wrap read the switch twice

**Location:** internal/shuttleengine/tenter.go:570

**Issue:** `prepareLaunch`, `relaunchForReprompt` and `Open` set `spec.Confined` from `launchConfined()`, which reads `tentingNow()`.
`launchWithTenter` then reads it again on its own.
If the switch flips between the two reads, a launch prepared on the confined directory starts outside tenter and sends the stand-in token straight to the provider.
In the other direction, a launch on the real account directory starts inside a tent that grants only the confined one.

### [LOW] PATTERN-tent-git-writes names a login under tenter

**Location:** pattern/PATTERN-tent-git-writes.md:82

**Issue:** The example of an unplaced session names `lym claude login` under tenter, which no longer happens.

### [LOW] Prepare and OpenLaunch doc comments claim the real credentials are guarded

**Location:** internal/shuttleengine/claudeengine/claudeengine.go:198

**Issue:** `accountGuardedPaths` leaves out the credentials when `LoginDir` is set, but both doc comments still say the launch names the real credentials as a guarded path.

### [LOW] loginreplaced.go describes a read-only login file in the present tense

**Location:** internal/shuttleengine/loginreplaced.go:2

**Issue:** The diff moved `shuttleengine/doc.go` to the past tense ("under a policy that held the login file read-only"), but the file header and the `DeathCauseLoginReplaced` comment still state it as current behaviour.
The shipped policy now mounts no login file.

### [LOW] PATTERN-lym-files lacks the claude-tent directory

**Location:** pattern/PATTERN-lym-files.md#Machine-wide state

**Issue:** The section names each per-user state directory and who may reach it.
`claude-tent` is the first one there that confined sessions write, and it is not listed.

## Rejected

- Scope: the `lym claude login` move outside tenter is forced, since `writeStandInLogin` refuses an account with no OAuth login and a login inside tenter would land in the confined directory; the code-scope lens traced every change to a Goal point.
- Test economy: `TestPrepare_AConfinedLaunchRunsOnTheConfinedConfigDirectory` pins guarded paths, links and the `account.json` record of a confined launch, which `TestPrepare_ExportsTheResolvedAccount` and `TestPrepare_WritesArtifactsAndReturnsConsistentLaunch` cover only unconfined, so it is no duplicate.
- Seeding `.claude.json` into the session-writable confined directory: a numbered account's `.claude.json` was already inside its read-write account grant before this change, so this exposes nothing new for those accounts. For the default account, a claim of a newly exposed secret rests on what Claude Code stores there, which I did not verify in the repository.
- `shuttleparity/prepare.go:106` leaves `Spec.Confined` unset: a parity probe of an unconfined launch, as intended.
