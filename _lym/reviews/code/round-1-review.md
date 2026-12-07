---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/pair.go:300
    summary: "The board entry asks a new hub to set up its packages over SSH with no new script; the diff still sends a hub with a lacking package to the setup script, and no commit of the range carries the Pattern-Departure trailer that PATTERN-gate-farm's root-steps rule would justify"
    fix: "Leave the code as it is: PATTERN-gate-farm forbids the board entry's way, since installing an OS package needs root and root steps run only from the farm machine's setup script. Add a new commit on the branch (never an amend; `git commit --allow-empty` is enough) whose message ends with the trailer `Pattern-Departure: PATTERN-gate-farm — installing a lacking OS package needs root, which runs only from the farm machine's setup script, so pair names the lacking packages and asks for that script instead of installing them over SSH`."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:105
    summary: "Step 1 of 'Moving a root-paired farm to the farm user' still says the start fails and the refusal names the script, but pair now takes the refused-key branch, prints the script to run, starts nothing and exits 0"
    fix: "In docs/gate-farm.md, replace the line `Its start fails until the script has run, since the farm machine has no farm user yet, and the refusal names the script.` with `The farm machine has no farm user yet, so it refuses the key: pair names the script to run there and starts nothing.`"
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/pair.go:286
    summary: "A machine.json that does not decode, or a failed lock or script write, refuses with no way forward: the diff dropped the line's own way forward and only the bad-name error carries one"
    fix: "In internal/gatecli/farmmachine.go#writeFarmMachineSetup, wrap every error that reaches the caller with a way forward, except the bad-name error, which already names one. That covers the error `state.UpdateJSON` returns for a read, decode or lock failure, and the error from `fsx.AtomicWriteBytes`. The way forward is `; way forward: remove <record> when it holds no valid record, then run `lym gate farm pair` from each hub paired with that farm machine; otherwise re-run the same command`. Leave the refusal at pair.go:286 as it is."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmmachine.go#writeFarmMachineSetup
    summary: "The shared script authorizes only the latest pairing's public key, so two hubs whose ssh offers different keys at the same host and port each overwrite the script the other was told to run"
    fix: "Record each hub's public key beside its packages in farmMachine, for example as a `keys` map keyed by hub path. Render the script so that step 5 authorizes every distinct recorded key. That means farmSetupScript's step 5 repeats its grep-or-append for each key, and renderFarmSetupScript takes a list of keys. Keep the bound that the script holds public keys alone. Validate each recorded key with sshKeyTypePattern and sshKeyDataPattern as machineSetupPackages validates package names, since the record lives outside every hub."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/pair.go:297
    summary: "On a refused key the farm-start line says the hub's gate calls start the farm once the farm machine answers over SSH, but it did answer: it refused the key, and those starts keep failing until the script runs"
    fix: "In runFarmPair's first switch case, set farmStart by sentinel. For errFarmUnreachable keep the current text. For errFarmKeyRefused use `the farm's server is not started yet: %v; the hub's gate calls start it once the setup script has authorized this machine's key there`."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmmachine.go:218
    summary: "A virtual package name in gate.farm.packages passes debianPackagePattern, but dpkg-query -W never reports it under that name, so pair reports it lacking and asks for the script on every pairing"
    fix: "Extend renderPackagesProbe to print as well, for every installed package, the names it provides. One way is a second `dpkg-query -W -f='${db:Status-Status} ${Provides}\\n'` over all packages, with each line prefixed so lackingPackages can tell it from the per-name lines. lackingPackages then counts a wanted name as held when an installed package provides it, with any version constraint in `(...)` stripped. Add a row to TestLackingPackages for a provided name. Unverified: the exact text of ${Provides} on the farm's Debian release; read `dpkg-query --showformat` output there before fixing the parse."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/pair.go:327
    summary: "farm_trusts_key reports false for a farm machine that did not answer, whose trust of the key is unknown, as for a paired farm machine that is only down"
    fix: "In runFarmPair, set the envelope's farm_trusts_key to true when probeErr is nil and to false when probeErr wraps errFarmKeyRefused. When probeErr wraps errFarmUnreachable, set it to nil, which encodes as null, so a reader can tell unknown from refused."
  - id: F8
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmmachine.go:202
    summary: "Record entries are keyed by hub path and never pruned, so a removed or moved hub's packages stay in every later script"
    fix: "In writeFarmMachineSetup's mutate, before machineSetupPackages runs, delete each entry of machine.Packages other than hubPath whose path os.Stat answers fs.ErrNotExist."
  - id: F9
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/pair.go:282
    summary: "The refusal when the per-user lym state directory cannot be located says set HOME, which does not fix it on Windows, where UserStateDir needs LOCALAPPDATA"
    fix: "Change the way forward at pair.go:282 to `; way forward: set HOME, or on Windows LOCALAPPDATA, to an absolute path, then re-run the same command`."
  - id: F10
    severity: NIT
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The change description says pair skips the start on an unreachable or refusing farm machine, which before ran into the same failure a second time; the old pair ran no probe and met that failure once"
    fix: "In _lym/landing/summary.md, replace `pair skips the start in that case, which before ran into the same failure a second time.` with `pair skips the start in that case, which would only meet the failure the probe just met.`"
---

### [MEDIUM] The departure from the board entry's "packages over SSH" is not recorded

**Location:** `internal/gatecli/pair.go:300`, and the commits of `1183a61e2..HEAD`

