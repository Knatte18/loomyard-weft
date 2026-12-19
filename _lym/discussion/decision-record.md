# Replace board, creel and Slack narrow tests with broad flows

## Goal

Cut the test code of the board, creel and Slack packages the way `internal/fabricengine` was cut:
each rule a test now proves through a running loop, a real hub or git becomes a pure function with table rows,
each package gets one shared rig and a few broad flows that prove the reads, rules and effects wire together,
and the narrow tests those rows and flows cover are deleted.
No percentage is set; the cut goes as far as the method allows.

## Scope

In:

- `internal/boardengine` with its test subpackage `internal/boardengine/boardtest`.
- `internal/boardcli`.
- `internal/creelengine`.
- `internal/creelcli`.
- `internal/slackengine`.
- Production edits in these packages that move a rule into a pure function, and test-only helpers and `export_test.go` members the cut leaves unused.
- The lines of PATTERN background files that name a test this change deletes or renames, as D9 says.

Out:

- `internal/slackcli`, `internal/creelconfig` and `internal/hubboard`.
- The kits under `internal/testkit/`, `creelfake` and `boardkit` among them, which other packages' tests and other test-cut runs use.
- Replacing a standing fake with the real module or a recording: that is the sweep `docs/research/no-fake-other-modules.md` orders, separate work.
- The fabric packages: board rules `internal/fabriccore` already holds stay there.
- `tier3` tests, which no gate runs and the run cannot re-prove.

## Decisions

### D1 — Rules move into pure functions inside their own package

A rule the cut moves becomes an unexported pure function in the package that owns it today, over the facts the package read.
Its table test sits in an internal test file of that package, at tier0, with expected values from literals.
No new core package is made.

Rationale: the tier1 cost of these packages sits in a few git edges of `internal/boardengine` and in `internal/creelcli`'s hub per subtest, not in rules spread over a large I/O layer,
and the entry allows the rule to stay in the package.
`internal/creelengine` already holds this shape in `resolveSender` and the reminder functions.

### D2 — A moved rule keeps its behaviour

A moved rule returns the same refusal with the same words and way forward, and the package's exported API does not change.
Where the rule turns on reads made one after another, its facts say which read is due next, so the code reads no more than the rule needs and in the same order as before, as PATTERN-loom-core has it for `internal/loomcore`.
A table row of a refusal asserts its words and way forward from literals.

Rationale: production behaviour does not change, only the split between the decision and the reads and effects around it,
so `internal/slackcli` and the other importers need no edit, and no new read or failure path appears.

### D3 — The rule families to move, per package

The plan maps each package's rules to a table row or a kept flow, starting from these families.
A family already pure and table-tested is only folded.

- `internal/boardengine`: the sync decisions in `internal/boardengine/sync.go`, clean tree and push owed;
  the retry-after-a-lost-race and repeat-is-a-no-op decision the owner, hold and machine-registry writers share
  (`internal/boardengine/ownerset.go`, `internal/boardengine/holdwrite.go`, `internal/boardengine/registrysetter.go`);
  and the by-entry merge of two board snapshots in `internal/boardengine/replay.go`.
  The skip-git and skip-push bypass is already pure in `internal/boardengine/skipenv.go`, so its cases fold into that file's test.
- `internal/boardcli`: the run-settings refusals in `internal/boardcli/runsettings.go`;
  and the intake filtering and close decisions in `internal/boardcli/intake.go`.
- `internal/creelengine`: the tented send judgement in `internal/creelengine/tenting.go`;
  the delivery action per strand over the snapshot `internal/creelengine/deliver.go` builds;
  and the validation inside the mail verb bodies in `internal/creelengine/verbs.go`.
- `internal/creelcli`: the claim choice in `internal/creelcli/cli.go`;
  and the host-or-in-process choice in `internal/creelcli/hostmerge.go`, `internal/creelcli/hostrecords.go` and `internal/creelcli/brokerdial.go`.
  Its hub-directory rules are already tier0 and only fold.
- `internal/slackengine`: the backoff and wait in `internal/slackengine/backoff.go`;
  the retry cap and hold over attempts and times in the outbound and bridge paths;
  the drop-at-cap and retention reaction in `internal/slackengine/bridgein.go`;
  the mention-due rule in `internal/slackengine/knockoffmention.go`;
  the relay start and give-up rule in `internal/slackengine/relay.go`;
  and the thread-cursor pruning.

Rationale: these are the families where a test drives a whole loop, socket or git cycle to prove one decision,
so a table row replaces several scenario cases.

### D4 — One shared rig per package

