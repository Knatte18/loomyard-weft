# The fixer-fixed, fixer-spent and fix-review-rejected scenarios, recorded and replayed in landingshed

`llmrec-landing-scenarios` · Task · enhancement, testkit, landing · draft

Decision record: [Sketch](decision-llmrec-landing-scenarios.md)

Depends on: [`llmrec-kit-seams`](design-llmrec-kit-seams.md)

Filed from the Sketch `recorded-llm-session-standin`.

Takes: llmrec-kit-seams' kit, world and scenario-definition API, and its recorded conflict-resolved scenario as the model of a scenario
Delivers: D6's three landingshed scenarios: their fixture data and config defined once in the kit (row loomshed.NameFinalize, fixer-fixed's gate file a path FixCap.Exceeded lets through and an edit within landing.finalize_fix_max_lines, fix-review-rejected's fixer change deleting a test's assertion, model choice and turn limit); tier3 recording tests driving the real fixer table and fix review table, chair alone, over the real seatengine.Engine; the three recordings under the kit's testdata; and D5's landingshed step, the tier1 replays to each recorded outcome. Of the two-module criteria, this part observes the landingshed half.
Exports: the three scenario definitions in llmrec, with fix-review-rejected's fixer change and fixer-fixed's gate file and broken content

The part changes these packages:

- internal/testkit/llmrec (about 250 changed lines)
- internal/landingshed (about 500 changed lines)
