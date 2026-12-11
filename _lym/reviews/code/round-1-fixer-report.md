---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The plain worktree's call now resolves for its own root. The base checkout keeps the worktree as its placeholder value, with no second confinement: the checkout holds no .git (gitrepo.WriteTreeAtRevision writes tree blobs alone), so dotgit.Read fails there and a read_only entry such as ${worktree}/.git refuses the start; Python and TypeScript checkouts also link their installed packages from the worktree. The build step at redfirstcheckout.go:314 runs in the worktree, not the checkout, so it needed no change."
  - id: F2
    disposition: fixed-differently
    reason: "The wrapped line sets each variable through env as NAME=\"$NAME\", expanded from the outer shell's environment, in place of literal NAME=value words, which verifyrun would log and quote in a timeout error. No removals are rendered, since no caller needs one."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "RunCapture resolves the tenter before the backup, but records the refusal with failCapture in place of returning with no record. A recordless refusal reached a detached capture's caller cut to 400 runes, dropping the approve command, and left a queued child's cause out of drift status and Drift-Await."
  - id: F5
    disposition: fixed-differently
    reason: "The way forward is appended only to a config error that names none of its own. The tenter start that cannot run and the unreadable grants file and git directory errors, which also named none, got one too."
  - id: F6
    disposition: fixed-differently
    reason: "The unconfined refusal names the symbol pair before the cause, not after it, so tenter's way forward closes the message."
  - id: F8
    disposition: fixed-differently
    reason: "The tests put a stub tenter first on PATH, refusing or passing, in place of a PATH with no tenter, which would also hide git. A gate test covers the refusals at run.go and redfirst.go, which the finding names and its fix key left out."
---

## Changes

- **F1:** `resolveConfinement` and `codeRunConfinement` take the root their shells run under; `lym gate test` passes the plain worktree's root. `internal/gatecli/doc.go` states which root the placeholder holds.
- **F2:** `tenting.Confinement.LineWithEnv` sets variables inside tenter. Card Verify lines pass `gateslot.HolderVars`, drift steps their `env` and the holder variables, rename checks their env-module entries and the build-server switches.
- **F3:** `_lym/landing/summary.md` reads `**Door:** one-way` and `**Blast radius:** runs`; its body follows the fixes above. `lym loom validate-description` passes.
- **F4:** `RunCapture` resolves the tenter before `backUpBaseline`; a refusal is a failed record with the baseline in place.
- **F5:** `CodeRunConfinement`, `checkStart` and `tenting.ForAgent`'s errors name a way forward.
- **F6:** `languageconfig.ErrRenameCheckUnconfined`; `CheckRenameTooling` blames no rename tool for it. The webster master stencil lists the cause.
- **F8:** `TestSandboxNew_DeploysInsideTenter` and `TestGate_ARefusedTenterStartRunsNothing`. The hubforge fixture accepts the shuttle config write, and a fresh pair reaches the deploy.

The last `lym gate test --upto 1` over the changed packages and `./contracts/stencils` passed. It skipped `TestVitestJUnitContract` because node is not on PATH. No test runs a real tenter.

Red-checked, each failing with its code broken:

- `TestConfinement_Line`: the entries row failed with the entries dropped, and again with literal values rendered.
- `TestRunner`: the slot-held confined line exited 1 with the entries dropped.
- `TestRunCompare`: the step env row exited 1 with the entries dropped.
- `TestRunRenameCheck`: the confined row printed nothing with the entries dropped.
- `TestRunCapture`: without the preflight the baseline was moved; with a recordless return no record was found.
- `TestBeginBatch_Refusals`: the unconfined row failed without its branch.
- `TestGate_ARefusedTenterStartRunsNothing`: `gate test` exited 0 and ran the tier with the refusal ignored.
- `TestSandboxNew_DeploysInsideTenter`: the deploy got the zero confinement when the closure passed it.

## Self-check

- fix-code-consistency, LOW, master stencil names two causes of `rename_tool_missing`: fixed.
- fix-code-correctness, MEDIUM, a C# base checkout as the placeholder refuses under a `read_only` `.git` entry: fixed; the checkout override is removed.
- fix-code-correctness, MEDIUM, a detached capture's tenter refusal is cut to 400 runes: fixed, with the F4 change above.
- fix-proposal, MEDIUM, env-module values in the logged command line: fixed, with the F2 change above.
- fix-proposal, LOW, a recordless refusal loses the cause of a queued capture: fixed, with the F4 change above.
- fix-proposal, LOW, two `way forward:` clauses on some config errors: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
