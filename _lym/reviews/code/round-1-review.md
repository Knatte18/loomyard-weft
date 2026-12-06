---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/areaengine/ruleset.go#Ruleset
    summary: "The entry asks for write on each Claude config directory and file lym's accounts use (~/.claude, ~/.claude-account<n>, ~/.claude.json); the diff grants none, on a reason the record never licensed"
    fix: "Leave the code in place and defer this finding to the run's parent. The parent has two choices. (a) Accept the narrowing as it stands: inside an area claudeengine's accountLaunch exports the area's own config directory under the hub, which the hub write grant already covers, and docs/area-contract.md already refuses a write grant on a file outside the hub that a host program reads or runs. (b) Ask for the grants as the entry words them: derive write on ~/.claude, each ~/.claude-account<n> and ~/.claude.json in areaengine.Ruleset, exempt them in CheckWrites and from hostInputs, and change docs/area-contract.md's refusal rule to match. The record takes no new correction once this review has begun, so a ruling the record lacks goes to a board note."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/areacli/area_test.go:1463
    summary: The entry asks for a test that runs a beam start's account reservation inside a booted area; the subtest only probes write on ledger.json.lock and registry.json.lock and runs no reservation
    fix: "In TestArea's subtest APaneTakesAClaudeAccountAndReachesSSHWithoutAKey, keep the lock-file probes and also drive one real reservation from a pane. Write a logged-in account under the rig's home: the directory .claude-account1 (testkit accountkit.AccountDirName) holding a .credentials.json. Then run, in a pane, the lym verb whose path reaches claudeengine's ReserveAccount (internal/shuttleengine/claudeengine/accountreserve.go:31, called from internal/battencli/accountpick.go). Assert that it exits 0 and that ledger.json under the rig's claude-accounts directory now holds a reservation. Unverified: which verb reaches battencli's account pick without starting a Claude session, and whether ReserveAccount needs more than the registry and a credentials file. If no verb reaches it without a Claude binary, leave the probes as they are and say so in the change description."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: cmd/lym/areahubrefusal_integration_test.go:73
    summary: No test runs lym s over an area hub from a host shell, so a break in the underAreaHub wiring or the shortcut's pre-run exemption would bring back the refusal or the adopt with no test failing
    fix: "In TestAreaHubRefusal (cmd/lym/areahubrefusal_integration_test.go), or in TestArea's subtest ABeamStartFromAHostShellRelaysTheRunInsideTheArea (internal/areacli/area_test.go:1436), run `lym s` from the prime on the host side. Assert that it is not refused with the hub refusal, and that its beam start runs inside the area, by the same evidence the beam-start subtest already checks. Unverified: whether the attach step `lym s` runs next can end without a terminal in that test. If it cannot, assert only that the output holds no hub refusal and that the beam start's outcome is printed."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/areacli/measure.go:31
    summary: RestrictionToMeasure's doc says it writes nothing beyond the two temp roots, but it now also creates lym's Claude account directory through hostGeometryOf, as `lym area show` does
    fix: "In internal/areacli/measure.go, change the doc line `It creates the area's temp root and the lym temp root when absent, and writes nothing else.` to also name lym's machine-wide Claude account directory, matching hostGeometryOf's doc in internal/areacli/geometry.go."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/areacli/doc.go:89
    summary: The package doc lists the verbs exempt from the hub refusal but not that a shortcut with an exempt argv is now exempt too and runs only those argvs
    fix: "In internal/areacli/doc.go, after the line `The area group, the reed attach, help, `lym config area` and `lym beam start` are exempt from the hub refusal.`, add: `A shortcut is exempt when one of its argvs is, and then runs only those argvs.`"
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/areaengine/env_test.go:92
    summary: The new subtest AreaEnvTakesTheAgentSocketFromTheRootsAlone is a narrow test that the existing broad subtest AreaEnvKeepsTheAllowListAndSetsTheRoots, which compares the whole environment, can hold
    fix: "In internal/areaengine/env_test.go, set SSHAgentSocket to /run/user/1000/gcr/ssh in the roots that AreaEnvKeepsTheAllowListAndSetsTheRoots uses and add SSH_AUTH_SOCK=/run/user/1000/gcr/ssh to its want. Its host input already carries an SSH_AUTH_SOCK, so the diff then also pins that the host value is replaced. Then delete AreaEnvTakesTheAgentSocketFromTheRootsAlone. If other subtests share those roots, give this one its own copy. Unverified: that the merged test still fails once Env drops the roots' socket."
---