A package's broad flows are tests of its external test package, entering through its exported API,
and their support moves into one rig file in that test package; `internal/creelengine`'s store and daemon builders share it.
The per-file builders it replaces go, such as `internal/boardengine`'s per-concept `newXBoard` helpers, the two `internal/creelcli` rigs and `internal/slackengine`'s per-loop harnesses.
D1's tables over unexported functions need no rig.
The rig holds no helper that builds a hub or a repository: each flow calls `internal/hubforge` or `gitkit` itself and takes `*hubforge.Hub` directly, never wrapped in a fixture type of its own.
`internal/slackengine`'s rig carries the existing Slack stand-ins over unchanged and writes no new answer content into them.

Rationale: one rig is the model's second step, `762fdbfba`;
the hub rule of PATTERN-test-isolation binds every tier1 rig;
and a builder call left in each flow keeps D7's cap counting each hub step.

### D5 — The broad flows each package keeps

- `internal/boardengine`, tier1: a sync flow, merging `TestSync_Scenario` and `boardtest`'s `TestSync`;
  a concurrent-writer flow over the owner, hold and registry writers as one table;
  a push and replay flow over the pushed-status, push-replay and Bolt-replay tests;
  and an origin-reconcile flow over the ended-set and reconcile tests.
  Tier0: one broad test per verb family over a temp-dir board, the store and the `Board` facade together, since the facade tests repeat the store tests.
  `boardtest`'s tier0 concurrency tests stay: they guard lost writes.
- `internal/boardcli`: `TestCLI` keeps only CLI-owned steps: output shapes, exit codes, warnings, board-path resolution and one refusal per family to prove wiring.
  Intake becomes one table-driven verb flow.
  `TestBoardOpen_StartsTheServerFromThePrimeAndReusesIt` and `TestListedAccountCells` stay;
  `TestTriageStart` keeps one refusal and the start.
- `internal/creelengine`: the daemon tests over the socket stay as its flows;
  the store tables keep at least one case per rule family D3 does not move, plus the cases D6 keeps.
- `internal/creelcli`: `TestCreelCLI` copies one hub and runs its steps in order over it, each step on pair slugs of its own,
  and each step keeps its own daemon, socket and journal directory, as today.
  It keeps the CLI-owned flows: `hubs`, cross-hub post and read, `post --parent`, tented `--parent`, and the post, wait and read cycle.
  `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` keeps every behaviour `pattern/PATTERN-strand-broker.md` and `pattern/PATTERN-tent-git-writes.md` say it holds, refusals included, and the step functions those files name;
  only calls that repeat a held behaviour go.
- `internal/slackengine`: one flow per loop (inbound, outbound, bridge in, bridge out, holder, keeper, relay) over the shared rig,
  with the D3 rules as tables.

Rationale: the shared hub cuts the copy per subtest that makes most of `internal/creelcli`'s git calls,
and the per-step daemon keeps the journal assertions apart;
the broker test is the holder two PATTERN backgrounds name for the tent's security bounds.

### D6 — What is deleted

Deleted: a narrow test whose rule a D3 row or a D5 flow now holds;
a test that re-checks a rule a lower package tests, such as `internal/slackengine`'s checks of creel's own body cap and retention values, or `internal/boardcli` steps that repeat `internal/boardengine` refusals;
a test that pins a message's wording, once a D2 row holds those words, or one past finding with no other assertion;
and helpers, fixtures and `export_test.go` members nothing uses afterwards.
A deleted test's rule must sit in a row or a kept flow first.
A case that broke before, or guards lost data or corrupt records or run state, keeps a row of its own in a table or flow.

Bound: this removes guards, and what bounds it is D8's rule map, which the review checks against the diff;
a rule the map does not name keeps its test.

Rationale: the method's last step, as in `42172d7c2` and `de651725f`.
The entry asks to delete tests that pin one past finding; the repository's test-economy rule keeps a row for a case that broke before or guards something critical, and the repository rule wins.

### D7 — A builder call cap guards the git-heavy packages

`internal/boardengine`, `internal/boardengine/boardtest`, `internal/boardcli` and `internal/creelcli` each gain a tier0 test that caps the fixture builder call sites in their test files
through `scankit.RequireFixtureBuilderCap`, as `internal/fabricengine/builderbudget_test.go` does,
with the cap set to the count the cut leaves and a way forward naming the rule table or the flow to extend.
`boardtest` gets its own, since the check scans one directory and not its subdirectories.

Bound: the check counts call sites, not calls, so a loop over one site counts once;
D4 keeps each hub step a site of its own so that a new hub step still raises the count.

Rationale: PATTERN-loom-core's background records that earlier one-run cuts did not hold, since hub steps came back.

