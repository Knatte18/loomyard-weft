## Goal

```markdown
Seen in the TypeScript sandbox hub trial (docs/research/typescript-hub-trial.md), 2026-12-11.

With `gate.farm.enabled` true and `gate.farm.toolchains` [typescript], every tier run was placed local with cause `gate.farm.listen is empty`:
a new hub needs `lym gate farm pair` by hand.
Pairing alone would not do: by `internal/farmlisten/node.go`, a node under `/usr` or `/usr/local` is refused as no node-dist toolchain,
and node on neve was the apt package's `/usr/bin/node`.
So the typescript farm toolchain has never run a hub tier.

## Machine setup (operator, 2026-12-11)

fnm installs Node 22 on neve as its default,
and `~/.profile` puts `~/.local/share/fnm/aliases/default/bin` first on PATH from the next login.
The apt node stays as a fallback.

## Aim

Run a TypeScript hub's vitest tiers on the farm: pair the hub, confirm the node-dist toolchain is sent, and run one tier there.
Fix what that run shows lym lacks, and commit a report of what was run and seen.

## Trial bounds

- Hub: the TypeScript sandbox hub at `~/Code/lym-typescript-LYMHUB`, one input only.
- The writer runs every command from its own pane: `lym gate farm pair` for that hub, then `lym gate test --host farm` on one unit-test tier.
- At most three tier runs on the farm in all, including reruns after a fix.
- The writer may run `lym` verbs against that hub's prime from its pane; every other standing rule and shell guard stays.
- When pairing needs a step on the farm machine that the writer's shell cannot take, the writer stops and asks its parent.

## Scope

Unit-test tiers only. GUI testing, such as browser tests, is out of scope:
lym does not support it, a stated limitation (operator, 2026-12-11).
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - node-dist-send-not-confirmed (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-f07ee1 -->
- Ruled by arbiter on 2026-12-11, on finding F1, at round 1 at Code-Bouncer of run ts-farm-node-toolchain: Accept the gap. The node-dist send was not exercised because the farm already held v22.24.0, and the report already says so at lines 15 and 60. There is no wording change and no further farm run.
  Follow-up work outside the run, filed as the board note ts-farm-node-too-followup-f07ee1 (Exercise the Node distribution send to a farm that lacks it).
<!-- /lym:ruling arbiter-r1-f07ee1 -->
