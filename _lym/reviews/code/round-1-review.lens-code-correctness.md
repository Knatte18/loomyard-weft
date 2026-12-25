```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff at HEAD `0bcee84f6`. I read the PowerShell as text only, because no PowerShell is installed here.

**Cases run**

PowerShell, `lymnet/peerengine/windowshost.go`:

| Function or branch | Case | Result |
|---|---|---|
| `feedHostScript` loop (66-75) | stopped distribution; a failed step; round 10; a round over 60 s | Correct. The cast applies after `.TotalSeconds`, and the sleep is at least 1 s. |
| `Send-Status` guard | no `tailscale` | Correct. It returns, and `Get-TailnetAddress` gives `''`. |
| `Get-LocalAddresses` | no private address | Returns an empty array. See F1. |
| `Invoke-EachAddress` | no address; one of two fails; all fail | Correct for the last two. An empty list counts as success, see F1. |
| `Read-LocalNetwork` | no socket; no packet; fifth packet of one source; packet over 512 bytes; over 24000 characters | Correct. A null count compares as below 4, and the HashSet is listed as strings. |
| `Read-LocalNetwork` | receive throws | The `finally` reopens the socket and the round is skipped. Acceptable. |
| `Open-LocalNetwork` | second call | Correct. `$lan` is changed through the outer hashtable, and the block sees `$lan` through dynamic scope. |
| `Open-LocalNetwork` | firewall rule, bind or every join fails | See F2. |
| `Send-LocalNetwork` | one address; every send fails | The interface option's byte order is right and the sender is closed. A total failure stays on the host, see F1. |
| `Update-LocalNetwork` | `$heard` with 0, 1 or many entries; nonzero exit; empty answer | Correct. An empty array adds no argument, and a single entry is one argument. |
| `farmFeedMode` | window closed; the exchange throws | Correct. The braces balance, and the fault is logged once. |
| `feedInstallCommand` settings line | `(New-TimeSpan -Minutes 15)-AllowStartIfOnBatteries` | Should bind as a new parameter. See F4. |
| `renderHostScript` | farm; no farm | Correct. The port is `steps.Port` or `0`, and `WriteRootSteps` checks `Port`. |

Go:

| Function or branch | Case | Result |
|---|---|---|
| `runLocalNetworkMode`, `RunMode` | port `x`, port `70000`, no port | Correct: exit 1, exit 1, unknown mode. |
| `ExchangeWithHost` | nothing heard; malformed entry; not joined; no announcement left; expired; port 0; other port | Correct. |
| `parseHostPacket`, `announcedPort` | no comma; bad address; bad base64; packet that is no JSON | Correct. |
| `lastExchange` | no record; stale; own-user; unreadable record | Correct. |
| `Listen` | same exchange twice; newer; empty | Correct. |
| `Listen` | clock set back | Wrong, see F3. |
| `Listen` calling `hear` on the loop's goroutine | a new address of a peer calls `Kick` | Correct. `Kick` never blocks, and `localMu` is not held. |
| `Announce` | write fails; stale; equal port; port 0; other port | Correct as far as the record says. See F1. |
| `Close` | file missing; a racing exchange | Correct. At most one more packet goes out. |
| Three-minute expiry | task gap after round 10, with the next run's first exchange empty | Holds. By my timing, the gap in heard packets stays under the five minutes a machine stays listed. |

**Findings**

- **F1. LOW, design.** `lymnet/peerengine/windowshost.go:128-131`, `157-163`.
  - Summary: a host that announces nothing is reported as announcing. With no private address, `Invoke-EachAddress` runs zero times and succeeds. If every send fails, that happens after the exchange is stored.
  - Effect: `HostNetwork.Listen` and `Announce` return nil, so `lym peer list` names no cause. `multicast.go` returns `errNoLocalNetwork` or the joined send errors in the same cases.
  - Evidence: `windowshost.go:159-163`; `hostnetwork.go`, `lastExchange` and `Announce`; `multicast.go`, `localInterfaces` and `Announce`.

- **F2. LOW, design.** `lymnet/peerengine/windowshost.go:160`.
  - Summary: a failure in `Open-LocalNetwork` (firewall rule, a taken UDP port 42100, or every group join) throws before the `wsl.exe` call.
  - Effect: the packets already read are lost, and the machine is not announced, although sending uses its own socket. After three minutes `lym peer list` says the host has not announced or listened. It advises turning the farm on or running the script, which does not mend a taken port. The real cause is only in `farm.log`.
  - Evidence: `windowshost.go:144-150`, `160-163`; `hostnetwork.go`, `lastExchange`; `discovery.go`, `FeedWayForward`.

- **F3. LOW, design.** `lymnet/peerservice/hostnetwork.go`, `Listen`, `if !exchange.At.After(h.taken)`.
  - Summary: if the distribution's clock is set back, every new exchange looks older than `taken`. `Listen` then drops its packets and returns nil until the clock passes the old time.
  - Effect: machines drop off the list with no cause shown. Comparing with `Equal` still gives each exchange once and avoids this.
  - Evidence: `Listen` and `lastExchange` in that file; a future `At` also passes the `time.Since` check.

- **F4. NIT, consistency.** `lymnet/peerengine/windowshost.go:349`.
  - Summary: the diff dropped the space between `(New-TimeSpan -Minutes 15)` and `-AllowStartIfOnBatteries`. I believe PowerShell still reads it as a parameter, but I could not run it. Restore the space, since no test runs this line.
  - Evidence: `windowshost.go:349` against the removed line in the diff.

**Tool calls**

1. One `Bash` read of `Kick`, `kickChannel`, `loop.stop`, the recheck constants, `records.ReadJSON` and `WriteJSON`, the port checks in `setup.go`, and `Start`'s port default. My context had their callers but not these definitions.

I created no throwaway repository.
