# Support log — claude-accounts-design

## Interview

### Turn 1 — exploration (autonomous; no operator)

Read the board entry, the project `claude-accounts`, the note `account-number-same-login` and the peers (none touching accounts).
Four research subagents mapped today's account code:
the row per worktree and the `auto` pick in `claudeengine`, `CLAUDE_CONFIG_DIR` set or unset per launch line,
usage records per hub under the hub's `.lym`, the orch launch path in `orchcli` with reed replaying a stored line on a rebuild,
the board's account cells and Settings rows, the desktop launchers, and dobby's start checks.
Facts that settled design points:

- beam.account's template default is `default`, which is why the prime's orch ran on `~/.claude`.
- Every orch launch through `orchcli` already builds a fresh line with the resolved account; only reed's rebuild from the stored line keeps an old one (D12).
- The machine layer is per hub; the only machine-wide lym state is the hub registry under the per-user state directory (D2, D6).
- The status line command is lym's own, written into each launch's settings, so the kind and launch can ride on it without relying on Claude Code's payload fields (D7).
- No reconcile writes a machine file, so a letter map seeded by a migration is impossible; a positional default needs none (D3).
- On 2026-12-01 five runs burned about 0.16 points a minute each; the forecast would have admitted no further run an hour into the window (D8).

### Turn 2 — design picks (autonomous)

Every question was settled by an auto-pick; see the Question ledger.

### Turn 3 — lens review

Every lens returned a report.

