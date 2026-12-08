```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the set searches behind the review's findings.

Unchecked findings: none. F5, F7 and F8 name single sites, not sets.

**LOW**: the F6 sweep, `internal/areacli/configarea.go` `switchValue`.
The refusal text still says, over an area hub, "a host shell sets area.enabled alone, with a single --set enabled=true or --set enabled=false and no other flag".
That is the same claim F6 corrected in three passages. A host shell also writes the grant list over that hub, since `ConfigAreaFromHost` takes the `namesGrants` branch first.
The review named only the doc passages. `cli_test.go` (`TheSwitchAloneIsSetFromAHostShellOverAStoppedAreaHub`) asserts the substring `sets area.enabled alone`, so a rewording has to keep that substring or update the assertion.

No other member found for F1, F3, F4 or F10. The hits under `docs/research` are historical records.

Outside my scope: `internal/areacli/init.go:84` appends the same "run it from a worktree of the hub" after `lymcwd.Resolve`, so it has F9's defect on `lym area init`. The fix did not touch it or make it worse.

Calls made (4 of 6):
- grep for stale "until tenter" and start-refusal texts (F4): my context had only a narrower phrase search.
- grep for "every other form" and switch-only wording (F6): the earlier search matched one phrase.
- grep for literal `lym config area` spellings and creel-directory wording (F10, F1): not searched repo-wide before.
- grep for other "switch alone" passages in docs, patterns and area packages (F6): they use different wording from the earlier search.

I created no throwaway repositories.
