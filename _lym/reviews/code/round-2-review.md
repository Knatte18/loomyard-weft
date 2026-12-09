---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "writeOpenFiles now takes promptCacheTTL from OpenLaunch and writes the gate rule after the trust sentence unless the TTL is 1h; the no-board branch writes no appended prompt, and doc.go and docs/overview.md now say so, the second choice the fix offered. TestOpenLaunch's 5m and 1h rows set board and assert the rule's presence and absence through checkOpenCreelFiles."
  - id: F2
    status: resolved
    answer: "docs/overview.md now says subagent, fork and helper requests take the role's main-conversation TTL and that a role under one hour is told in its appended prompt to keep gate calls out of subagents and forks."
  - id: F3
    status: resolved
    answer: "The DarnFragmentMakeChange doc comment now reads: The writer runs the gate in it, and its subagents run none."
---

All three prior findings are resolved, and this round raises no new finding.
`lym gate test ./internal/shuttleengine/claudeengine ./internal/darnengine` passed at tier0, with 1287 passed and 0 failed.

## Focus answers

- **`OpenLaunch` and `writeOpenFiles`.**
  `OpenLaunch` resolves `promptCacheTTL` through `resolvePromptCacheTTL(spec.Role, claude)` and passes it to `writeOpenFiles`.
  `writeOpenFiles` writes `appendPromptText("", []string{subagentGateRule})` unless the TTL equals `oneHourPromptCacheTTL`, which gives the trust sentence followed by the rule.
  At one hour it writes the trust sentence alone.
  When `creelFlagDirForHook` is empty, the branch writes at most the status-line settings and no appended prompt, so the session gets no gate rule.
  The diff states this in `doc.go` and `docs/overview.md`, the narrowing F1's fix offered as its second choice.
  The test covers both TTLs: the `explore`/5m row and the unmapped 1h row now set `board`, and `checkOpenCreelFiles` takes `wantGateRule` from `wantTTL != "1h"`.
  The first row's `check` now runs inside the board branch, so it still runs once.
- **The `doc.go` sentence across `Prepare` and `OpenLaunch`.**
  `Prepare` always writes `append-system-prompt.txt`, putting the `subagentPassage(..., promptCacheTTL)` result first among the passages, inside or outside a hub.
  So every `Prepare` launch under one hour carries the rule.
  `OpenLaunch` carries it when it has a board, and `doc.go` now names the no-board exception.
  The sentence agrees with both paths.
- **`docs/overview.md` and the `DarnFragmentMakeChange` comment.**
  Both match the diff.
  `buildLaunchCmd`, `buildResumeCmd` and the open exports set `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL` to `promptCacheTTL`.
  The darn stencil tells subagents to run no `lym gate test`, and the comment says the same.

## Other checks this round

- Fork stencils: no twill writer-fork, burler fork or claude fork stencil tells a fork to run `lym gate test`.
  `contracts/specs/loom-plan-spec.md` has a fork run card and batch gates, but those forks belong to `webster`, whose TTL stays at one hour.
- In an opened session with no board under a five-minute TTL, forks now get five-minute caches and no gate rule, a small regression from the old one-hour forks.
  The docs state this.
  An incremental round raises only BLOCKING findings, and this gap is not BLOCKING, so it is recorded here and not filed.
