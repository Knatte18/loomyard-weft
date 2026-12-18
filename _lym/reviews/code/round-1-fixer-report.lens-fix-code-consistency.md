```yaml
lens: fix-code-consistency
outcome: reported
```

Lens fix-code-consistency: check the change set against the sibling lists, docs and callers it touches.

Findings:

1. **LOW** — F2's set was only partly covered. The fix updated `docs/overview.md:1287` and `:453`. Two sibling lists of the same sandbox-owner writes still omit the task profile the diff now admits:
   - `internal/creelconfig/doc.go:17`: "This hub's run sessions may write their hub-wide config, bar creel.yaml, and create tasks on their boards."
   - `internal/boardengine/doc.go:608`: "the run may write that hub's hub-wide config, bar its `creel.yaml`, and create tasks on its board."

   Evidence: a grep for "create tasks" across `*.md` and `doc.go` returned both lines. `internal/sandboxhub/doc.go` already lists the profile, and the review says so. This is a twin of the overview lists, left as it was.

2. **LOW** — `plugins/ly/skills/board/SKILL.md:155` ("except that it may write the hub-wide config and create tasks of a hub its own hub lists in `creel.sandbox_hubs`") was left as is. The review rejected this one, with reasons that hold. I list it only as seen.

Checked and consistent:
- F3: `Config.SandboxOwnerRun`'s doc no longer names `Board.SandboxOwnerRun`. The package doc at `internal/boardengine/doc.go:440-441` still names both, as the review required.
- F4: `refuseSandboxProfile`'s doc line now says "returns an error naming its cause", which matches the new error branch. `refusal` is still used on the `!permitted` branch.
- F1: the test's expected substring matches `refuseRunSettingsCaller`'s `refusal` text ("no orch of the entry's beam").

Findings whose set I left unchecked: none. F1, F3 and F4 are single-site, and I covered F2 with one grep.

Tool calls:
1. Bash: grep for "create tasks" in docs and `doc.go`, to find sibling lists. My context lacked a repository-wide search.
2. Bash: grep for `SandboxOwnerRun` in non-test Go files, to check callers and doc references. My context lacked the full set of references.

No throwaway repositories created.
