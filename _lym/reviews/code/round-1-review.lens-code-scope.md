```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's Work points (the record has no `Added after Discussion` entries).

**Decisions (Work points of the board entry under `## Goal`)**
- W1: `lym s` over an area hub from a host shell starts the beam inside the area as `lym beam start` does, then attaches as the host `lym reed attach` does.
- W1b: the refusal's way forward names the verbs a host shell can run.
- W2a: write on `claude-accounts`, and on each Claude config directory and file lym's accounts use.
- W2b: read on `~/.ssh/known_hosts` and connect on the socket `$SSH_AUTH_SOCK` names, never a read of a private key.
- W2c: write on any other lym state path a beam start writes outside the hub, found by reading the code paths of beam start, run start and landing.
- W2d: each grant is derived, never added through the area file, and `docs/area-contract.md` lists it.
- W3: a test boots an area on a temp hub and runs a beam start's account reservation and an ssh known_hosts read inside it.

**Changes → decision**
- C1, the shortcut host exemption and argv filter (`cmd/lym/main.go`: `exemptOverAreaHub`, `argvExemptOverAreaHub`, `shortcutRunsArgv`, the PersistentPreRunE guard; `internal/shortcutcli/shortcut.go` `Mount`, `mount`, `newShortcutCmd`; `internal/shortcutcli/doc.go`) → W1.
- C2, the `areacli.RootCheck` signature changed to take an `exempt` bool (`internal/areacli/guard.go`, its doc comment) → forced by C1.
- C3, the new way-forward text (`guard.go` `hubServerWayForward`, `internal/areacli/doc.go`, `cmd/lym/areahubrefusal_integration_test.go`) → W1b.
- C4, the README `lym s` row and the `docs/overview.md` `lym s` sentence → forced by C1.
- C5, the derived write on `claude-accounts`, the directory created when absent, and the doc of the `CheckWrites` exception (`internal/areacli/geometry.go` `hostGeometryOf`; `internal/areaengine/ruleset.go` Geometry field, `Ruleset`, `CheckWrites` doc; `internal/areaengine/doc.go`) → W2a, `claude-accounts` part only.
- C6, the derived known_hosts read, agent socket connect and `SSH_AUTH_SOCK` in the area env (`geometry.go` `knownHostsPath`, `agentSocket`, machine fields; `ruleset.go`; `internal/areaengine/env.go` `SSHAgentSocketEnv`, `EnvRoots.SSHAgentSocket`, `Env`; `internal/areacli/inside.go`; `internal/areaengine/doc.go`) → W2b.
- C7, the grants listed in `docs/area-contract.md` and `docs/overview.md`, and stated as derived → W2d.
- C8, the `TestArea` subtest `APaneTakesAClaudeAccountAndReachesSSHWithoutAKey` → W3, in part.
- C9, the `TestRuleset`, `TestCheckWrites` and `TestEnv` rows, the `secretNames` comment, the `TestShortcut_Run` row and the `TestShortcuts_FileAndRootListing` assertion → forced by C1, C5 and C6.
- No change traces to no decision. Leaving out `adopt` from `lym s` over an area hub follows from W1, which asks `lym s` to start the beam as `lym beam start` from a host shell does.

**Decisions → changes**
- W1: C1, with C2 and C4 forced by it.
- W1b: C3.
- W2a: C5 for `claude-accounts`. Nothing builds the Claude config directory and file part.
- W2b: C6.
- W2c: no code change. The only evidence is the change description's claim that the search was done and found only `claude-accounts`.
- W2d: C7.
- W3: C8, in part. It probes write access to the lock files and runs no account reservation.

**Findings**

1. MEDIUM, class scope (the handler may rule it `decision`, since the fix needs a ruling).
   - Location: `internal/areaengine/ruleset.go` `Ruleset` and `internal/areacli/geometry.go` `hostGeometryOf`.
   - Summary: the entry asks for write "on each Claude config directory and file lym's accounts use" (`~/.claude`, `~/.claude-account<n>`, `~/.claude.json`). The diff grants none of them.
   - The commit cf592f2ed and the change description's "Design decisions" give a reason: sessions inside the area log in through the area's own config directories, and a write on the host's directories would reach settings and hooks that host Claude runs.
   - The record carries no `Added after Discussion` entry that licenses this narrowing.
   - The narrowing does match `docs/area-contract.md`, which already says the area refuses a write grant on a file outside the hub that a host program reads or runs. That is why the parent should rule on it rather than the fixer adding the grant.
   - Evidence: `_lym/discussion/decision-record.md:30`; `git log` body of cf592f2ed ("No private key and no user Claude config directory is granted"); `_lym/landing/summary.md` "Design decisions", first bullet; `claudeengine/accountenv.go` `accountLaunch` (inside an area the config dir is the area's own).

2. MEDIUM, class scope.
   - Location: `internal/areacli/area_test.go:1463` (subtest `APaneTakesAClaudeAccountAndReachesSSHWithoutAKey`).
   - Summary: the entry asks for a test that "runs a beam start's account reservation" inside a booted area. The subtest only probes write on `ledger.json.lock` and `registry.json.lock`, and runs no reservation through `claudeengine`.
   - The change description says so: a full reservation needs a registered account with a login.
   - The known_hosts read part is built: the subtest reads the file from a pane.
   - Evidence: `_lym/discussion/decision-record.md:34`; diff `004-internal-areacli.diff` lines 32–36; `_lym/landing/summary.md` "Test of the reservation".

3. LOW, class scope.
   - Location: `internal/areacli/geometry.go` and `internal/areaengine/ruleset.go`, against W2c.
   - Summary: the diff adds no grant and no test for "any other lym state path a beam start writes outside the hub". Whether that search was done rests on the change description's claim alone. No commit message records it, and no test runs a beam start inside an area to show nothing else is refused.
   - From my own reading, the run's `githubclient` token goes through `InstallAreaToken`, and Claude state lives under `claude-accounts`. Nothing I read contradicts the claim.
   - Evidence: `_lym/discussion/decision-record.md:32`; `_lym/landing/summary.md` "Other lym state a beam start writes outside the hub"; `cmd/lym/main.go` `installAreaSeams`.

Tool calls: none. Every item came from context already read in the handler's reading wave.
Throwaway repositories: none created.
