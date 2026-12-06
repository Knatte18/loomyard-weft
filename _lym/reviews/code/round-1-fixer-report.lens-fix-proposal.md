```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F3, F4, F5, F6) through the fix-proposal lens.

- **F3, LOW.** The new subtest `TheShortcutFromAHostShellIsNotRefusedAsAHostVerb` (`internal/areacli/area_test.go`) runs `lym s` in the running rig and asserts only that the output lacks `"is an area hub"`.
  - With the original defect in place, `checkAreaHub` refuses the shortcut with the hub refusal, whose text carries that phrase (the neighbouring `AHostVerbOverTheRunningAreaRefuses` subtest asserts it). So the assertion does fail for the bug.
  - It also passes if `lym s` fails for any other reason, such as an unknown shortcut or a beam start error, since the exit code is discarded.
  - The proposal's unverified premise was whether the attach step can end without a terminal. That premise stays unverified, because the fixer's gate run skipped TestArea on this kernel (Landlock ABI 3). The subtest has therefore never run.
  - An unbounded `lym s` could leave a beam start or dobby running inside the area for the later subtests. I found nothing in my context that shows this happens.
- **F4, no finding.** The doc line now names the account directory that `hostGeometryOf` creates.
- **F5, no finding.** The added doc sentence matches `exemptOverAreaHub` and `shortcutRunsArgv` in `cmd/lym/main.go`.
- **F6, no finding.** The merged subtest keeps the host `SSH_AUTH_SOCK=/run/ssh` in its input, so the want list now pins that the roots' socket replaces the host's. The only coverage lost is the case of an empty `SSHAgentSocket` with a host socket set. A host socket leaking through the allow-list would still show up as a second `SSH_AUTH_SOCK` entry in the broad comparison. By the rubric this is not a finding.

Throwaway repositories created: none.
Tool calls made: none; my context already held every file the lens needed.
