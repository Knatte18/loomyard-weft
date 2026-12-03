```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals (F1, F2, F3) that the fixer carried out.

no findings

I built no concrete breakage for any of the three:

- **F1** (`internal/shuttleengine/spec.go` `Interactive` doc): the replacement sentence agrees with the unconditional `installed` func on the Agent deny and with the retired `deny_agent_tool` key. The grep for "toggleable" shown in context found no twin in `.go`, `.md` or `.yaml` that still calls the Agent deny toggleable.
- **F2** (fold into `TestStandingDenies_RenderedCommandsGrepThePayload`): the folded rows run the `claudeDenies()` command rather than the one read back from `buildSettings`. `buildSettings` copies `deny.command` as it stands, and `TestBuildSettings_AgentWorktreeGuardAndForkGuard` still pins exactly one `Agent` entry carrying the steer. The old test's exactly-one assertion therefore survives. The fixer's red check showed the `AgentWorktreeIsolation` row failing with the pattern broken. Neither old test name is referenced in any tracked file outside `docs/research`.
- **F3** (`**Blast radius:** hub`): `contracts/specs/loom-final-summary-spec.md:42` asks for one word naming what breaks, "such as a module, a role or `board`". `hub` satisfies that, and the fixer ran `lym loom validate-description`, which returned ok.

Tool calls:

1. A grep for "blast radius" over `contracts` and `internal`, to find the rule for that line; my context lacked the definition. The output was truncated to a preview.
2. A `git grep` for the old test names plus a `sed -n` print of the spec lines. The grep covered the whole tree, which my context's `.go`/`.md`/`.yaml` grep did not; the output was swamped by `docs/research` data and truncated.
3. The same name search excluding `docs/research`, plus a `git grep` of the blast radius rule, because call 2's output was unreadable.

I created no throwaway repositories.
