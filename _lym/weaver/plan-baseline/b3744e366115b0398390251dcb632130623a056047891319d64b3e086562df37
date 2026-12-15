# Card 4 — peer-shell-guard

**Create:**
- `plan:internal/shellguard#peerGrantCommandPattern` -> `var peerGrantCommandPattern string`
- `plan:internal/shellguard#steerPeerGrantDeny` -> `const steerPeerGrantDeny = ""`
- `plan:internal/shellguard#noticePeerGrantDeny` -> `const noticePeerGrantDeny = ""`

**Extends:**
- `internal/shellguard#rowsAfterRawGo`
- `internal/shellguard#TestRows_PatternsDenyAndAllow`
- `internal/shellguard/doc.go`

**After:**
- `3-peer-cli`

**Intent:**
D1: the shell guard denies the granting `lym peer` verbs to agents.
`rowsAfterRawGo` gains one row, `peer-grant`, beside `adopt-take-hold` and shaped like it: `Switch: SwitchNone`, installed for every run and every engine, since engines iterate `Rows` and a `SwitchNone` row needs no engine edit.
Its pattern, `peerGrantCommandPattern`, built with `commandRowPattern`, matches `lym peer approve` and `lym peer serve on` in command position, optionally path-prefixed, with argument words between; `lym peer offer`, `list`, `revoke` and `serve off` pass.
Its `Forms` are `{"lym", "peer", "approve"}` and `{"lym", "peer", "serve", "on"}`.
`steerPeerGrantDeny` says a lym peer verb that grants a machine access is refused here, since only the operator approves a peer, from a shell outside any lym session, so ask the operator; it holds no quote or backslash, which `checkTexts` checks at init. `noticePeerGrantDeny` is the steer and a period.
The forms join `cmd/lym/norecoverydeny_test.go`'s denied list through `shellGuardForms`; no spec, stencil or skill offers them as an agent's step, and the refusals that name them (card 3, card 9) address the operator.
Bound: a written script, a command substitution in a quoted string or a variable-spelled word passes, as for every pattern row; card 3's strand and tent checks stand behind it.

`TestRows_PatternsDenyAndAllow` gains rows: `lym peer approve septim --offer x` and `/usr/local/bin/lym peer serve on --own-user` are denied; `lym peer offer septim`, `lym peer serve off` and `lym peer list` pass.
The rows add well under a second to one tier0 run.

**ImpactSummary:** one new `SwitchNone` row in `rowsAfterRawGo` that every engine installs; commands outside `lym peer approve` and `lym peer serve on` keep their verdicts.
