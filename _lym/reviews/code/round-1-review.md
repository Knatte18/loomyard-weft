---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:621
    summary: "The section \"Settings the Windows script leaves alone\" still says the script changes a `memory` below its target, which this diff stopped"
    fix: "In docs/gate-farm.md, rewrite lines 621-624 to say that the Windows script adds a missing setting and never changes one that is present, and that beside a `memory` that is smaller than its target, or that it cannot read (such as one with a `G` unit, a decimal or plain bytes), it prints the target RAM root size below names. Keep line 625. Rewrite line 638 to say that a `memory` that is set stays the operator's own, larger or smaller than the target, and that the RAM root follows it and never goes below its least size. Leave the rest of the section as it is."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/peercli/join.go:105
    summary: "An awaiting join whose --farm-for or --trust-orch names an unlinked machine records nothing, not even --send, --slots or --farm-for all, and asks for the same join again, which the goal rules out without exception"
    fix: "Choose one of two. (a) Accept the gap: leave the code in place and explain the difference from the goal with a `Pattern-Departure:` trailer naming PATTERN-peer-join on a new commit of the range (no amend). That entry's rule that no exchange widens a machine's role, which stood before this diff, forbids recording a bare name for a later connection to fill. (b) Narrow the gap: in the `if awaiting` branch after `namedFound` fails in `runJoin`, record on the one yes every part of the request that needs no unlinked name, leave each list that names an unlinked machine out of the change, and have the question and `next` name the left-out list and the one join that adds it once the script has run. `peerengine.JoinRequest` allows this, since a nil part stays as the record holds it. Then update the case `--trust-orch septim` in the WSL row of `TestPeerJoin`, docs/gate-farm.md:203-204, internal/peercli/doc.go:108 and the bullet at pattern/PATTERN-peer-join.md:95-96 to match. Under (b) the named list still needs a second join, so the trailer of (a) is needed there too."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-peer-join.md:101
    summary: "The bullet \"Before its question a join asks the machines of the tailnet who they are\" now has an exception in the code that the rule document does not state"
    fix: "In pattern/PATTERN-peer-join.md, extend the bullet at line 101 with one sentence saying that a join on a WSL machine whose Windows script has not run yet asks no one, since that machine reads no tailnet status, and so pins only a release key that a machine it links over SSH names."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/peercli/list.go:72
    summary: "On a machine that joined before its Windows script ran, `lym peer list` first tells the operator to run the scheduled task `lym tailnet feed`, which that script has yet to register"
    fix: "In `runList` in internal/peercli/list.go, inside the `tailnet.ReadFeed` error branch, read `peerengine.ReadSetupRecords(dirs)` when `record.Mode` is not `peerengine.ModeOwnUser`. When it reads and `FeedsStatus()` is false, set `status_feed` to the feed's error followed by \"; \" and the package's constant `startWayForward`, which has `lym peer start` write the script and print its command. In every other case, a setup record that does not read included, keep `peerservice.FeedWayForward` as now."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: cmd/lym/farmwatch.go:41
    summary: "In a WSL session that sets no WSL_DISTRO_NAME, such as an sshd login, `lym farm watch` says that no setup step is missing while the Windows script has not run"
    fix: "In `farmWatchCommand` in cmd/lym/farmwatch.go, read the distribution name once before `pane.Run`. When it is empty and `peerservice.InWSL()` (exported by github.com/Knatte18/lymnet/peerservice) is true, use the placeholder `<distro>` in its place, and pass the result to `peerengine.MissingFarmStep`. `LackingRootSteps` then checks the Windows script, and `windowsHostPath` prints its path as `\\\\wsl.localhost\\<distro>\\...`, the form docs/gate-farm.md uses. An own-user machine is still skipped inside `LackingRootSteps`. Unverified: that no import rule of cmd/lym refuses `lymnet/peerservice` in this file."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmserve/peerruns.go:188
    summary: "\"No setup step is missing: the peer service starts the farm\" also shows when the farm stays down for a failed release, or for an own-user need such as a missing subuid entry, which `MissingFarmStep` does not check"
    fix: "In `WatchLines` in lymnet/farmserve/peerruns.go, reword the default line so that it claims only what was checked and names where a cause stands, for example: \"The join and the setup scripts are in place. Run `lym peer start`, which has the peer service start the farm; when the farm stays down, `lym peer list` and the farm server's start.log name the cause.\" `lym peer start` lifts a failed release's record, and `lym peer list` reports that record as `farm_release_failed`. No test asserts the present line."
  - id: F7
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/peercli/join.go:624
    summary: "An awaiting join on a machine that trusts no release key pins none, and its result does not say that this step is left"
    fix: "In the `if awaiting` branch of `finishJoin` in internal/peercli/join.go, call `lymrelease.Trusted(dirs.Release)`, which the file already uses. When it reports no trusted key, append to `fields[\"next\"]` that this machine trusts no release key yet and that `lym machine release trust <machine> <public-key>` pins one. Return a read error the way the other failures of `finishJoin` are returned, saying that the join is recorded. Pin nothing there: PATTERN-peer-join allows a pin only on the yes of a join that shows the key, or by that verb."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/peercli/cli.go:323
    summary: "The help of `lym peer join` says that every join asks the tailnet first and that every WSL join waits for scripts, and the help of `lym peer start` says that a WSL machine with no mode starts nothing"
    fix: "In internal/peercli/cli.go, in the `Long` text of `join`: replace \"In WSL the role takes effect once the printed setup scripts have run.\" with text limited to a WSL distribution whose Windows script has not run yet. Say there that such a join asks no machine who it is, records the role, and starts nothing until the printed scripts have run, and that a list naming a machine not linked yet is recorded by the same join after the script. In the `Long` text of `start`, line 218-221: say that a WSL distribution with neither a farm user nor a recorded mode records no mode and names the Windows script while that is missing, and drop \"and starts nothing\", since `readyMachine` starts the peer service there once the machine has joined."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: docs/gate-farm.md:601
    summary: "The steps for moving a machine an earlier build linked, the case the board entry reports, leave out the Windows script and say that the join always restarts a running peer service"
    fix: "In docs/gate-farm.md, section \"Moving machines an earlier build linked\": in step 2, limit the restart sentences at lines 602-603 to a machine whose join names no Windows script, and say that a WSL machine whose Windows script lags restarts nothing at the join. In step 3, say that a WSL farm first runs the Windows script the join prints, which ends with `lym peer start`, and then the peer setup script."
  - id: F10
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: cmd/lym/farmwatch.go:24
    summary: "The comments that describe `lym farm watch` name only the server's status record, though the view now also reads the peer and setup records to name a missing step"
    fix: "In cmd/lym/farmwatch.go, extend the comment of `farmWatchCommand` to say that while the farm does not run the view also names the setup step this machine lacks, and add the same to the file header. In lymnet/farmserve/modes.go, add that sentence to the `lym farm watch` paragraph at lines 197-202."
