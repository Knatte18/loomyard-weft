```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fixes for F1–F3 against sibling docs, tests and callers.

Findings whose set I left unchecked: none.

1. LOW. Changed text: the F2 exemption in the `checkHostGit` doc comment, `internal/shuttleengine/tenterreach.go` ("for a worktree root that holds no git checkout ... [not] checked"). The other statements of the refusal still say every hub start is refused while the policy is missing or not approved. Evidence:
   - `internal/shuttleengine/tenter.go:6`, the file header
   - `tenter.go:338`, `RevivalWrap`, added by the F3 fix
   - `tenter.go:659`, `launchWithTenter`, added by the F3 fix
   - `tenter.go:728`, `checkTenterStart`
   - `internal/shuttleengine/doc.go:79`
   - `docs/overview.md:859`
   - `pattern/PATTERN-tent-git-writes.md:132`, a Rule: "A tented launch or revival in a hub is refused while..."

   The exemption appears only in `checkHostGit`'s comment and `_lym/landing/summary.md`. The PATTERN rule and the two comments added by F3 matter most.

2. LOW. Changed text: the F3 fix, which covers `RevivalWrap`'s doc comment but not its twin, the `RevivalWrap` section of the package doc. `internal/shuttleengine/doc.go:173` still lists only "A shuttle config that does not load, or a check start tenter refuses, replays nothing." and leaves out the host git policy refusal. `doc.go:79` mentions revival elsewhere in the same package doc, so nothing there is false.

F1: I found no other text that blames the policy for every `CheckHostGit` failure, and the existing test asserts only "no session starts" from the wrapper.

Throwaway repositories created: none.

Tool calls:
- grep of Go comments for refusal and `RevivalWrap`/`launchWithTenter` wording: my context held only the `shuttleengine` hits for a narrower pattern.
- grep of Go, Markdown and YAML for host-git-policy refusal wording: my context held only a partial list from `docs/` and `pattern/`.
- read of `tenter.go:56-66,178-190` and `doc.go:163-224`: my context did not show those spans.
