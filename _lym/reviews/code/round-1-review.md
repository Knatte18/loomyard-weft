---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: lymnet/peerengine/windowshost.go:161
    summary: "Update-LocalNetwork checks Test-Running once at its start, then reads addresses, looks up and may create a firewall rule and reopens the socket before it calls wsl.exe, so a distribution stopped in between is started unasked"
    fix: "In localNetworkFunctions, keep the check at the start of Update-LocalNetwork and add a second line `if(-not (Test-Running)){return}` directly before the line `$packet=wsl.exe -d {distro} ...`. In lymnet/peerengine/peerengine_test.go, checkHostStartsNoWSLUnasked, change the wanted text of the Update-LocalNetwork check to \"if(-not (Test-Running)){return}\\r\\n$packet=wsl.exe\", so the test pins the check that guards the call. Unverified: that the changed test fails once the new line is removed; check it by removing the line once."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/peerservice/hostnetwork.go#lastExchange
    summary: "When the host script fails before the exchange, as on a taken UDP port 42100 or a failed firewall rule, lym peer list advises only the shortcut, the task or the Windows script, none of which mends it, and does not name the host's log that holds the cause"
    fix: "In lymnet/peerengine/windowshost.go export the constant hostScriptLog as HostScriptLog, with its doc comment and its use in renderHostScript renamed. In lymnet/peerservice/hostnetwork.go, in the last return of lastExchange, append to the text after FeedWayForward(false): \"; the host's scripts write their errors to `%ProgramData%\\\\\" + peerengine.HostScriptLog + \"` on Windows\". The package peerservice already imports peerengine. Leave FeedWayForward itself unchanged."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/peerengine/windowshost.go#localNetworkFunctions
    summary: "A Windows host with no private IPv4 address joins no group and sends nothing, yet the exchange succeeds, so lym peer list shows no cause; Multicast returns errNoLocalNetwork in the same case"
    fix: "In Update-LocalNetwork, directly after `$addresses=@(Get-LocalAddresses)`, add the line `if(-not $addresses.Count){throw 'this host has no private IPv4 address, so it is on no local network'}`. The exchange then goes stale after three minutes and lastExchange says so, and with F2 it names the log that holds this cause. Both callers log the fault once until it changes."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/peerservice/hostnetwork.go#Listen
    summary: "Listen skips an exchange whose time is not after the last one taken, so after the distribution's clock is set back it drops every new exchange without an error until the clock passes the old time"
    fix: "In HostNetwork.Listen replace `if !exchange.At.After(h.taken) {` with `if exchange.At.Equal(h.taken) {`. Both times come from the stored JSON, so one exchange compares equal to itself, and a zero At never gets there because lastExchange returns an error for it. Add no test."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: lymnet/peerengine/windowshost.go:349
    summary: "The settings line of feedInstallCommand lost the space between (New-TimeSpan -Minutes 15) and -AllowStartIfOnBatteries, on a line that no test runs and that registers the task of every send-only machine"
    fix: "In feedInstallCommand write `-ExecutionTimeLimit (New-TimeSpan -Minutes 15) -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries`, with one space after the closing parenthesis. Unverified: whether Windows PowerShell 5.1 reads the line without the space the same way, since no PowerShell is installed here."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: lymnet/peerengine/setuprecord.go:39
    summary: "The doc of SetupRecord.Farm still says the other script only feeds the tailnet status, and the message at the end of feedInstallCommand says the same of the task, though both now also serve the local network"
    fix: "In setuprecord.go change the second line of the comment on Farm to: It is false in a record of the script that sets up the feed task alone, and in the peer setup script's record. In windowshost.go, feedInstallCommand, change the last Write-Host text to: Registered the task {feedtask}, which hands WSL the tailnet status and the machines of the local network each minute while WSL runs."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: lymnet/peerservice/discovery.go:398
    summary: "The comments on FeedWayForward here and in lymnet/peerservice/doc.go:25 say it is for a missing tailnet status, but HostNetwork now also returns it for a host that does not announce or listen, also in a distribution with its own tailscale"
    fix: "In discovery.go change the first comment line to: FeedWayForward returns how the Windows host of a WSL distribution is brought to serve the distribution again. In doc.go change the line to: FeedWayForward words how to get the feed, and the host's part on the local network, back."
  - id: F8
    severity: NIT
    class: consistency
    origin: handler
    location: lymnet/peerservice/hostnetwork.go#HostNetwork
    summary: "The doc comment of HostNetwork explains the type through the function ExchangeWithHost, and a docstring names no other symbol than its own, its signature's and its members'"
    fix: "Replace the second line of the comment on HostNetwork with: It takes what the host last handed over and leaves the packet the host is to announce. Keep the first and third lines."
