```yaml
lens: fix-way-forward
outcome: reported
```

Task: check the ways forward this fix introduced (fix-way-forward lens).

- LOW: D2, "a new pairing is a new pasted command, which rewrites the script". Suppose a second hub pairs. Its paste replaces the one `start` script, so the script now carries only that hub's candidates and binary digest. The server keeps every pairing in its pairings file, so connecting is unaffected, but fetching is. When the installed and previous binaries both fail `--probe`, the script fetches only from the last-pasted hub. If that hub is off, the farm cannot start, even while another paired hub is up. The only way out is re-pasting the other hub's command, which overwrites the script again. Evidence: D2's start sequence, "otherwise it fetches the server ... asks the first candidate that answers", against "The server keeps its pairings in its install directory". D11 says the install directory holds one start script; a script per pairing, or a fetch over every kept pairing's candidates, would close this. Under D11 the farm serves loomyard alone today, so it is LOW.
- LOW: D2 tier0 criterion, "gives the shortcut the fixed target, under 260 characters". The target is a constant of 53 characters, measured, so the length check cannot fail. It also pins a limit that D2's Evidence states is unverified. The test that makes progress is the other half of the row: the token travels only in the piped script, and the target holds no pairing field. Evidence: `printf %s 'wsl -d Ubuntu -u root -- bash /var/lib/lym-farm/start' | wc -c` printed 53, and D2's Evidence says "this is unverified".

I checked these and found them reachable: D9's `/mnt/wslg` refusal (D19's `guiApplications=false` is the way forward, and the doc names the cause), D6's "prints a new command", D10's remount reuse (the size constant is fixed), and the D11 masked-path test in non-root mode (a user namespace may mount tmpfs). Also D12's guard settings, D15's rank-0 tickets, and D8's resolved-link criterion.

No further tool calls; my context held every file and fact.
