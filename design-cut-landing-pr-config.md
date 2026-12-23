# landingshed: trim the pull-request, description and config tests and move the notice's key choice

`cut-landing-pr-config` · Task · enhancement, landing

Decision record: [Sketch](decision-cut-landing-pr-config.md)

Depends on: [`cut-landing-gate-queue`](design-cut-landing-gate-queue.md), [`code-review-skips-description`](design-code-review-skips-description.md)

Filed from the Sketch `landing-fabric-cut-redo`.

Takes: Parts L4 and L5 of D11, one part by the operator's decision of ten parts. Of D3 it builds the pull-request landing and PR-Review rows and the description and config rows. TestFinalize_PullRequest keeps its name and what the pattern backgrounds say it holds. It builds D10 whole and lowers the entry of internal/landingshed/finalize.go in cmd/lym/filelength_test.go, one line that cut-gitrepo-dead-push-reads does not touch. A stand-in row this part empties in docs/research/no-fake-other-modules/loom-landing.md is updated here.
Delivers: The pull-request, description and config tests hold only rows that guard a risk or stay under D2; namedConfigKeys stands in a file of its own with a tier0 table, and the faked landings of TestFinalize_ConfigChangeNotice are gone.
Exports: namedConfigKeys, unexported, called by configChangeNotice in internal/landingshed/finalize.go in this part.

The part changes these packages:

- internal/landingshed (about 140 changed lines)


## Changes to D2

`docs/research/test-cut-fault-study.md` measured the earlier cuts and keeps the rule in D2 with these two additions.
They win over D2 and over any fate of a test that the record gives under it.

1. D2 has a fifth risk: a record or a run state is written wrong.
   A narrow test that alone guards against that stays, or its assertion moves into a kept flow.
2. A refusal is judged once per verb that must make it, not once per rule:
   a table over the pure rule does not show that a verb asks it.
   Before you delete a test of a refusal, name the kept test that drives the same refusal through the same verb.
   When a fake loses a field, do so for every test that set the field.

Where nothing kept covers such a break, add a row or an assertion to an existing flow, never a new narrow test.
