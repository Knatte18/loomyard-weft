## Goal

```markdown
`senderTented` in `internal/creelengine/tenting.go` judges a strand sender by its hub's tenting switch alone, so every strand of a tenting hub counts as tented, the unconfined orch included. Mail from lyt's orch to a loomyard writer was dropped as sent from a tent while the orch had no seccomp filter and no `LYM_TENTED`. The refusal's way forward asks to relaunch the receiving orch under tenter, which a prime start refuses.

Idea: judge the sender by what the sending session records about its own launch, and name a way forward that works.

Found in the lyt trial, docs/research/area-trial-lyt-steps-4-7.md.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling operator-aba32a -->
- Ruled by operator on 2026-12-16: Revert fd7cc436d and change no creelcli test; the creelcli restructure is its own task, and this run lands once it has landed and been merged in
  Follow-up work outside the run, filed as the board note creelcli-tests-broad Cut creelcli tests to few broad flows within budget.
<!-- /lym:ruling operator-aba32a -->