---

The diff does what the goal asks for the reported case.
One `lym peer join --farm-for all` records the role on its yes, the Windows script then starts the peer service, the farm window names the missing step, and a `memory` the operator set stays.
No finding is BLOCKING.

I ran tier0 on `./internal/peercli` and `./cmd/lym` (614 passed, 20 skipped) and on `./lymnet/peerengine` and `./lymnet/farmserve` (461 passed, 25 skipped), with no failure.
The PowerShell and batch lines were judged by reading alone, since this machine has no PowerShell.

### [MEDIUM] The Windows script section still describes the memory raise

**Location:** docs/gate-farm.md:621

**Issue:** The section says the script "never changes one that is present, bar a `memory` below its target".
Line 638 says that `memory` is the operator's own "above that target".
The script at `lymnet/peerengine/windowssetup.go:164` now keeps every `memory` line that is present, and lines 57 and 918 of the same document say so.
This is the behaviour the board entry asked to change.

### [MEDIUM] A join that names an unlinked machine still needs a second join

**Location:** internal/peercli/join.go:105

**Issue:** When `namedFound` fails on an awaiting machine, `runJoinNamingUnread` writes the script, records nothing and asks for the same join after it.
The goal says that no second join is asked for, and it names no exception.
Leaving the bare name out is sound: the rule that no exchange widens a role stood before this diff.
The rest of the request is lost with it, so `--send --trust-orch septim` records no `--send` and asks no question.
The reason stands in the change description, in the docs and in a pattern line this diff adds, and no commit carries a `Pattern-Departure:` trailer.

### [MEDIUM] The rule document states no exception to asking the tailnet

**Location:** pattern/PATTERN-peer-join.md:101

**Issue:** `runJoin` skips `askRound` on an awaiting machine and still asks its question.
The bullet says a join asks the tailnet's machines before its question.
Before the diff such a join asked no question, so the bullet held.
The rule itself, that only the operator's join at a terminal opts a machine in, is kept, so the text is what has to change.

