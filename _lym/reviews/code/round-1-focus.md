---
round: 1
focus:
  - "internal/gatecli/farmssh.go, step 7: does the task's principal (current user, LogonType S4U, AtStartup, no one logged on) let `wsl.exe` reach that user's distribution, and let the keeper's `netsh` and firewall calls succeed? Settle what in the change or its evidence supports the claim that the farm comes back after a reboot."
  - "farmKeeperCommand: walk the loop through a boot where WSL or networking is not ready yet, a WSL stop or restart, and `wsl.exe -u root -e sleep infinity` returning or failing. Does each path end with the port pointed at WSL's current address, as docs/gate-farm.md and the decision record say?"
  - "Rerun path, step 7: does stopping the task plus the `Win32_Process` filter on `cmd.exe` and `wsl.exe` leave exactly one keeper, without stopping the setup script itself or processes that are not keepers? Include a failure between the stop and `Start-ScheduledTask`."
  - "internal/gatecli/pair.go messages: for a farm machine last set up by the earlier script (keeper window, no task), are the printed statements about the task keeping the farm reachable true, and does the user learn that the script needs one more run?"
  - "renderFarmSetupScript and the step 7 batch line: do the filled `{point}` and `{keeper}` text survive cmd.exe and PowerShell quoting and length limits, including `%`, double quotes and single quotes inside the single-quoted `-Argument`?"
  - "TestRenderFarmSetupScript: do the new assertions fail when the registration or the proxy step breaks, both in step 6 and inside the encoded keeper command, and does the dropped no-start-at-boot check still leave the removal of earlier logon tasks covered?"
  - "Comments, docs and the commit message against the new behaviour: check the edited prose in farmdoc.go, farmssh.go, lymdirs/dirs.go and docs/gate-farm.md for claims that disagree with the script or with each other, and for any remaining text elsewhere that assumes a keeper window."
---

Seed pass: no round has been judged. The entries come from the decision record and a read of the committed diff.
They are questions to settle, not verdicts.