The amended board entry under `## Goal` is the measuring stick; the record has no `Added after Discussion` entries.

### [MEDIUM] Claude config directories the entry asks for are not granted
**Location:** `internal/areaengine/ruleset.go#Ruleset`
**Issue:** The entry's Work asks for write "on each Claude config directory and file lym's accounts use".
Commit cf592f2ed and the change description decline it on purpose: sessions inside log in through the area's own config directories (`claudeengine.accountLaunch`), and a write on the host's would reach settings and hooks that host Claude runs.
The reason holds against `docs/area-contract.md`'s own refusal rule, but no record entry licenses the narrowing, so the parent rules on it.

### [MEDIUM] The test probes the lock files but runs no account reservation
**Location:** `internal/areacli/area_test.go:1463`
**Issue:** The entry asks for a test that runs a beam start's account reservation inside the area.
The subtest checks write rights on `ledger.json.lock` and `registry.json.lock` only, and the change description admits it runs no reservation.
A reservation that writes other files in the directory, or that needs reads the area lacks, would pass this test and still fail in a real run.

### [MEDIUM] No test runs `lym s` over an area hub
**Location:** `cmd/lym/areahubrefusal_integration_test.go:73`
**Issue:** `TestShortcuts_FileAndRootListing` calls the predicates directly, and `TestShortcut_Run` drives `mount` with a stub predicate.
No test passes through `checkAreaHub` and `shortcutRunsArgv` with `underAreaHub` set.
That path is the bug this task fixes.

### [LOW] RestrictionToMeasure's doc misses the new directory it creates
**Location:** `internal/areacli/measure.go:31`
**Issue:** `hostGeometryOf` now runs `MkdirAll` on `claude-accounts`.
`RestrictionToMeasure` calls it, but its doc still says it writes nothing beyond the two temp roots.

### [LOW] areacli's package doc omits the shortcut exemption
**Location:** `internal/areacli/doc.go:89`
**Issue:** The doc's list of verbs exempt from the hub refusal no longer covers every invocation that runs over the hub from a host shell.

### [LOW] Narrow env subtest that the broad one can hold
**Location:** `internal/areaengine/env_test.go:92`
**Issue:** The broad subtest already compares the whole environment against a host that carries `SSH_AUTH_SOCK`.
One more root and one more expected entry there cover the new behaviour.

## Rejected

- code-scope's LOW on the search for other state paths (the entry's third grant bullet): the change description records the search and its result, and my reading of the per-user state writers (`githubclient` through `InstallAreaToken`, the hub registry written at `lym area start`, Claude state under `claude-accounts`) found no missed path. With no path named, there is no defect to fix.
- code-correctness's NIT on `newRoot()` being built per argv in `exemptOverAreaHub`: it runs only for shortcut commands, gives the right result, and the rubric does not flag cost without a wrong outcome.

## Focus verdicts

- Claude config directories: the narrowing is not licensed by the record; it is F1, deferred to the parent.
- Other lym state paths: the change description records the search, and I found no missed path; the registry lock the entry names is the Claude registry's, inside the granted `claude-accounts`.
- ssh grants: `agentSocket` gives no socket for an unset, empty or relative `SSH_AUTH_SOCK`, or for one that names no socket, and `Env` then sets none. The only ssh path granted is `known_hosts`, as a single file, and the subtest shows a private key read refused. Not a defect.
- Shortcut host exemption: a shortcut runs only exempt argvs when `underAreaHub` is set. A non-exempt shortcut is refused in the pre-run with the hub refusal and exit status, as before. `lym s` runs `beam start` and then `reed attach`, and beam start brings up the dobby. Correct; the coverage gap is F3.
- Way forward: it names `lym s`, `lym beam start` and `lym reed attach`, which a host shell can run. The exempt list gained no command; only shortcuts whose argvs were already exempt pass. Not a defect.
- geometry.go: the change adds the known-hosts and agent fields, the account directory and its `MkdirAll`, and realigns the struct literal. Every other path's value is unchanged. It is licensed by the entry's grant bullets.
- Tests: F2 and F3; F6 under test economy.
- Commit messages: cf592f2ed's `Root-Cause:` names the missing derived grants and the dropped `SSH_AUTH_SOCK`, which the diff removes. Its claims match the diff.
- Docs and merge danger: `docs/area-contract.md` lists each new derived grant and says none comes from the area file. Neither doc names the tooling as an outside party. `two-way` holds: the diff changes no record format, setting meaning or remote state, and every grant goes away on revert. The blast radius `area` covers the widened grants, and the shortcut change acts only under an area hub.
