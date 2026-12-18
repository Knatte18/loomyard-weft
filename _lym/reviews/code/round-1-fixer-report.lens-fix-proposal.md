```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals the fix carried out. I ran nothing on Windows or in WSL.

1. **MEDIUM. F4, the `try{…2>$null…}catch{$tail=''}` line in `farmLogonCommand` (`lymnet/peerengine/windowssetup.go`).**
   - **Case:** under PowerShell 5.1 with `Stop`, any stderr line from `tailscale` throws, as the finding itself states, even when the address also goes to stdout. A persistent warning such as a client/daemon version mismatch would then throw on every try. `$tail` stays empty, and after ten minutes the step fails with "gave no IPv4 address", although `tailscale` returns one.
   - **Suggested change:** set the preference for the read alone, for example `$tail=([string](& {$ErrorActionPreference='Continue'; tailscale ip -4 2>$null})) -split …`. A warning is then discarded and a failed read yields an empty value.
   - **Evidence:** the finding's premise ("throws on any stderr line") and the changed line. The 5.1 behaviour was not run.

2. **LOW. F16, the new step 3 and the closing sentence of "Moving a root-paired farm to the farm user" (`docs/gate-farm.md`).**
   - **Case:** step 3 says only to approve the two machines, and then "Repeat steps 1 and 4 from every other hub". An approval takes no hub without `--hubs`, so the farm server refuses the runs of a hub whose origin step 3 did not list.
   - **Suggested change:** say that the farm machine's `lym peer approve` lists every hub's origin with `--hubs`.
   - **Evidence:** the same page's Peers section: "`--hubs` lists the origin repositories of the hubs whose runs this machine takes, none without it".

No other finding: I built no concrete breaking case for the remaining proposals.

Tool calls:
- One `grep` of `modesownuser.go` and `restart_linux.go`, to check that the server's command line keeps `farm serve -own-user` for F12 (it does). My context did not show how those files pass the arguments on.

No throwaway repository was created.
