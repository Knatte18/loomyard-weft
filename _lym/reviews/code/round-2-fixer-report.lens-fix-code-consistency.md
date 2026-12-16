```yaml
lens: fix-code-consistency
outcome: reported
```

No findings. The agent template's step 6 is about which project a task stays in. It sets no draft/release exception, so it agrees with the change.

Set checked: every file that states or depends on the removed project exception ("other than a done project", "draft offer", `bundled_fixes_project`, "live project"). Searched under `internal/dobbyengine`, `README.md`, `_lym/landing` and the repository's `.go`/`.md` files.
- No remaining text states the dropped exception.
- The other "draft offer" hits are in `internal/dobbyengine/triage.go`, `internal/dobbyengine/doc.go` and `internal/dobbyengine/intake_test.go`. They concern the level-based release-or-draft rule, which the fix keeps.
- `contracts/orchrole/role-triage.md` and `contracts/stencils/autonomy/autonomy-kind-triage.md` still hold the orch's project rule, as the review said to leave them.

Calls:
1. `grep -rniE` across the repository's `.go`/`.md` files for the exception and draft-offer phrases, then a second grep for the same phrases in `internal/dobbyengine`, `README.md` and `_lym/landing`. I ran both in one call to find twins; my context held only the two edited files.
2. `grep -nE` for `bundled_fixes_project`, `done project` and `live project` in the template, `doc.go`, `triage.go`, `intake_test.go` and `README.md`. I ran it to find any other site of the exception.
3. `grep -n -B4 -A4` on `beam-template-triage-agent.md` to read the one hit's context, since the context lacked that file.

I created no throwaway repository.
