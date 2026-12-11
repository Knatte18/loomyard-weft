```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I challenged the proposals the fixer carried out as written (F1, F2, F3, F6, F7, F8, F9, F10).

**[MEDIUM] F7: a token file that is a link now stays at the old place, and the refusal gives it a way forward that cannot clear it.**
- Changed text: `internal/githubclient/credentialdir.go#migrateTokenFile`. The new `!oldInfo.Mode().IsRegular()` branch returns an error, and the file stays where it is.
- The case: put `~/.config/lym/credentials.json` there as a link to a readable file, and start a session under a policy that grants `~/.config` for reading.
  - Every resolve fails the move with `ErrCredentialMigration`. `OldPlaceTokenFiles` lists the link, and the probe opens it through the link.
  - `tentCredentials.refusal` (`internal/shuttleengine/tentcredentials.go`) puts the path in the `oldPlace` group. That group's only way forward is "deploy the current lym to every hub of the machine and start again".
  - The current lym is exactly what refuses to move it, so the refusal repeats on every launch.
- The right way forward is the text of the migration error: "replace it with the file it stands for". That text only reaches the log, through `logger.Warn` in `resolveTentCredentials`, never the refusal.
- This is the same mismatch F8 named for EXDEV. The proposal brings it back for links.
- Evidence: `migrateTokenFile`'s new error string, `refusal`'s `oldPlace` branch, and `TestCredentialDir_LinkedOldPlaceTokens`, which pins the link staying listed among the old-place files.

**Not a finding: F2's unverified fact.** I found no policy anywhere in the repository that grants `~/.local/state/lym` for reading. Only `docs/slack-app.md` names that path. So the review's open question is still unsettled either way: a policy that grants the whole state directory would now have every launch refused.

The other proposals held up:
- **F1:** mapping walked paths back under the link is correct, the `/` target included.
- **F3:** git falls through to no other helper, because the area resets the helper list.
- **F6:** the probe and the refusal match on the same absolute paths.
- **F8:** the copy keeps the file owner-only. A leftover temp file sits inside the probed directory, so the probe still covers it.
- **F9, F10:** the description text is right, and the validator accepts it.

No throwaway repository was created.

Tool calls:
1. grep of docs, internal and pattern for a policy that grants the state directory. My context held no tent policy text to test F2's unverified fact against.
