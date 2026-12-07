---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "internal/languageconfig/config.go now declares RenameChecksKeyName() as configengine.KeyName(moduleName, renameChecksKey); CheckRenameTools and CheckRenameTooling both call it, and internal/websterengine/keynames.go no longer holds renameChecksKeyName."
  - id: F2
    status: resolved
    answer: "Both wiring sites (internal/loomcli/wiring.go for Weaver, internal/webstercli/wiring.go wireHub for Webster) set Run to languageconfig.RenameCheckRunnerWithEnv(hubgeom.EnvEntries(loc)). EnvEntries loads envconfig.LoadConfig(fabricengine.ConfigDirs(l)), the same load paneEnv makes, and renders the same Vars as NAME=value entries; the nil-Run fallback is reached only where no hub is wired. The fixed-differently route (load per check) is sound."
  - id: F3
    status: open
  - id: F4
    status: resolved
    answer: "The tail is 200 bytes and the symbol pair now follows the cause. With a typical command and worktree path the text before the way forward stays under Weaver's 600-byte stuckReasonBytes, and anything clipped is the pair, not the output."
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: design
    location: internal/websterengine/renametooling.go#CheckRenameTooling
    summary: "The rulings parent-394c41 and arbiter-r1-f1b2d0 put in scope a notice, not a refusal, when language.rename_tools lists a rule, language.rename_checks is empty and a card holds a symbol Rename pair, surfaced by begin-batch, recover-batch and Weaver before its first strand. CheckRenameTooling still passes CheckRenameTools an empty list, which returns nil, so the unchecked case reports nothing, and the template, package doc and Python hub guide still say the empty list runs no check with no word of a warning."
    fix: "In internal/websterengine/renametooling.go add an exported `RenameCheckNotice(plan *planparser.Plan, cards []planparser.Card, rename RenameTooling) string` that returns empty unless some card holds a symbol pair (planparser.SymbolRenamePairs), len(rename.Tools) > 0 and len(rename.Checks) == 0; then it returns a warning naming the first symbol pair and its card, saying the rename tool was not checked, and naming languageconfig.RenameChecksKeyName() with the way to set it: `\"lym config language\" from the prime`. It never refuses. Surface it: in internal/webstercli/beginbatch.go append it, when non-empty, to the success envelope's `warnings` list (ownerlessRunWarnings already takes a warnings slice); in internal/webstercli/recoverbatch.go append it to recover-batch's success envelope the same way; in internal/weaverengine/run.go runBatch, right after the CheckRenameTooling call and before the first attempt, report it with logger.Warn. Unverified: how the begin-batch and recover-batch verbs reach the requested batch's cards after the engine call (beginDeps and recoverDeps receive the batches, and findBatch resolves one), whether recover-batch's success envelope already carries a warnings key, and whether a Weaver row's reader sees logger output or needs the notice in another channel such as the journal; read those before choosing the site. Keep internal/websterengine/recoverbatch.go and internal/loomcli/wiring.go within their file-length ratchet entries. Add one row to a tier-0 table test of RenameCheckNotice covering the notice case and the no-notice cases (checks set, file pairs only, no tools). Update the wording that says the empty list runs no check: the rename_checks comment in internal/languageconfig/template.yaml (and name `language.rename_tools` in full there, per PATTERN-config-key-names), the language.rename_checks paragraph in internal/languageconfig/doc.go, docs/python-hub.md and contracts/specs/loom-plan-spec.md, each to say an empty list runs no check and the batch goes ahead with a warning that the tool was not checked."
---

### [MEDIUM] The unchecked-hub notice the rulings put in scope is not built

**Location:** `internal/websterengine/renametooling.go#CheckRenameTooling`

**Issue:** The decision record's two rulings on round 1's F3 settle option (b) as a notice: with `language.rename_tools` set, `language.rename_checks` empty and a symbol Rename pair in the batch, begin-batch, recover-batch and Weaver before its first strand go ahead but report that the rename tool was not checked, naming `language.rename_checks` through `languageconfig.RenameChecksKeyName` and the `lym config language` way forward.
`CheckRenameTooling` passes the empty list to `CheckRenameTools`, whose loop runs nothing and returns nil, and no caller emits anything for that case: the begin-batch envelope's `warnings` carry only `ownerlessRunWarnings`, and Weaver's `runBatch` proceeds silently.
That is the template default and every existing hub, the Python hub that hit the issue included, so the entry's "check and report before the card starts" still holds only where an operator opts in.
The fixer report gives F3 no disposition, and the code is unchanged on this point.
The template comment, `doc.go` and `docs/python-hub.md` describe the empty list as running no check, so they need the warning added once it lands.

## Focus coverage

Each focus entry was driven:

- Key name: `RenameChecksKeyName` in `internal/languageconfig/config.go` renders the key from `moduleName` and `renameChecksKey` through `configengine.KeyName`; `renamecheck.go` and `renametooling.go` both call it; `keynames.go` holds only the older `renameToolsKeyName`, which predates the diff.
- Check environment: both production wiring sites give the check the pane's `env.yaml` variables through `hubgeom.EnvEntries`; the nil-Run fallback runs only without hub wiring, where `wireStandalone` leaves the tool list empty and the refusal comes first.
- Refusal text: begin-batch and recover-batch emit the whole error in their `rename_tool_missing` envelopes; on Weaver, `truncateCause` keeps up to 600 bytes before the last `; way forward: `, and the cause's text before the 200-byte tail stays well under that for a typical command and worktree path, with the symbol pair placed after the output so it is the part clipped first.
- Unchecked hubs: not met; see F1.
- Docs and change description: the `ConfigTemplate` doc names all three empty lists; `docs/python-hub.md` and `_lym/landing/summary.md` match the code as it stands, and the blast radius `loom` covers the Weaver path. Their silence on the unchecked-case warning follows from F1 and is folded into its fix.
