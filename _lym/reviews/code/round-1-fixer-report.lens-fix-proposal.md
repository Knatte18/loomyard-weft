```yaml
lens: fix-proposal
outcome: reported
```

My task was to challenge the review's own proposals that the fix carried out as proposed. I found three problems.

1. **MEDIUM. `internal/restorebytes/stage.go` `readRules` (the F2 proposal): the verb should now refuse inside a tent.**
   - With a non-empty `unreadable` list, `readRules` puts `except` on `/`, so `tenter.ResolvePathGrants` must list `/` and every other directory above a withheld path.
   - `internal/tenting/agentpolicy/grants.yaml` grants `/usr`, `/bin`, `/lib`, `/etc`, `/proc` and the like. My grep found no grant on `/` and no listing grant for it.
   - Inside an agent's tent, listing `/` would therefore be denied, and tenter refuses `except` on a directory it cannot list. The old single rule on `/` needed no listing.
   - The verb always passes the credential directory, so it would fail there. The review's focus verdict said that starting from inside a tent is not a defect.
   - The same applies to `TestRestoreBytes_MeasuresAConfinedRestore` (the verb row and both `--unreadable` rows) when it runs in a tented session.
   - The refusal's way forward, "make the directories above each of them readable", cannot be carried out there.
   - I did not reproduce this inside a tent; it rests on the policy file and tenter's `resolveChildGrants`.

2. **LOW. `docs/benchmarks/cold-restore-bytes.md`, the C# table row and the paragraph above it, and the matching lines in `summary.md` (the F4 proposal): 31 KB is not shown to be the larger cold case.**
   - `docs/tenter-network.md` estimates what 16 tunnels "would send" from tented restores of unstated cache state. It is not a cold restore of `lym-csharp`, or of any project.
   - The table lists it under "Largest restore".
   - The one-node cold run sent 20 511 bytes over 5 tunnels, request heads included. A cold run on 16 tunnels would add handshakes on top of those requests.
   - The proposed 131 072 holds only while the multi-node figure stays at or below 32 768, about 5% above the estimate. The report should say the multi-node cold figure is unmeasured and may be higher than the estimate.

3. **LOW. `internal/restorebytes/doc.go`, "such as lym's credentials" (the F2 proposal's list): the tent routes' token files stay readable.**
   - `docs/tenter-network.md`, Setup step 3, has the operator write GitHub tokens into two files "that no grant reaches".
   - A hub's policy names them, and `restore-bytes` reads no hub's policy, so the restore, which runs project code, can read them.
   - `machinecli/doc.go` is accurate, since it says only the files a start check probes are withheld. Neither doc says these two are readable.

I found no concrete breakage from the proposals for F1, F3, F5 to F9, F11, F13 and F14 as carried out. I created no throwaway repositories.

Extra tool calls:
- Grep of `grants.yaml` and a slice of `docs/tenter-network.md`: my context lacked any grant on `/` and the Setup section's token files.
- Grep for tests that check `tenting.Inside` and for listing grants in `grants.yaml`: my context lacked how tests behave inside a tent. It returned nothing on tests.
