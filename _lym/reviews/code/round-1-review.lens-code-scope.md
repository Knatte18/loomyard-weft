```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each hunk of the diff to the Goal points of the board entry.

**Decisions** (Goal points of the board entry; the record has no `Added after Discussion` entries):
- G1: set `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL` on the launch, resume and open lines to the role's resolved main TTL, instead of the constant `subagentPromptCacheTTL`.
- G2: roles on one hour (`webster`, `orch`) keep one-hour forks.
- G3: keep the gate call out of the forks of the five-minute roles that ran gates: `weaver`, `code-burler-review`, `code-burler-fix` and `darn`'s subagents. Move a main conversation to one hour only where its forks must run gates.
- G4: check `claude.keep_warm_cap` against each role's lifetime.
- G5: change the docs the report lists: the comments on `subagentPromptCacheTTLEnvKey` and `subagentPromptCacheTTL`, the passage in `doc.go` and the `keep_warm_cap` comment in `template.yaml`.
- G6: set the study's preamble and index entry to `acted-on`.

**Changes → decision**
- C1, `command.go`: `buildLaunchCmd`, `buildResumeCmd` and `OpenLaunch` set the subagent TTL to `promptCacheTTL`. The constant `subagentPromptCacheTTL` is removed (`command.go` diff lines 27–34, 70, 90, 99). → G1, and G2 through the same value.
  - Forced by C1:
    - `oneHourPromptCacheTTL` and its use in `validPromptCacheTTLs`, because C2 needs it.
    - The `command_test.go` env leads and the `openLines`/`TestOpenLaunch` docs.
- C2, `subagents.go`: `subagentGateRule`, and `subagentPassage` gaining a TTL argument and emitting the rule unless the TTL is `1h`. → G3, with G2 for the one-hour exemption.
  - It covers `weaver`, `code-burler-review` and `code-burler-fix` generically through the appended system-prompt passage, not by role name.
  - Forced by C2:
    - The `claudeengine.go:376` caller.
    - The file header of `subagents.go`.
    - The `prepare_test.go`, `settings_test.go` and `subagents_test.go` expectations.
    - The `doc.go` append-system-prompt passage (diff lines 176–178).
- C3, `darn-fragment-make-change.md`: subagents run no `lym gate test`. → G3 (darn's subagents).
  - Forced by C3: the `spec.go` `DarnTable` comment and the pinned sentence in `spec_test.go`.
- C4, docs:
  - The new comment on `subagentPromptCacheTTLEnvKey` → G5.
  - The removed `subagentPromptCacheTTL` comment → G5, removed with its constant.
  - The `doc.go` passage on the variable (diff lines 157–168) → G5.
  - The `template.yaml` `keep_warm_cap` comment → G5 and G4.
  - The `buildLaunchCmd` and `OpenLaunch` comments → forced by C1.
- C5, `report.md` preamble and the README index outcome → G6.

**Decision → changes**
- G1: C1.
- G2: C1 and C2 (the `promptCacheTTL == oneHourPromptCacheTTL` branch, `subagents.go:59`).
- G3: C2 and C3.
- G4: no code change.
  - `ValidateKeepWarm` (`command.go` ~218–268) already checks each role's cap against its own lifetime through `checkKeepWarmCap`'s `capWait &gt;= lifetime` case.
  - The template's 250s sits under the 5m default.
  - The check's result is the `template.yaml` comment change and the summary's design decision. A check with no needed change is a valid outcome.
- G5: C4.
- G6: C5.

**Findings**

None. Every hunk traces to a Goal point or is forced by a traced change, and every Goal point has a change that builds it.

One note, not a finding: C2 applies the gate rule to every role under one hour, such as `driver`, not only the four the entry names. That is the generic form of G3. G1 removes the 180-second exemption from every such role's forks, so the wider reach is forced by G1, not unrequested scope.

Tool calls: none. I created no throwaway repositories.
