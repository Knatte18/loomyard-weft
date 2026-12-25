---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: scope
    location: internal/loomcli/stencilpins.go:60
    summary: "When a lym update alone changed the run's stencils, no mail is sent and no record is left that a start or resume met them, although the goal pairs no mail with recording them on the run."
    fix: "In `warnChangedStencils` in internal/loomcli/stencilpins.go, inside the `if byHand == 0` branch and before `return names`, add an Info line for a non-empty list: `if len(names) > 0 { logger.Info(\"loom: a lym update changed stencils since the run started; the parent orch is not told\", \"changed\", len(names)) }`. `logger` is already imported there, and `logger.Info` reaches the durable log at every verbosity but stderr only with -v, so no list reaches the orch or the pane. Log the count, not the names. Add no test for the line."
    origin: lens:code-scope
  - id: F2
    severity: LOW
    class: design
    location: internal/stencilcli/changed.go:41
    summary: "The help of `lym stencil changed` says by_hand is true for a removed copy, but the root pre-run seeds a removed registered copy again before the compare, so it is reported as lym's own or not at all."
    fix: "In the `Long` text of `newChangedCmd` in internal/stencilcli/changed.go, replace the sentence that starts with \"by_hand\" by: `\"by_hand\" is false for a copy lym wrote itself, as after an update or when it seeds a removed copy again, and true for one that was edited or is still missing.` Wrap it like the lines around it; the text stays far below the 2000-byte help cap. Change no code: the comments in internal/stencilstore/pins.go are true of the function itself."
    origin: lens:code-correctness
  - id: F3
    severity: NIT
    class: consistency
    location: internal/stencilcli/cli.go:214
    summary: "The comment on the kind labels lists validate, diff and promote as the verbs with no specs pass and omits the new changed verb, while docs/overview.md now covers it."
    fix: "In the comment above the `kindStencil` and `kindSpec` constants in internal/stencilcli/cli.go, change \"validate, diff, and promote do not run a specs pass.\" to \"validate, diff, changed, and promote do not run a specs pass.\", and add this line after the one on diff and promote: `changed compares what a run recorded at its start, which holds no spec.`"
    origin: lens:code-affected-set
---

The diff does what the goal asks.
The notice is one short line with the slug, the counts and one command, and it never names a stencil.
Changes from a lym update alone send no mail.
Three small findings remain, none of them blocking.

What I checked for the round's focus:

- **`ByHand`:** every path in `reconcile.go` that writes a board copy stamps it with the hash of the body it writes, the restamp of on-disk content included.
  A missing or unreadable stamp, or an edited body under an old stamp, gives `ByHand` true.
  The one surprise is a removed copy that lym seeds again (F2).
- **Verb against notice:** both read the pins the run's first seed wrote under `SelfRunID`, and both use `fabriclayout.StencilsDir` of the same hub.
  Another run id has no pins, so no notice can name a run the verb cannot list.
- **Pre-run writes:** the root pre-run may refresh copies before the verb compares, but it does the same before a start or resume.
  The list can differ from the notice only when the copies changed in between, and it then shows the current state.
- **Tests:** `lym gate test` passed for the three packages at tier0, with 1780 passed, 28 skipped and none failed.
  The hub scenario of `internal/stencilcli`, which runs the new verb, passed at tier1.
  The rewritten assertions still check what the test names say, and both `Loosened-Check` trailers name the change and its cause.

### [LOW] An update-only change leaves no record

**Location:** `internal/loomcli/stencilpins.go:60`

**Issue:** The goal says to consider sending no mail for such changes "and only recording them on the run".
The `byHand == 0` branch returns the names for the envelope and writes nothing, so only the caller of that start or resume sees them.
`lym stencil changed` compares the start pins with the copies installed now, so it cannot tell what an earlier resume met.
The severity is LOW because the goal only says "Consider", and the current list can still be derived from the pins.

### [LOW] The help is wrong for a removed copy

**Location:** `internal/stencilcli/changed.go:41`

**Issue:** `decide` in `internal/stencilstore/reconcile.go:233` writes the shipped default for an absent copy in every mode, and the root pre-run runs that pass before the verb.
A removed registered copy is therefore back before the compare.
It then shows as `by_hand: false`, or not at all when its pinned body was the shipped default.
It shows as `by_hand: true` only when the seed pass did not run or failed, or when the registry no longer holds the name.

### [NIT] A comment omits the new verb

**Location:** `internal/stencilcli/cli.go:214`

**Issue:** The comment lists the verbs that run no specs pass and gives a reason for each.
`changed` runs none either, and the diff updated the same statement in `docs/overview.md` but not here.

## Rejected

- `changed.go` resolves the task's worktree with `lymcwd.ResolveWorktree`, while `PATTERN-cwd-resolution` names `NamedWorktree` for another worktree's `Location`: rejected, because the background also describes resolvers that take a path in an existing worktree, the code checks that the worktree exists first, and many production callers use the same form, such as `internal/beamcli/target.go:58`.
- `stencils_changed` still lists every name in the start and resume envelopes: rejected, because the goal's expected points speak only of the mail, and the diff leaves the field as it was.
- No test runs the verb for a slug with no worktree, for a run with no pins, or with `by_hand` true: rejected, because none of these cases broke before or is critical under the test-economy rule, and `TestChangedPins` holds the `ByHand` values.
