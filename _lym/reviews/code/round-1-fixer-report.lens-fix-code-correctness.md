```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix-code-correctness lens over the F1, F2, F5 and F8 code changes.

No findings.

What I traced:
- **`farmHubRecords`:** the constants concatenate to `/home/*/.local/state/lym/hubs/hubs.json`, the same string as before. `stateHomeFor` and `stateRootFor` give the same paths on Linux and Windows.
- **`{hubkey}` placeholder:** it is distinct from `{hubs}` in the replacer and is filled from `HubPathKey`. The `TestRenderFarmSetupScript` row checks it is no longer left in the script.
- **Back-off loop:** the sleeps run 5, 10, 20, 40, then 60 (80 is capped). Inside the single-quoted `ArgumentList` string, `$wait`, `*` and `)` stay literal for both the outer PowerShell and `cmd /c`. The loop still ends on exit 0. The new want strings (`$wait=5; do {` and the `Start-Sleep $wait…` clause) match the script text.
- **`readFarm` early returns:** returning `facts` only changes the `Peers` and `PeersCause` the caller sees on error. The other caller, `checkMachine` in `internal/hubview/actions.go`, reads only the error. The template renders peers after the cause block even when `Machines` is empty.
- **New tests:** both new tests passed the gate and were red-checked by the fixer. The `HubPathKey` test fails when the constant is changed, and the `AFarmThatDoesNotReadStillListsThePeers` row fails when the `page.Peers` line is removed. `git status` was clean after both restores.

Tool calls: none; my context already held everything this lens needed.
