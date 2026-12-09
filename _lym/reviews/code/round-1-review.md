---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/command.go#writeOpenFiles
    summary: An opened session on a role under one hour now gives its forks a five-minute cache, but its appended prompt carries no gate rule, so a fork's gate call there is backgrounded after 180 seconds with nothing telling the session to keep it out of forks; doc.go claims every shorter-TTL session is told.
    fix: "In command.go, give writeOpenFiles a promptCacheTTL parameter, passed from OpenLaunch's resolved promptCacheTTL, and have it write appendPromptText(\"\", []string{subagentGateRule}) when promptCacheTTL != oneHourPromptCacheTTL, else appendPromptText(\"\", nil) as now. The branch of OpenLaunch where creelFlagDirForHook is empty writes no appended prompt at all; either write the same file there and pass its path to buildOpenCmd, or narrow the new doc.go sentence (\"A session on a shorter TTL is therefore told in its subagent passage ...\") to the run launches Prepare makes and say an opened session gets no such passage. Extend TestOpenLaunch's existing 5m and 1h rows to assert the gate rule's presence and absence in the open session's append-system-prompt file, as one assertion in that table, not a new test."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:810
    summary: The overview still says every request outside the main conversation runs under a one-hour prompt cache because Claude Code backgrounds a 5-minute subagent's Bash call after 180 seconds; after the diff those requests take the role's own TTL.
    fix: "Replace docs/overview.md lines 810-811 with: the subagent, fork and helper requests take the same prompt-cache TTL as the role's main conversation, so a fork reads its parent's cache; since Claude Code backgrounds a subagent's foreground Bash call after 180 seconds unless its cache is one hour, a role under one hour is told in its appended prompt to keep gate calls out of its subagents and forks."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/stencils.go:60
    summary: "The DarnFragmentMakeChange doc comment still says \"The writer and its subagents run the gate in it.\", which the changed stencil now contradicts: its subagents run no gate."
    fix: "Change contracts/stencils/stencils.go line 60 to: // The writer runs the gate in it, and its subagents run none."
---

### [MEDIUM] Opened sessions under one hour lose the fork exemption with no gate rule

**Location:** `internal/shuttleengine/claudeengine/command.go#writeOpenFiles`

**Issue:** `OpenLaunch` now exports the role's resolved TTL as `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL` (`command.go:551-552`), so an opened session on any role not mapped to `1h` gives its forks a five-minute cache.
Its appended prompt is written by `writeOpenFiles` as `appendPromptText("", nil)` (`command.go:594`), and when `creelFlagDirForHook` is empty no appended prompt is written at all (`command.go:526-531`).
Only `Prepare` calls `subagentPassage` (`claudeengine.go:376`), so an opened session never receives `subagentGateRule`.
Before the diff its forks ran at one hour and kept the foreground exemption; now a fork's `lym gate test` in such a session returns early after 180 seconds and nothing warns the session.
The new `doc.go` sentence "A session on a shorter TTL is therefore told in its subagent passage to keep gate calls out of its subagents and forks" is false for this path.
The open's role is any strand role the operator gives (`internal/shuttlecli/open.go:89`), which takes `claude.prompt_cache_ttl`, `5m`, unless mapped.

### [MEDIUM] docs/overview.md still describes one-hour subagent caches

**Location:** `docs/overview.md:810`

**Issue:** Lines 810-811 say "Every request outside the main conversation, a subagent's, a fork's or a helper's, runs under a one-hour prompt cache" and give the 180-second backgrounding as the reason.
The diff makes those requests take the role's own TTL, so the overview, which the darn Step 4 list names as a doc to update with the change, is now wrong.

### [MEDIUM] DarnFragmentMakeChange doc comment says subagents run the gate

**Location:** `contracts/stencils/stencils.go:60`

**Issue:** The comment reads "The writer and its subagents run the gate in it."
The embedded stencil `contracts/stencils/darn/darn-fragment-make-change.md` now tells the writer to brief each subagent to run no `lym gate test`, and its own header comment says so.

## Rejected

- Codex's subagent passage lacks the gate rule (engine parity): the rule concerns Claude Code's 180-second backgrounding, which Codex lacks, and `PATTERN-engine-parity` compares the passage by channel and key, not text; not a defect.
- The gate rule reaches every role under one hour, such as `driver`, not only the four the entry names: the subagent TTL change removes the exemption from every such role's forks, so the wider reach is forced by the requested change.
- `claude.keep_warm_cap` received no code change: `ValidateKeepWarm` already checks each role's cap against that role's own lifetime, and the template's 250s sits below the five-minute default; the template comment now matches.
- The changed `ungatedSubagentGate` constant in `internal/darnengine/spec_test.go` asserts stencil prose: the assertion existed at the review base and was reworded with the stencil, not added.
- The change description quotes $678 a week and $914 a week: these cite the study's measurement of the defect and of the rejected alternative, not a claim that the diff's result improves on a measured figure; no commit message of the range makes such a claim.
- Merge danger `two-way` with blast radius `shuttle`: the diff changes no record or board format, no config meaning, deletes nothing and pushes nothing; its effects all reach sessions through shuttle-prepared launches and prompts.

## Focus departures

None. Every focus entry was driven:
the subagent TTL equals the main TTL on all three lines and the constant is gone;
the gate rule is withheld at `1h` (webster, orch) and given under it, with the open-session gap as F1;
weaver, code-burler-review and code-burler-fix are covered by the appended passage and darn by the stencil and `spec.go` change;
the keep-warm check holds as rejected above;
the doc and comment changes match, with F2 and F3 left stale outside the diff;
the study is `acted-on` in its preamble and the index, whose outcome opens with no status word;
and the tests loosen nothing and add no redundant test.
