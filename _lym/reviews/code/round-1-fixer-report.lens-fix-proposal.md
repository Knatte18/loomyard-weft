```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out, looking for cases where they are wrong or break something.

Findings:

1. **MEDIUM: the TENTER mail is not signed TENTER when an opened session ends by removing its own strand (F7 + F3).**
   - Changed text: `orchcli/linknotifier.go` (`NotifyAsker(location, "", tenterProgram, line)`), reached through `reedcli/remove.go` `repairRemovedLinks`. Also the `_lym/landing/summary.md` phrase "as mail signed TENTER".
   - Path: the opened session's pane line runs `lym reed remove --name <self> --detach`. The detached remover inherits `LYM_STRAND_NAME`, assuming the spawn keeps the environment (I did not read `spawnDetachedRemove`'s env). It removes the strand and then repairs.
   - `postSigned` sees a non-orch strand claim and tries a `NewStrandClient` first. That claim carries no program.
   - By then the strand is no longer listed, so `resolveSender` (`creelengine/identity.go:90-99`) does not refuse it as `ErrStrandClaimOutsidePane`. With `program == ""` it returns `externalFromClaim`.
   - The post therefore succeeds, or fails, as an EXTERNAL sender, and the program fallback never runs. The orch gets the security notice from EXTERNAL instead of TENTER, on the normal end path of an opened session.
   - A sound change is to post as the program directly in the link notifier, for example through `PostAsProgram` to the asker orch, rather than through the strand-claim-first route.

2. **LOW: F9's way forward says to remove a link that is intact.**
   - Changed text: `accountlinks.go` `repairGuardedLinks`, `if now, nowErr := link.standingAt(); nowErr != nil || now != "nothing"`.
   - When `now == ""` (the link is correct), the line reads "remove what stands at <link>, then run ...".
   - This happens when two repairs race: one `CreateFileLink` fails with "file exists" while the other has already restored the link.
   - The fix adds repair sites that can race. `lym reed remove` or the stop verb removes a live run's strand while that run's `Wait` finalizes.

I found no breakage in the proposals behind F1, F2, F4, F5, F8, F10, F11 or F12.

Tool calls (2 of 6):
- grep for `EnableTraverseRunHooks` and `ErrStrandClaimOutsidePane`: my context lacked whether reed's pre-run still runs the root installs (it does, `cmd/lym/main.go:290`) and how creel refuses a strand claim.
- grep and `sed -n` on `creelengine/identity.go` for `externalFromClaim` and `resolveSender`: my context lacked what happens to a claim naming an unlisted strand.

I created no throwaway repositories.