---

The diff builds what the goal asks for.
A farm's Windows host announces the packet `Discovery.announce` makes, at the SSH port it points at WSL, and the laptop's join by name logs in through that port to the host key the packet names.
A new address is announced within a round or two, and the unchanged `hear` has discovery log in there.
`lym peer list` shows what the host heard, on a farm and on a machine that only sends.
The packet shows what `multicast.go` sends today, and hearing one still links nothing.

No PowerShell is installed here, so the host scripts were judged by reading alone.
No test was run in this review.

### [MEDIUM] A distribution stopped during a round is started again

**Location:** `lymnet/peerengine/windowshost.go:161`

**Issue:** The goal says that nothing starts WSL unasked.
`Update-LocalNetwork` checks `Test-Running` at line 158 and calls `wsl.exe -d` at line 161.
Between them it lists the host's addresses, reads the socket, and on the first call of a run searches the firewall rules and may add one, which can take seconds.
On a machine that only sends, the feed now starts a new run about every ten minutes, so this wider gap recurs.
A distribution that stops within it is started by the call.
The test pins the check at the top of the function, not beside the call it guards.

### [LOW] A failure on the host is reported without its cause

**Location:** `lymnet/peerservice/hostnetwork.go#lastExchange`

**Issue:** `Open-LocalNetwork` throws on a taken port, a failed firewall rule or a failed join at every address, and the exchange then never runs.
After three minutes the operator is told to turn the farm on, run the task or run the script.
The cause stands only in `farm.log`, which the message does not name.

### [LOW] A host on no local network looks as if it announces

**Location:** `lymnet/peerengine/windowshost.go#localNetworkFunctions`

**Issue:** With no private address `Invoke-EachAddress` runs its body zero times and succeeds, for the join and for the send.
The exchange is stored, so `Listen` and `Announce` return no error.
`Multicast` says in the same case that the machine is on no local network.

### [LOW] A clock set back silences what the host heard

**Location:** `lymnet/peerservice/hostnetwork.go#Listen`

**Issue:** `Listen` takes an exchange only when its time is after the last one taken.
After the clock moves back, each new exchange is older than that, so its packets are dropped and `Listen` returns nil.

### [LOW] A lost space in the task's settings line

**Location:** `lymnet/peerengine/windowshost.go:349`

**Issue:** The line reads `(New-TimeSpan -Minutes 15)-AllowStartIfOnBatteries`.
PowerShell most likely still binds the parameter, but this could not be run here.
If it does not, no machine that only sends gets its feed task.

### [NIT] Two texts still describe a script that only feeds the tailnet status

**Location:** `lymnet/peerengine/setuprecord.go:39`

**Issue:** The same phrase was corrected in `windowssetup.go` and left here.
The install message says it too, also on a host with no `tailscale`, where the local network is all the task serves.

### [NIT] The stated purpose of FeedWayForward is too narrow

**Location:** `lymnet/peerservice/discovery.go:398`

**Issue:** `lastExchange` returns this text for the local network.
Its comment and the package doc tie it to the tailnet status alone.

### [NIT] A doc comment explains a type through another symbol

**Location:** `lymnet/peerservice/hostnetwork.go#HostNetwork`

**Issue:** The comment names `ExchangeWithHost` twice, where the repository's comment rules allow no other symbol.

## Rejected

- A failed `Open-LocalNetwork` should not hold back the exchange (part of the correctness lens's F2): an exchange stored then would have `lym peer list` say the machine hears others while it does not. F2 names the log instead.
- Every send failing after a stored exchange (part of the correctness lens's F1): the fault is logged on the host, and reporting it to WSL would need a wider exchange for a rare case.
- A run that hangs now blocks the feed for up to 15 minutes instead of one: ten rounds need a limit well above ten minutes, and `Get-Address` could already hang on `wsl.exe`.
- Announcements lost while the feed task restarts after ten rounds: the gap is about a minute, and a heard machine stays listed for five.
- An exchange overwritten before discovery reads it: the two one-minute loops drift, but machines announce themselves each minute.
- Packets from any machine are stored unchecked: the script bounds their size and number, and `readAnnouncement` checks each one before it is kept.
- An own-user WSL machine is still not found by name: it gets no Windows script, and the docs and the message say to use `--ssh`.
- A machine that only sends is not announced: no SSH port of its host leads to WSL, and the goal's case is the farm machine.
