---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Did not merge the two comment lines. F3 adds lines to rows.go, so the computed-rm pattern and its expansion pattern moved to internal/shellguard/computedrm.go. rows.go is 1044 lines, and its ratchet entry is lowered to 1044; the same guard also asked for internal/orchcli/start.go at 1054."
  - id: F3
    disposition: fixed-differently
    reason: "The proposed trailing group reused the openings that exclude $ and backtick and left the outer scan consuming an escape pair, which misreads a shell-escaped quote inside a string and would deny a later command's expansion. The rm scan reads a shell backslash escape as one unit in per-scope readings instead, and also covers a redirect such as 2>&1, single-quoted strings of a double-quoted script and inner-shell escapes there. The unverified double-quoted-script case is covered with no false deny on the script's closing quote, pinned by an allow row. The row comment is unchanged because no miss from the finding remains."
  - id: F4
    disposition: fixed-differently
    reason: "The drop of the pending colour step sits in LoadState, not initCursor: watcher.go stands at its file-length ratchet entry, so lines added there would break it. Every reader through LoadState sees the plugins step before recoverPending runs. The alternative in reloadStep is gone."
  - id: F6
    disposition: fixed-differently
    reason: "Appending reloadPluginsCall whenever the phase is resuming is wrong for the resume pointer row, which stays resuming and queues nothing after the resend. Each table row states its own following calls, and only the clear row has one."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "Pasted /reload-plugins rather than /cost: it is a command lym types, while whether /cost opens a dialog could not be established. The tier 3 probe was not run, since it needs a live Claude session; go vet on the package passed."
---

## Changes

- F1: both stub driver scripts read no typed line and print the idle box once; their comments say nothing is typed.
  `lym gate test --tier 2 ./internal/loomcli -- -run 'TestIntegrationDriverBootstrap|TestSmokeDriverStrand'` passed.
- F2, F3: new `internal/shellguard/computedrm.go` holds the pattern; `shellScope` carries each scope's reading; new deny and allow rows; settings golden regenerated; two ratchet entries lowered.
- F3 red-check: with the earlier pattern body restored, the new deny rows of `TestRows_PatternsDenyAndAllow` failed with "= false; want true".
  With the escape unit loosened to `\\[^n]`, the two allow rows for escaped quotes failed with "= true; want false".
  With the inner-escape alternative removed, the two double-quoted-script escape rows failed.
  The escaped-dollar row passes under the earlier pattern too and pins kept behaviour.
- F4: `LoadState` moves a resuming state at step -3 to the plugins step and drops its pending step and queue time.
  Two cases in `TestWatcher_ReloadRestartRetypesOnlyTheUnconfirmedStep` replace the bolted-on assertion.
  Red-check: with the assignment removed, they failed with "calls = [color color]" and "calls = []".
- F6: `TestWatcher_RestartUnlandedInjectionResendsOnce` compares the calls exactly.
  Red-check: with `recoverPending` sending twice, every "sent once" row failed, the clear row with "[clear clear reload-plugins]".
- F7: `typeInject` journals a command inject outside the closed set as expired. No test added.
- F8: `docs/overview.md` names the rm command's own arguments.
- F9: `**Blast radius:** sessions` in the change description; the F3, F4 and F7 passages there are updated, and `lym loom validate-description` passes.
- F10: the paste probe, its messages and doc comment name `/reload-plugins`.
- Gate: tiers 0 and 1 passed over the changed packages and `./contracts/stencils` after the last code fix.
- Comment repair (F1, F2, F3, F7): comment lines this round added in `internal/creelengine/deliver.go`,
  `internal/loomcli/smoke_driverstrand_test.go` and `internal/shellguard/computedrm.go` were wrapped mid-sentence or too long.
  They now break at sentence boundaries and keep under the length limit; no code changed.
  Tiers 0 and 1 then passed over `./internal/shellguard`, `./internal/creelengine`, `./internal/loomcli` and `./cmd/lym`.

## Self-check

- fix-code-correctness, MEDIUM, escaped quote inside a string of a double-quoted script let rm's expansion pass: fixed as proposed (pattern and deny rows).
- fix-consistency, MEDIUM, the same gap against the string comment and change description: fixed, merged with the line above; both texts now hold.
- fix-consistency, LOW, `probe`, `typeInject` and package docs stale on the dropped command inject: fixed.
- fix-proposal, LOW, the same stale creel docs: fixed, merged with the line above.
- fix-affected-set, LOW, `pattern/PATTERN-stencil-ownership.md` still said lym types the colour command: fixed, bullet removed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
