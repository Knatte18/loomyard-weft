## Goal

Hub view Now panels: hub run counts, gate runs and the inbox read

Takes: hub-view-frame's server, hub list, panel interface and Now layout. D5 whole: the hubs panel's run counts by runfsm state, one line per run in flight, halted runs in red, the count of inbox items the operator settles linked to that hub's Now layout, smallest tile 4x2. D6 whole, with gateslot.Waiter gaining the waiting holder's worktree copied by waiterOf in internal/gateslot/pool.go, an older ticket showing its pid. D7 whole: the local expected time is the median gateslot's chooser reads, which is unexported today (runHistory and medianWall in internal/gateslot/chooser.go), so this part exports it from gateslot rather than copying it. D11's read and render: the inbox panel's items A1 to A6 grouped by kind, oldest first, with the kind filter in the URL, A1 and A2 split by the stopclass verdict at the autonomy level of the run's own beam, A2 muted and uncounted; A5's pull-request facts read through internal/landingshed, which gains the exported read it lacks today, never internal/pullrequest, with no GitHub call; A4's and A6's run links plain text. D11's actions on the items (settling, the answer form, pr-continue) come in hub-view-actions. A run another machine owns shows here from the local records alone until hub-view-actions reads its pushed records.
Delivers: The Now layout's hubs panel with counts, run lines and inbox count, the gate-runs panel with D7's progress, and the inbox panel without its actions; the view template's Now layout with those tiles; docs/hub-view.md's lines for these panels.
Exports: gateslot's expected-time read (the chooser's median by tier and gate key): called by hubview's gate-runs panel in this part, and by the chooser itself. Waiter's worktree field: written by waiterOf and read by hubview's gate-runs panel in this part. landingshed's read of a run's pull-request facts: called by hubview's inbox in this part. hubview's inbox item read and its operator-settled count: called by the hubs panel in this part and by the header's H5 in hub-view-actions.

## Scope

The part changes these packages:

- internal/hubview (about 1600 changed lines)
- internal/gateslot (about 110 changed lines)
- internal/landingshed (about 90 changed lines)
- internal/viewconfig (about 10 changed lines)
- docs (about 40 changed lines)

## Decisions

### D5 — The `hubs` panel

A new panel, on the Now layout, with one block per live hub:
run counts by `runfsm` state, one line per run in flight with handle, title, current row and state, halted runs in red,
and the count of inbox items the operator settles, linked to that hub's Now layout.
Its smallest tile is 4×2, which keeps one line per hub with its counts and drops the run lines.

Rationale: this is the entry's first wish in one panel.

### D6 — The `gate-runs` panel

A new panel, on the Now layout, listing for every live hub on this machine:

- tier runs waiting for or holding a local slot, from `gateslot`'s queue tickets and its held-lock read of slot holders, the read `lym gate status` uses, so a crashed run's leftover holder file shows nothing;
  `gateslot.Waiter` gains the waiting holder's worktree, which `waiterOf` in `internal/gateslot/pool.go` copies from the `Holder` it already takes,
  and a ticket an older binary wrote reads without it and shows its pid;
- tier runs waiting or running on a farm, from the queue report the hub's farm listener state record mirrors, shown only while that listener runs;
  a holder whose worktree is not the hub's is another hub's and is left out, since that hub lists it itself;
  the host is the record's connected farm machine;
- tier runs that ended in the last 24 hours, from the hub's tier-run records, newest first;
  a record of a carried tier or of the build step ran no tier and is left out, and a tier a failed build blocked shows as blocked.

A run whose wait moves between this machine and the farm can show for a moment both locally and on the farm, until the request it leaves is cancelled.
Rows match on the worktree root each holder's or waiter's worktree lies in, since a local one may name the anchored directory inside it, and on the tier;
such a run shows once, as the farm run.
Each row shows hub, slug or worktree, tier, host, state or outcome, start time, and the progress of D7.
At full size a status and hub filter goes into the URL; its smallest tile is 4×2, which shows only runs in flight.

Rationale: every source but a waiting run's worktree already exists per hub; the queue ticket gains that one field, and the panel gathers the rest across hubs.