### D8 — The change description states the figures and the rule map

The change description gives, per package and `boardtest`:

- its test lines, `wc -l` over its `*_test.go` files, before and after;
- its tier1 git calls before and after, each from a whole-package `lym gate test --tier 1 <package>` run,
  read from `lym gate report`'s `package_costs` tier 1 `latest`, whose `measured` time falls inside that run, which shows the run reached the package and was not a cached result;
- a map of each rule family to the table test or flow that now holds it, naming the top-level tests it absorbed.

The before figures are taken on the run's tree before its first test edit, and the after figures on its final tip.

Rationale: the entry's done-when asks for the figures, and the map is what shows that no rule is left untested.
`package_costs` is hub-wide and not kept per slug, so the `measured` time ties a `latest` row to the run that set it.

### D9 — PATTERN backgrounds keep naming live holders

A test that a PATTERN background names as the holder of its rule either keeps its name,
or the background's line is repointed, in the same change, to the row or flow that now holds the rule.
Known holders in scope: the tenting tests of `internal/creelengine/tenting_test.go` that `pattern/PATTERN-agent-addressing.md` and `pattern/PATTERN-tent-exits.md` name,
the intake test `pattern/PATTERN-tent-exits.md` names in `internal/boardcli/intake_test.go`,
and the daemon and broker tests `pattern/PATTERN-strand-broker.md` and `pattern/PATTERN-tent-git-writes.md` name.

Rationale: no guard checks these citations, so a deleted holder would leave a background claiming a test that no longer exists.
The overview lines in `PATTERN.md` do not change, so the change declares no PATTERN entry change.

## Constraints

- PATTERN-test-speed: each test names its tier through `tiergate.Require`, tier0 spawns nothing, and every run goes through `lym gate test`.
  A package whose cost rises past its baseline from a new broad flow states why with `lym gate baseline raise`; no package here has an entry in the gate config's budget exemptions.
- PATTERN-test-stand-ins: no new stand-in; a broad flow uses a standing fake only where the test it replaces already did, and git and hubs stay real.
- PATTERN-test-isolation: hub fixtures through `internal/hubforge`, never wrapped in a package's own fixture type.
- PATTERN-test-only-code: a production helper only deleted tests used goes too.
- Test economy (`contracts/stencils/loom/loom-fragment-test-economy.md`): a table row's expected value comes from a literal, never from the code under test.

## Auto-mode assumptions

- The entry's touches list is the scope, so `internal/slackcli` is out even though the title names Slack.
- `internal/boardengine/boardtest` counts as part of `internal/boardengine`, since it lies under it and its `TestSync` repeats the engine's sync test.
- `docs/benchmarks/test-redundancy.md` is a measurement report and is not regenerated; its sections for these packages keep the run they record.

## Open risks

None.

## Acceptance criteria

- D1: each moved rule is an unexported function of its own package, with a tier0 table test in an internal test file of that package whose expected values are literals.
- D2: each moved refusal's table rows assert its words and way forward from literals; `internal/slackcli` and every other importer build and pass with no edit.
- D3: each family D3 names has tier0 table rows, or D8's map records it as folded, with the reason.
- D4: Review: each package's flows share one rig file in its external test package, the per-file builders D4 names are gone, and the rig holds no hub or repository builder.
- D5: new tests' intents and tiers: the four `internal/boardengine` tier1 flows and its tier0 verb-family tests; `internal/boardcli`'s intake table flow (tier0); `internal/creelcli`'s single-hub `TestCreelCLI` with a daemon per step (tier1); one `internal/slackengine` flow per loop (tier0).
- D5: Review: `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` still asserts every behaviour `pattern/PATTERN-strand-broker.md` and `pattern/PATTERN-tent-git-writes.md` list for it.
- D6: Review: every deleted top-level test appears in D8's map under the family whose row or kept flow now holds its rule.
- D7: the four cap tests are tier0 and fail when the directory's builder call sites exceed the cap, and each cap equals the count the change leaves.
- D8: Review: the change description gives each package's and `boardtest`'s test lines and tier1 git calls before and after, from the runs and the `measured` times D8 names, and the per-family rule map.
- D9: Review: every test a PATTERN background names as a holder exists after the change, under the name the background gives.
- Every gate the run walks passes.

## Notes for the plan writer

- Hand each package to its own subagent in the plan's batches, as the entry asks; `boardtest` goes with `internal/boardengine`.
- `internal/fabricengine/broadrig_test.go` and the commits `836cd4121`, `762fdbfba` and `42172d7c2` are the model for the rig and the flows.
- `docs/research/no-fake-other-modules/mail-board.md` lists the standing fakes of these packages.
