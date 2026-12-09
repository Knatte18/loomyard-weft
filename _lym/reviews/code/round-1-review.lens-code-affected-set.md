```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what calls, reads or asserts it, and report what the diff leaves wrong.

**Affected set per change**

- **`CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL` now carries the role's TTL** (`command.go` launch, resume and open lines; constant removed).
  - Callers in `command.go`: covered.
  - `command_test.go` leads, the 1h rows (:94, :949) and `openLines`: covered.
  - `doc.go:327-333`: covered.
  - `template.yaml` `keep_warm_cap` comment: covered.
  - Comments on `subagentPromptCacheTTLEnvKey`, `buildLaunchCmd` and `OpenLaunch`: covered.
  - `docs/overview.md:810-811`: **not covered**. It still says every subagent and fork request runs under a one-hour cache.
  - No reference to the removed `subagentPromptCacheTTL` is left.
- **`subagentPassage` signature and output: TTL parameter added, gate rule appended under 1h.**
  - Caller `claudeengine.go:376`: covered.
  - Manifest `SubagentPassageKey`: unchanged key. The parity test compares by channel and key, so Codex still matches. The rule is about how Claude Code handles a subagent's Bash call, so leaving it out of the Codex passage breaks no parity rule (`pattern/PATTERN-engine-parity.md`, the Bound on text).
  - `doc.go:492-493`: covered.
  - `subagents.go` file header: covered.
  - Assertions in `prepare_test.go`, `settings_test.go` and `subagents_test.go`: covered.
  - `docs/overview.md:804` ("The appended prompt tells the session the explicit `effort` … and the skills"): not wrong. It is incomplete, but it makes no false claim.
- **darn ungated Step 4: subagents now run no gate.**
  - Stencil comment: covered.
  - `darnengine/spec.go:106`: covered.
  - `spec_test.go` constant `ungatedSubagentGate`: covered. It is asserted at :132 and still told apart in the gated row at :162, since the gated stencil's sentence ends at the period.
  - `contracts/stencils/stencils.go:60`, the `DarnFragmentMakeChange` doc comment: **not covered**. It still says "The writer and its subagents run the gate in it."
- **Study status set to acted-on.**
  - Report preamble and `docs/research/README.md` entry: covered. The index outcome opens with no status word, as `PATTERN-research-preamble` requires for `acted-on`.
- **Commit messages and departures:** the range has no `Pattern-Departure:` trailer and none is needed. The directive declares no PATTERN changes, so no declared entry is missing.

**Findings**

1. MEDIUM · consistency · `docs/overview.md:810`
   The overview still says every request outside the main conversation (subagent, fork, helper) "runs under a one-hour prompt cache", and gives the 180-second backgrounding as the reason. After the diff, those requests take the role's own TTL, and a role under one hour keeps gate calls out of its subagents and forks. The diff leaves this doc stale.
   Evidence: `docs/overview.md:810-811`.
   Fix: say the subagent TTL equals the role's main-conversation TTL, and that a role under one hour keeps gate calls out of its subagents and forks.

2. MEDIUM · consistency · `contracts/stencils/stencils.go:60`
   The `DarnFragmentMakeChange` doc comment still says "The writer and its subagents run the gate in it." The stencil it embeds now has the subagents run none.
   Evidence: `contracts/stencils/stencils.go:59-60` and `contracts/stencils/darn/darn-fragment-make-change.md:2,16`.
   Fix: "The writer runs the gate in it, and its subagents run none."

Tool calls:
1. grep across the repository for other docs naming the subagent TTL or one-hour forks. My context held only the diff's own files.
2. grep for other docs saying darn's subagents run the gate. Same reason.
3. Read `docs/overview.md:800-818`, `contracts/stencils/stencils.go:55-70` and `spec_test.go:140-175`, to confirm the stale lines that calls 1 and 2 surfaced.
4. grep of the heddle gate rule and of the uses of `ungatedSubagentGate`, to check that the changed test constant still tells the two darn variants apart.

I created no throwaway repositories.