### D7 — How far a gate run has come

A running tier run shows its elapsed time against its expected time, as a bar and as `elapsed / expected`.
The expected time of a farm run is the `expected_seconds` its holder carries in the farm's queue report, `farmwire.QueueHolder`, 0 meaning unknown;
that of a local run is the median of past wall times of the same tier and gate key that `gateslot`'s chooser reads.
A run past its expected time shows a full amber bar with the overrun;
a run with no expected time shows its elapsed time alone.
A waiting run shows its wait since its ticket or request.

Rationale: the expected time exists for every run with a history, in every language, as PATTERN-language-table needs.

### D11 — Attention inbox

The inbox follows the spec's A1 to A6 for the page's hub, grouped by kind, oldest first, with the kind filter in the URL:
A1 halts whose `stopclass` verdict, at the autonomy level of the run's own beam, is the operator's, with their settling actions;
A2 halts another settler holds, in muted type, not counted in H5;
A3 parent asks with the answer form; A4 dobby notices; A5 pull requests on the operator's word with `pr-continue`; A6 sessions asking.
A4's and A6's links to the run appear once the Runs layout exists and are plain text before, as H1's counts are.
A5 reads the pull-request facts from the run's records through `internal/landingshed`, never `internal/pullrequest` (PATTERN-github-auth), and makes no GitHub call on a refresh.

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
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F15 (class design, severity BLOCKING, open in rounds 2)
  - F6 (class decision, severity MEDIUM, open in rounds 2)
  - a5-pull-request-read-untested (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D5: the D3 test's `hubs` panel shows per hub its counts by state, one line per run in flight with halted runs marked, and the inbox count linked to that hub's Now layout.
- D6: a tier1 test with a held slot, a holder file whose lock is free, a queue ticket, a listener state record whose queue report holds this hub's run and another hub's,
  and tier-run records 1 and 30 hours old plus a carried one, shows the held run, the waiting run named by its worktree, this hub's farm run with its host, and the 1-hour run,
  and none of the free holder, the other hub's farm run, the 30-hour run or the carried record.
- D7: a tier0 test of the progress rendering shows a bar at elapsed over expected, a full amber bar with the overrun past it, elapsed alone with no expected time, and the wait for a waiting run.
- D11: a tier0 test renders an A5 item from a `landingshed` pull-request record in a test hub with no GitHub client reachable, so the read makes no GitHub call.

## Rulings

<!-- lym:ruling arbiter-r1-802cd0 -->
- Ruled by arbiter on 2026-12-14, on finding F6, at round 1 at Code-Bouncer of run hub-view-now: Accept the split coverage (a): landingshed's TestReadPullRequestFacts over records pullrequest.WriteRecord writes, plus hubview's TestInboxPanel rendering the A5 item, together meet D11's A5 criterion; no viewcli test seeds a pull-request record, since PATTERN-github-auth bars a writer serving viewcli.
  Follow-up work outside the run, filed as the board note hub-view-now-followup-802cd0 (Test viewcli's A5 pull-request read end to end).
<!-- /lym:ruling arbiter-r1-802cd0 -->

<!-- lym:ruling arbiter-r2-7589b5 -->
- Ruled by arbiter on 2026-12-14, on finding F6, at round 2 at Code-Bouncer of run hub-view-now: Keep the split coverage (a) as ruled in arbiter-r1-802cd0: landingshed's TestReadPullRequestFacts over records pullrequest.WriteRecord writes, plus hubview's TestInboxPanel rendering the A5 item, meet D11's A5 criterion; the end-to-end viewcli test stays with the already-filed board note hub-view-now-followup-802cd0, since PATTERN-github-auth bars a writer serving viewcli.
<!-- /lym:ruling arbiter-r2-7589b5 -->

<!-- lym:ruling parent-670f46 -->
- Ruled by parent on 2026-12-14, on finding F6: Accept the arbiter's split coverage (a); the end-to-end viewcli test is task hub-view-now-followup-802cd0
<!-- /lym:ruling parent-670f46 -->
