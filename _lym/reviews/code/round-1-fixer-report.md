---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed bullet says the launch scripts and strand identity records are deleted, but they lie in guarded paths a tent gets no write grant to, so Engine.Down only warns about them; the bullet says that, and also names lym beam stop --all, which reaches the same Down and was refused inside a tent before."
  - id: F8
    disposition: fixed-differently
    reason: "The proposal covers shim sessions only, but a tented session had the same shim directory first on its PATH (internal/shuttleengine/tentaccount.go at the base), so the bullet covers both."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

## Changes

- F1 (`f01ebea6b`): deleted `Runner.RelaunchUnderAccount`, its paragraph in `shuttleengine`'s package doc, and its comment bullet and map row in `completionsignal_enforcement_test.go`.
- F2 (`55b1ab8dc`): deleted `Confinement.StartLimit`.
- F3 (`463b783f2`): `runBoardPull` no longer reads the board's HEAD around the pull.
- F4 (`893ef8c55`): the GUI spec's tenting switch has three states.
- F5 (`1a3b75f0a`): the opening line of `PATTERN-lym-files` names only the stand-in login file as an exception.
- F6 (`be52c8df7`): the two tree entries in `docs/overview.md` have a line each.
- F9 (`382935ce7`, `18931a3bd`): the `ConfigEntries` doc comment, and the three sibling comments on a wrapped handle the self-check found.
- F7, F8, F10 (fixed, F7 and F8 differently): edits to `_lym/landing/summary.md`, not committed by this round.
  `lym loom validate-description` passes.

No test was added and no assertion changed.
F1 removes an audit row together with the function it counted, so no red check applies.

Each code commit is covered by a passing `lym gate test --guards` call.
F1, F2, F3 and the first F9 edit shared one call over their packages, made with all edits in the tree, instead of one call before each next finding.
The `ConfigEntries` comment was rewrapped after that call for the line limit, and a second call over `internal/gitrepo` passed before the commit.
Every such call reported that `--guards` over explicit targets runs no test of the other packages the whole diff reaches.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW (three more comments naming a wrapped handle): fixed, `18931a3bd`.
- fix-code-consistency, F7 set left partly unchecked (`lym beam stop --all`): fixed, the bullet names it.
- fix-proposal, MEDIUM (F7 bullet claims the guarded records are deleted): fixed.
- fix-proposal, MEDIUM (F8 bullet leaves out tented sessions): fixed.

Outside the findings and left unchanged: the consistency lens reports that `pattern/PATTERN-gitrepo-client-boundary.md:145` and `cmd/lym/destructiveguard_test.go:87` still name `UpdateRemoteBranchLeasedUnderHeldLocks`, which the reviewed change removed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