### [LOW] The peer list points at a scheduled task that does not exist yet

**Location:** internal/peercli/list.go:72

**Issue:** A machine can now be joined while its Windows script has never run.
`runList` then finds no feed and prints `FeedWayForward`, whose first step is `schtasks /run /tn "lym tailnet feed"`.
The script registers that task, so the command fails on a new machine.
The second half of the text and `root_steps` do name the script.

### [LOW] The farm view misses the Windows script without a distribution name

**Location:** cmd/lym/farmwatch.go:41

**Issue:** The view passes `WSL_DISTRO_NAME` as it is, and `LackingRootSteps` reads an empty name as a machine outside WSL.
With the farm role recorded, no farm user and no mode, it returns no step, and the view says that none is missing.
The farm window is not affected, since `wsl.exe -d` sets the name.

### [LOW] The line for no missing step claims more than was checked

**Location:** lymnet/farmserve/peerruns.go:188

**Issue:** `decideServerStep` leaves the farm down after a release whose server failed to start, and an own-user machine can lack subordinate ids or user namespaces.
`MissingFarmStep` checks neither.
The view then says that no setup step is missing and that the peer service starts the farm.

### [LOW] The result of an awaiting join leaves out the release key

**Location:** internal/peercli/join.go:624

**Issue:** An awaiting join asks no machine, so on a machine that trusts no key it pins none unless an SSH join shows one.
The question says so, and `docs/gate-farm.md` matches the code.
The `next` text, which the operator follows afterwards, names the scripts alone.
Before the diff, the second join asked the tailnet and could pin the key.

### [LOW] The help texts of join and start are too broad

**Location:** internal/peercli/cli.go:323

**Issue:** The help of `join` says every join asks the tailnet's machines first, and that in WSL the role takes effect once the scripts have run.
The first is false on an awaiting machine.
The second is false in WSL on an own-user machine, on one with its own `tailscale`, and on one whose scripts have run.
The help of `start` says that a WSL distribution with no mode starts nothing.
That was already wrong for a joined machine, and the feed script's new last step now relies on such a start.

### [LOW] The steps for moving an earlier machine miss the Windows script

**Location:** docs/gate-farm.md:601

**Issue:** Step 2 says that the join restarts a running peer service through its unit, and step 3 names only the peer setup script.
On a WSL farm whose Windows script lags, the join now restarts nothing, and the Windows script comes first.
This is the move the board entry describes.

### [NIT] The comments on the farm view leave out the missing step

**Location:** cmd/lym/farmwatch.go:24

**Issue:** The comments say the view draws the farm server's status record.
While the farm does not run, it also reads the peer record and the setup records.

## Focus questions with no finding

- **Role shapes.** `--send`, `--farm-for all`, `--trust-orch none`, a rejoin and the SSH path all reach a started service with no second join, apart from F2.
  `Start` picks the script from the recorded role, so `scriptsOnly` alone writes the right one.
- **Errors of `namedFound` while awaiting.** With no machine asked, only the "neither linked nor found" case can occur, in `planSSHJoin` too.
  No other refusal is swallowed.
- **A service that already runs.** It watches the peer record and reads the role live, so it takes the new role without a restart.
- **Memory cases.** Unset, below, at and above the target, bytes, a trailing comment and an empty value all behave as the goal asks, and the quoting holds.
- **`WindowsSetupRevision`.** Its comment says when it may rise, not that it must.
  A machine that awaits its script is below revision 4 and gets the new script.
- **The feed script's last step.** In a distribution that has not joined it refuses and names the join.
  After a failed step it still starts the service, and the output names the script as lacking.
- **Tests and `Root-Cause:`.** The rewritten test keeps the checks on an old revision and on no start, and drops the one on no question because the join now asks.
  Each of the three causes named in the commit matches a hunk.

## Rejected

- A `memory` line outside `[wsl2]` counts as the operator's setting (code-correctness, LOW): WSL has no `memory` key in another section, and the script's check for its other keys ignores sections in the same way.
- A peer service started by hand between the join and the script keeps telling peers that it serves in no mode (code-correctness, LOW): it needs a step nobody asks for, affects only a displayed word, and happens the same way without this diff when a sender later takes the farm role.
- The missing step also shows in plain `lym farm watch` (code-scope, NIT): it is the same view, `docs/gate-farm.md` says so, and an operator who opens it is asking why the farm does not run.
