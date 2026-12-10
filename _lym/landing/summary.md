# Ship the general orch rules in heddle and drop the operator layer

Heddle read three layers: the shipped one, a per-machine operator layer from `heddle.json` in the per-user lym config directory, and the repository's own.
Rules that hold for every hub lived in one hub's repository entry, so no other hub got them,
and the operator layer was empty and no rules are to be kept per machine.
This change ships those rules with lym and removes the operator layer.

## Removing the operator layer

- `internal/heddleengine/operator.go` is deleted, taking `OperatorDir`, `LoadOperator`, `SaveOperator` and `OperatorLockPath` with it.
- `Layers` loses `Operator` and `OperatorWarning`, `LayerOperator` and its section heading go, and `ReadLayers` takes only the Bolt checkout.
- `Renderer` loses `OperatorDir`, and `NewRenderer` is gone; `cmd/lym` builds a plain `heddleengine.Renderer{}`.
- `lym heddle set` and `remove` no longer take `--layer operator`, which is now refused as an unknown layer.
  `list` and `get` no longer read the operator file or warn about it.
  Every write now lands in the Bolt checkout, so `heddlecli` drops its lock path for a file outside it.
- The area grant `operator-instructions` for `{lym_config}/heddle.json` is removed.
- The package docs, the `lym heddle` help, `placement-rules.md`, `PATTERN-heddle-instructions.md`, `docs/overview.md`,
  the weaving glossary and the orch role's `role-findings.md` no longer describe the layer.
  The `HEDDLE.md` and `ORCH.md` intros drop their line about it.

## New shipped entries

- `lym-orch-rules`, order 200, aimed at `orch-prompt`, carries seven one-line orch rules:
  the Haiku workers' context bound, notes planned or deleted, naming an entry by handle, slug and what it does,
  English names for menus, settings and buttons, "stuck" or "just fix it" as a go-ahead,
  accepting a review escalation over narrower tests only, and running no trial or Python program itself.
- `lym-quotes`, order 50, aimed at `agents-file`, so every agent of either engine gets it:
  a quote is word for word, typos included, and other wording is a paraphrase without quotation marks.

## Design decisions

- Rules lym's shipped text already states are left out rather than added twice:
  "write every file in English" and "the orch note holds only current state" (the orch role),
  "a task body works without hub config" and "a trivial change takes `speed`" (the board policy),
  and the test half of "never run a test, trial or python yourself" (the orch role).
  A rule against two Norwegian words is left out too, since the shipped glossary already rules both out.
- "Keep Haiku workers under 100k context" names a model and a bound, which heddle's placement rule 4 forbids.
  It ships as worded anyway, since the rule and its wording were set as a general rule and no lym command shows the bound;
  the commit records this in a `Pattern-Departure` trailer.
- `placement-rules.md` now names the `orch-prompt` target as a carrier for a shipped orch rule beside the orch role,
  since these rules ship there, as the core glossary already does.
- The CLI test that covered `--when-tracks` through an operator entry now covers it through a repository entry.
  The render test of the operator layer is removed with the layer,
  and the orch passage and `Show(orch-prompt)` tests now expect the orch rules first.

## To check by hand

- A machine whose per-user `heddle.json` still holds entries now loses them without a warning,
  since nothing reads or names that file any more.
  Check that no machine you run holds one.
- After this lands, remove the rules this change ships from the loomyard hub's own `orch-rules` repository entry with `lym heddle set`,
  so an orch session there does not read each rule twice.
- Run `lym heddle show orch-prompt` in a hub and check that the orch rules open it, ahead of the core glossary.

## Merge danger

**Door:** two-way
**Blast radius:** heddle
