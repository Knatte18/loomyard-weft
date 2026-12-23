# landingshed: trim the pull-request, description and config tests and move the notice's key choice

`cut-landing-pr-config` · Task · enhancement, landing

Decision record: [Sketch](decision-cut-landing-pr-config.md)

Depends on: [`cut-landing-gate-queue`](design-cut-landing-gate-queue.md)

Filed from the Sketch `landing-fabric-cut-redo`.

Takes: Parts L4 and L5 of D11, one part by the operator's decision of ten parts. Of D3 it builds the pull-request landing and PR-Review rows and the description and config rows. TestFinalize_PullRequest keeps its name and what the pattern backgrounds say it holds. It builds D10 whole and lowers the entry of internal/landingshed/finalize.go in cmd/lym/filelength_test.go, one line that cut-gitrepo-dead-push-reads does not touch. A stand-in row this part empties in docs/research/no-fake-other-modules/loom-landing.md is updated here.
Delivers: The pull-request, description and config tests hold only rows that guard a risk or stay under D2; namedConfigKeys stands in a file of its own with a tier0 table, and the faked landings of TestFinalize_ConfigChangeNotice are gone.
Exports: namedConfigKeys, unexported, called by configChangeNotice in internal/landingshed/finalize.go in this part.

The part changes these packages:

- internal/landingshed (about 140 changed lines)
