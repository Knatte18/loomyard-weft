```yaml
lens: fix-way-forward
outcome: reported
```

Lens fix-way-forward: checked each way forward, refusal, step and test row the fix introduced. Two findings.

**MEDIUM — the "reboot" way forward frees nothing before the drop-in's root step has run**
- **Changed text:** decision-record.md, D8: "When no port is left free, the refusal names a reboot of the farm machine, or `wsl --shutdown` on the Windows host of a WSL farm, as the step that frees parked ports."
- **Problem:** the same rewritten D8 frees an entry only "once that recorded revision is the drop-in's or later and the current boot differs from both the entry's boot and the root step's". An entry an earlier build wrote is freed "with only the root step's boot to differ from".
- **Why it matters:** on a machine whose root step predates the drop-in, the recorded revision never reaches the drop-in's. A reboot alone leaves every parked port parked, and the refusal sends the operator round a loop.
- **What used to work:** before the fix, this refusal (`lowestFreePort` in `internal/peerengine/record.go:311-316`) named running the peer setup script. D8 no longer names that step for this case.
- **What the refusal needs:** it should name `lym peer start` and the root step it prints first, and the reboot after that root step has run.

**LOW — the D8/D9 criterion needs a boot id seam that D8 does not state**
- **Changed text:** the D8/D9 criterion, "until the boot, read from a boot id file the test gives, differs from the revoke's and from the applied root step's". D8 reads the boot from the fixed path `/proc/sys/kernel/random/boot_id`.
- **Problem:** neither D8 nor D3's list of start data says the boot id path is handed in.
- **Why it matters:** the tier1 row can only be carried out through a seam the record never names. Without one, a test cannot change the boot and so cannot show a port being freed.
- **Fix:** name the boot id path among the plain data the module takes at start, or say the test supplies it.

I created no throwaway repository.

Tool calls:
- I searched `internal/hubforge` for `hubregistry` and looked for a `Register` function in `internal/hubregistry`. My context did not show whether the hub-facts contract test's `hubforge` hub reaches lym's reader. The search found nothing.
- I listed `hubregistry`'s exported functions and the tests that call it, for the same reason. `Open(stateDir)` reads by state directory, and other packages' tests already use it, so that contract test can be carried out.
