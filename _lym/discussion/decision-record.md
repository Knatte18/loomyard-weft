## Goal

Hub view Runs layout with the markdown renderer

Takes: hub-view-actions' action table and child runner and the frame's panel interface. D13 whole: goldmark as a new module dependency in go.mod, rendering no raw HTML, one renderer in internal/hubview that the Board layout of hub-view-board-cost reuses. D14's Runs steps: R1 to R5 and R8 as the spec draws them, the selected run a URL parameter, R5 rendering a run's tracked _lym/ records through D13's renderer and listing records not reached greyed, R8's actions run through D9's table. H1's counts and A4's and A6's run links become links to the Runs layout. The view template gains the Runs layout.
Delivers: The Runs layout with the runs, run-rows, run-halts and run-records panels at the spec's smallest sizes; the markdown renderer; live H1, A4 and A6 links; docs/hub-view.md's Runs lines.
Exports: hubview's markdown renderer: called by the run-records panel in this part and by the Board panel in hub-view-board-cost.

## Scope

The part changes these packages:

- internal/hubview (about 1700 changed lines)
- internal/viewconfig (about 20 changed lines)
- . (about 4 changed lines)
- docs (about 40 changed lines)

## Decisions

### D13 — Markdown rendering

Markdown, rendered by script in `board.html` today, is rendered in Go with goldmark, a new module dependency, which renders no raw HTML unless told to.
R5 and the Board layout share the one renderer.

### D14 — Runs and Cost layouts

The Runs layout carries R1 to R5 and R8 as the spec draws them, the selected run a URL parameter.
R5 renders a run's tracked `_lym/` records through D13's renderer.
R8's actions run through D9.
The Cost layout carries C1, C2, C3, C5 and C6, read through `internal/reportengine`;
C3 adds an aggregate there of cost by day and model, which `lym report cost` lacks.
Charts are SVG drawn in Go, each mark with a `<title>` tooltip.

## Constraints

- PATTERN-cwd-resolution, PATTERN-sole-parsers, PATTERN-owner-machine and PATTERN-github-auth bind D3 and D11 as those decisions say.
- PATTERN-lym-files: the server's machine-wide files live under the per-user lym state directory in a directory `internal/lymdirs` names, locks through `lock`.
- PATTERN-config-key-names: a key named in a message, such as `view.layouts`, is rendered by `configengine`'s key-name helper.
- PATTERN-fabric-boundary: reading another machine's pushed records runs git only inside `internal/fabricengine`.
- PATTERN-file-length: each production Go file stays under 1000 lines.
- PATTERN-test-speed, PATTERN-test-isolation, PATTERN-test-stand-ins: tests run through `lym gate test` at the lowest tier that fits, hub fixtures through `hubforge`, no stand-in for a repository module's records.
- Facts the design rests on:
  `internal/boardengine/render.go` writes `board.html` with `board-data.js`, so the file mode outlives the server;
  the farm listener state record mirrors the farm's last queue report, whose holders carry `expected_seconds`, and counts its active runs without listing them;
  the throttle state is machine-wide per farm machine.
- goldmark's HTML renderer omits raw HTML unless built with its unsafe option (goldmark v1 README, renderer options).
- htmx 2 reads its config from a `<meta name="htmx-config">` tag, which carries `includeIndicatorStyles` and `allowEval` (htmx 2 reference, configuration).
- htmx 2's default `responseHandling` swaps a 2xx answer but a 204, and swaps no 4xx or 5xx answer, which it treats as an error
  (htmx 2 reference, configuration, `htmx.config.responseHandling`); hence D2's meta tag.
- A `SameSite=Strict` cookie is withheld from a cross-site request, and a navigation a `file://` page starts, redirects included, has an opaque, cross-site initiator
  (RFC 6265bis, Same-site and Cross-site Requests); no browser was observed, so D2's `/auth` does not rely on a redirect carrying the cookie.
- configengine admits `shuttle.tenting`, a confinement key, only in the hub's default layer (`internal/configengine/layers.go`),
  so D10's tenting switch shows `on` and `off` until note `tenting-na-without-landlock` adds the `n/a` state.
- A CSP without `'unsafe-inline'` in `style-src` blocks `style` attributes as well as `<style>` elements (CSP Level 3, `style-src`), hence D2's stylesheet route and SVG attributes.

## Auto-mode assumptions

- D1, D4, D6's 24-hour window, D7, D8's farm switch on `gate.farm.enabled`, D9, D12 and the five-second refresh of D4 are self-picked; the support log's question ledger gives each reason.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - resumed-halt-reads-open (class design, severity MEDIUM, open in rounds 1)
  - run-action-state-refusals-only-resume (class scope, severity MEDIUM, open in rounds 1)
  - runs-links-dead-without-runs-layout (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D13: a tier0 test shows markdown with raw HTML rendered with the HTML dropped or escaped.
- D14: a tier1 test shows R2's strip and R3's rows from a run's status history, and R5 rendering a record the run wrote and listing one it has not reached greyed.
