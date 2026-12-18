```yaml
lens: way-forward
outcome: reported
```

Way-forward lens: I checked each refusal, stop or recovery step the cards add, and whether the next step it names can succeed from the state the refusal leaves.

**Findings**

1. **MEDIUM** · Card 14 (and Card 13). The RAM-root refusals still name a script the hub no longer writes.
   - Evidence: `lymnet/farmserve/scheduler.go:434` and `lymnet/farmserve/serve.go:467` say "run the farm machine's setup script once more, which mounts the RAM root".
   - After Card 13, `lym gate farm pair` writes no such script. Card 14 searched only for "peer setup script", so it misses both lines, and neither function is a Card 14 target.
   - The next step should be `lym-farm-setup.cmd`, which `lym peer start` writes and prints.

2. **MEDIUM** · Card 14 (and Card 13). The lacking-package refusal names a step that can no longer succeed.
   - Evidence: `lymnet/farmserve/provision.go:321` says "run `lym gate farm pair` on the hub's machine and run the setup script it writes once more on the farm machine".
   - After Card 13, pair writes no script. This line is outside Card 14's search and its targets.

3. **MEDIUM** · Card 4 (and Card 9). The untrusted-release refusal in the login names a rerun that reinstalls the same refusing login.
   - Evidence: `lymnet/peerengine/login.go:78` says "trust … with `lym machine release trust`, then run its peer setup script again".
   - Verbs no longer rewrite the script (Card 4), so the script on disk still holds the nil key. Rerunning it reinstalls the refusing login.
   - Card 9's `LackingRootSteps` checks revision, port and dpkg only, so it never names the script after a trust change.
   - The next step needs `lym peer start` first, and that run must rewrite the script with the trusted key.

4. **LOW** · Card 4. The missing-`lym` refusal names a step that no longer rewrites the script.
   - Evidence: `lymnet/peerengine/setup.go:292-293` keeps "run a lym peer verb from the lym to install, which writes this script again".
   - After Card 4, only `lym peer start` writes the script. Card 4 does not reword this line, and Card 14 excludes peerengine's script text.

5. **MEDIUM** · Card 10. A failed unit step has no stated end or way forward, and lingering comes after the unit calls.
   - Card 10 orders `Keep` (with `systemctl --user daemon-reload` and `enable`) before `KeepLinger`, and says nothing of what `runStart` reports when `systemctl --user` fails.
   - The Windows script's last step runs `wsl.exe -u <user> -e … peer start`, which has no login session. Without lingering, no user manager runs yet, so `systemctl --user` fails to reach its bus.
   - That failure has no next step, and running lingering first would remove it.
   - Card 8's `KeepLinger` covers only a refused `enable-linger`.

6. **MEDIUM** · Cards 10 and 12. A unit start hides the server's start-probe refusal.
   - D11 says peer start starts the own-user server, "which runs its start probes". Today `machinecli` reports the probe's refusal and its way forward, held by the `ARefusalIsReportedAndFailsNothing` row.
   - Through `systemctl --user start`, the call succeeds as soon as the process is spawned. A server that then exits 4 (the probe failure, kept from restarting by `RestartPreventExitStatus`) is reported as "started".
   - No refusal reaches the operator, and no next step is named (for example, reading the unit's journal or the start log).
   - In the same way, a server already running outside the unit (exit 3) reads as started, not "running".

7. **MEDIUM** · Card 10's `wslDistro`. The fallback can return WSL with no distribution name.
   - `wslDistro` falls back to the `WSLInterop` file, which carries no name, and `WSL_DISTRO_NAME` is unset in an sshd login.
   - The Windows script's `wsl.exe -d <distro>`, its `\\wsl.localhost\<distro>\…` command (Card 9) and the exception's printed root step then name an empty distribution. That step cannot run.
   - No refusal or way forward is planned for a WSL machine with no known name.

8. **MEDIUM** · Card 9 (fidelity, noted from this lens). An upgraded machine loses the port its offers already name.
   - D11 says the port comes from `--ssh-port`, "else the one the peer record names".
   - Card 9 falls back only to the new `SSHPort` field. A machine whose earlier `offer --ssh` stored its port in `Record.SSH` (for example 2200) gets 22 or 2222.
   - Its root steps then move sshd off the port its peers' `gate.farm.ssh` names, and the peers' logins fail, with nothing naming the cause.

9. **LOW** · Card 4. The Windows script may record success after a failed step.
   - It writes its setup record "then … writes the Windows setup record" in sequence, and the batch script's `set failed=` pattern keeps going after a failure.
   - A run that ended "Setup failed" would still record `WindowsSetupRevision`. `LackingRootSteps` (Card 9) would then stop naming the script that still needs to run.

10. **LOW** · Card 4. The logon task leaves no trace when it fails.
    - Card 13 drops `farmKeeperLog`, and Card 4 gives the logon task (port proxy, the tailnet read's ten-minute retry) no error log.
    - So the D10 failure "the farm unreachable that boot" leaves nothing for the operator to read before rerunning `lym-farm-setup.cmd`.

11. **LOW** · Card 3. The keys mode's unreadable or malformed policy refusal names only the file.
    - It gives no next step. `lym peer start`, through `SyncPolicy`, would rewrite the file and would succeed from that state.

12. **LOW** · Card 7. A failed sync in the peer service is logged once per episode to its log, with no way forward named.

13. **LOW** · Cards 10 and 12. "Next `lym machine start` once that server ended" names no way for the operator to end the server that runs outside the unit.

14. **LOW** · Card 1. The parked-port refusal names "a reboot", which frees nothing while the boot id cannot be read.
    - `parkFreed` needs the current boot known. On a farm with an empty or unreadable `BootIDFile`, no reboot frees a port, and the refusal names nothing for that case.

15. **LOW** · Card 13 or 14 (noted). Two comments still describe the old flow.
    - `internal/gatecli/farmssh.go:98`, the doc of `errFarmKeyRefused`, says "until its peer setup script has authorized the key". After D8 an approval authorizes the key, and neither card lists this line.
    - `internal/gatecli/pair.go:297`, the `startsOnce` wording "the peer setup script has authorized this machine's key there", is in `runFarmPair`. Card 13 targets that function, but its Intent does not reword this line.

**Tool calls**
1. A grep of production Go for "setup script", "setup-applied" and "run a lym peer verb". My context held only Card 14's claim that its search was complete, not the hits outside `peer setup script` or the line numbers.
