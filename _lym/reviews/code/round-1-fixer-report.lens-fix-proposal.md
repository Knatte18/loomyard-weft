```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out as proposed (F1–F6, F9, F10).

One finding:

- **LOW**, `pattern/PATTERN-daemon-wakeups.md`, the status-feed bullet (F3's extension, made necessary by F2): the bullet now says "a round spawns one `wsl.exe` that lists the running distributions", but a round lists them twice when the host has a tailnet address.
  - `Send-Status` calls `Test-Running`, and `Update-DiscoveryPort` calls it again in the same round (`lymnet/peerengine/windowshost.go`, `hostFunctions`).
  - F2's proposal put the port check into the farm's loop, so this now holds for farm rounds as well as task rounds.
  - F3's proposal extended only the last clause and left the "one" in place.

I built no failing case against the other proposals carried out, by reading only; none of the PowerShell was run.

No further tool calls, and no throwaway repositories created.