- interactions 1, walkthrough 1 (seven_day projection blocks every start): fixed, D8's horizon is capped at five hours.
- interactions 2 (reservations missing from a measured forecast): fixed, D8's burn adds open reservations.
- interactions 3, bound-breaker 6, walkthrough 3 (reservation not linked to its launch or account): fixed, D10's reservation carries an id and account to the run's first launch, which D9 honours.
- interactions 4 (moving the orch's account moves untouched tasks): fixed, D13 writes the tasks' previous account into an unset task_account first.
- interactions 5, existing-paths BLOCKING 2 (auto orch relaunched on every beam-up): fixed, D12 checks usability for `auto` and equality only for a letter.
- interactions 6, existing-paths BLOCKING 1, bound-breaker 5 (resume rule against the usage-limit switch): fixed, D9 makes the usage-limit relaunch the one resume that moves, by the pick with the blocked account excluded.
- interactions 7 (login refused on an account with no login): fixed, D4's login skips the login check.
- interactions 8, bound-breaker 4, walkthrough 2 (legacy number refused before the walk): fixed, D1's legacy letter counts as listed.
- interactions 9 (retired-key criterion named the hub file): fixed, the criterion names the machine file.
- interactions 10, walkthrough 4 (no-hub pick set): fixed, D1 and D9 name every registered number.
- interactions 11 (rename in `run_settings` is a no-op): fixed, dropped.
- existing-paths MEDIUM 1 (pre-upgrade status line calls and `default`): fixed, D7 states both.
- existing-paths MEDIUM 2 (load-time migration writes the retired key): fixed, D2 redirects it to the registry and drops the per-hub usage seed.
- existing-paths MEDIUM 3 (block writer stays per hub): fixed, D6 names every writer.
- existing-paths MEDIUM 4 (creation pick and row readers, `launchConfigDir`): fixed, D9 has resumes and transcript lookups read the run's record and the creation step only check.
- existing-paths LOW (validators refuse letters): fixed, D1 says every validator takes the forms, without listing sites.
- bound-breaker 1 BLOCKING (refresh cycle is no relaunch): fixed, D13 uses D12's resume relaunch.
- bound-breaker 2 (refresh and distill keep their process): fixed, D12 states it.
- bound-breaker 3 (account directory resolving to `~/.claude`): fixed, D1 keeps the unset and D2 refuses to register such a directory.
- bound-breaker 7 (sessions neither active nor reserved): fixed, stated in D10's bound.
- bound-breaker 8 (block lost at upgrade): fixed, D6 reads a per-hub block still ahead.
- bound-breaker 9 (empty registry re-seeds): fixed, D2 says an empty record is present.
- board-scope 1 (hand-set task row): fixed, D9 and D11 make it a pin over the chain.
- board-scope 2 (model missing from the rate key): fixed, D8 keys by kind and model.
- board-scope 3 (pacing switch and rate span as keys): fixed, D8 adds Machine keys for the switch, target and span.
- board-scope 4 (departure from the Idea's key): fixed, D2's rationale says it.
- board-scope 5 (T7 skew): fixed, named in Open risks; at round 2 the parent's decision ordered the letter-writing code parts after it, and the Open risks line went.
- walkthrough 5 (several accounts per task): fixed, D14's rationale names the latest session's account.
- leanness 1, 2: fixed, the background change sits in D11 and the glossary line in D3.
- leanness 3, 4, 5, 6, 8, 9, 10, 11, 13: fixed, cut or folded.
- leanness 7: fixed, the payload claim kept only in D7.
- leanness 12: fixed in part, D1's two bullets and D2's two bullets merged; the rest stay one broad test per decision.

## Rejected alternatives

- Keep `default` beside the numbers: rejected by the operator's decision that only numbered accounts are logged in.
- Register accounts per hub in the machine layer, as today: an account is the machine's, and two hubs would disagree on one account's registration and launcher.
- Discover accounts from the `~/.claude-account<n>` directories alone, with no registry: unregistering would then mean deleting a login; the directories only seed the registry once.
- Seed the letter map by migration into the machine file: no reconcile may write a machine file; the positional default gives the same result.
- Keep per-window thresholds beside the forecast: the operator rejected hard thresholds as black and white.
- Attribute account use to sessions by their transcript token counts: tokens weigh differently against the limits by model and cache, and the equal share per sample needs no such conversion.
- Rely on the status line payload's `session_id` and `model`: lym's own command line carries the launch and kind, so no payload field beyond `rate_limits` and `transcript_path` is needed.
- Pace at each session launch, holding a running run's next row: a run stopped halfway costs more than one never started.
- Make the target and the rate span named constants: the entry asks for the switch and the rate span as config keys; per-hub Machine keys may diverge between hubs, which each hub's own admissions tolerate.
- Project the seven-day window to its reset: any measurable burn over days passes the target and stops every start.
- Give a plain project a task_account: a project has no orch, so its `account` already means its tasks' account.
- A separate `lym orch account` verb: `lym claude account set` already names the account verb, and run in the prime or a beam it has only one meaning.

## Review rounds

_No rounds yet._

## Question ledger

- Q1 resolved (auto-pick): what replaces `default`? `auto` as the template default, legacy `default` reads as `auto` and is renamed by the walk.
- Q2 resolved (auto-pick, revised at round 1 review): where do machine-wide registrations live? A record in its own directory under the per-user lym state directory, a sibling of the hubs directory, seeded once from the account directories.
- Q3 resolved (auto-pick, revised at round 2 review): where do letters and the map live? Letters in the hub's tracked default claude config, unset by default, so every letter whose number the registry holds counts; the map as a Machine key in the hub's machine layer, a missing letter mapping to its position.
- Q4 resolved (auto-pick, revised at lens review): how are old numbers migrated? Read as the positional letter at load, renamed by `hubreconcile`'s walk in beam.yaml files and entries' `account` fields.
- Q5 resolved (auto-pick): does register create the account directory? Yes, with the three shared links, each only when absent.
- Q6 resolved (auto-pick, revised at lens review and round 1 review): how is a rate measured per kind? Equal share of each sample's rise among active launches; a key's summed share over the rate span divided by its active time there, keyed by kind and model, then kind, then the account, the first key with the minimum active time used.
- Q7 resolved (auto-pick, revised at lens review): what is the target? claude.pacing.target, default 85%, beside claude.pacing.enabled and claude.pacing.rate_span, Machine keys.
- Q8 resolved (auto-pick, revised at round 1 review): what does a cold account admit? One whose keys all lack the minimum active time admits at most two active sessions or reservations, and only while the forecast stays under the target.
- Q9 resolved (auto-pick): where does pacing hold work? Only at dobby's run start; a running run's sessions take the best account and never wait on a forecast.
- Q10 resolved (auto-pick, revised at round 1 review): how does the pick order accounts? Admitting accounts by soonest seven_day reset, an account with no seven_day reading after those with one, then most five_hour room, then first letter.
- Q11 resolved (auto-pick): does task_account reach an orch or a plain project? Neither.
- Q12 resolved (auto-pick, revised at lens review): how does a rebuilt orch reach its account? Beam-up checks the launched account, equality under a letter and usability under `auto`, and relaunches with a resume on a failed check.
- Q13 resolved (auto-pick): which verb moves a running orch? `lym claude account set` run in the prime or a beam.
- Q14 resolved (auto-pick, revised at lens review): is pacing switchable? Yes, claude.pacing.enabled; the hub's run caps also hold starts by hand.
- Q15 resolved (auto-pick, lens review): which horizon does the forecast project over? The hours to each window's reset, capped at five.
- Q16 resolved (auto-pick, lens review, revised at round 1 review): which resume moves accounts? The usage-limit relaunch, by the pick with the blocked account excluded, the orch relaunches of D12 and D13, and the relaunch of a run recorded on `default` or an unregistered number.