**Issue:** The amended board entry asks that a new hub "sets up its own token, listener and packages over SSH, with no new script on the farm host".
The diff sets up the token, listener and start script over SSH, but a lacking package still sends the operator to the setup script.
`PATTERN-gate-farm` keeps every root step in the farm machine's setup script, and the hub logs in as the unprivileged farm user alone.
That forbids installing packages over SSH, and the constraint wins over the board entry, so the code's way is right.
What is missing is the `Pattern-Departure:` trailer that the rubric's "Commit messages and departures" asks for.
Today only the change description explains the choice.

### [MEDIUM] The "Moving a root-paired farm" doc still describes a refused start

**Location:** `docs/gate-farm.md:105`

**Issue:** A root-paired farm machine has no `lymfarm` user, so the probe's login gets `Permission denied (`, which `sshRefusal` now wraps as `errFarmKeyRefused`.
`runFarmPair` takes that branch (`pair.go:291`): it prints "Run <script> on the farm machine", starts nothing and exits 0.
Step 1 still says the start fails and that a refusal names the script.

### [LOW] A bad or unreadable farm machine record is refused with no way forward

**Location:** `internal/gatecli/pair.go:286`

**Issue:** The diff dropped the refusal's own `; way forward: re-run the same command` and relies on the inner error to carry one.
Only `machineSetupPackages`' bad-name error does.
A `machine.json` that does not decode (`state.readJSONUnlocked`'s decode error), a failed lock or a failed script write reaches the operator with no step to take.

### [LOW] The shared script carries one hub's key alone

**Location:** `internal/gatecli/farmmachine.go#writeFarmMachineSetup`

**Issue:** `renderFarmSetupScript(target.port, publicKey, installed)` takes only the calling pairing's key.
Most hubs on one machine resolve the same identity files for one host and port.
When two do not, each pairing rewrites the shared script with its own key.
A script run on the farm machine then authorizes only the last key, and the other hub's probe and background starts keep being refused.
The farm side's `authorized_keys` only grows, so this heals once each hub has had the script run with its own key.
The severity was lowered from the lens's MEDIUM for that reason.

### [LOW] The farm-start line misnames the cause on a refused key

**Location:** `internal/gatecli/pair.go:297`

**Issue:** The unreachable and refused-key cases share one farm-start text: "the hub's gate calls start it once the farm machine answers over SSH".
A farm machine that refuses the key has answered, and `runFarmStart` refuses each background start until the script authorizes the key.

### [LOW] A virtual package is lacking on every pairing

**Location:** `internal/gatecli/farmmachine.go:218`

**Issue:** `debianPackagePattern` admits a virtual package name, and `dpkg-query -W <virtual>` prints nothing, so `lackingPackages` reports it lacking forever.
Arch-qualified and version-suffixed names cannot reach the probe, since the pattern refuses `:` and `=`.
`dpkg-query` takes the `--` separator: a local run printed `git installed` and `tmux installed` and sent the unknown name to stderr.
The shipped language table's system packages (`libunwind8`, `libicu-dev`) are real packages, so only an operator's `gate.farm.packages` entry can be virtual.

### [LOW] farm_trusts_key misreports a farm machine that is down

**Location:** `internal/gatecli/pair.go:327`

**Issue:** `"farm_trusts_key": probeErr == nil` answers false both for a refused key and for a farm machine that did not answer.
For a paired farm machine that is only down, trust is unknown, not refused.
The printed text, which asks for the script after a reboot, is consistent with the docs.

### [NIT] Removed hubs stay in the record

**Location:** `internal/gatecli/farmmachine.go:202`

**Issue:** Entries are keyed by hub path and never pruned, so a deleted or moved hub's packages stay in every later script.
The cost is extra packages on the farm machine.

### [NIT] The state directory refusal names HOME alone

**Location:** `internal/gatecli/pair.go:282`

**Issue:** On Windows, `standalonestate.UserStateDir` fails on an unset or relative `LOCALAPPDATA`, which setting HOME does not fix.

### [NIT] A change description claim the old code does not bear out

**Location:** `_lym/landing/summary.md`

**Issue:** The change description says the skipped start "before ran into the same failure a second time".
The old pair had no probe, so its start met the failure once.

## Rejected

- code-affected-set F2 (the move from a hub's `.lym` to the machine-wide directory, and `PATTERN-lym-files`' list): the old per-hub script is no state any code reads.
  Packages on a farm machine only add, so a hub missing from a fresh record loses nothing already installed and is recorded at its next pairing.
  The background's list of machine-wide directories describes the directories it names, not a closed set.
- code-affected-set F3: a duplicate of code-scope's finding, kept as F1.

## Focus notes

Every focus entry was driven:

- **dpkg-query names:** the probe matches every name the pattern admits except a virtual one (F6).
- **The per-hub inputs of the setup script:** packages, the SSH port, which is in the directory's name, and the public key (F4). Packages are all the probe needs to judge "no setup step" for a hub whose key is trusted.
- **The shared script:** differing keys (F4), removed or moved hubs (F8) and a bad record (F3).
- **The probeErr switch:**
  - unreachable and refused key print the script; F5 covers the refused-key farm-start text and F7 covers `farm_trusts_key`.
  - a changed host key, a probe timeout, missing bash and a non-zero exit are refusals naming the script, as `farmdoc.go` states.
  - missing dpkg reads as every package lacking.
- **Wrapping `errFarmKeyRefused`:** it changes no other caller, since `runFarmStart` tests `errFarmUnreachable` alone. The stale doc is F2.
- **A paired farm machine that is down:** pair asks for the script, which the docs require after a reboot anyway.
- **The integration test:** it writes the per-user state directory only in an isolated place. gatecli's `TestMain` runs `tmuxkit.Main`, whose `setTempEnv` points `XDG_STATE_HOME` at the test's temporary directory. `lymbin.RunWithEnv` appends to the inherited environment, so the test and the started `lym` resolve the same directory.
