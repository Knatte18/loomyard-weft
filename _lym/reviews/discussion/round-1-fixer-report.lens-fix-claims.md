```yaml
lens: fix-claims
outcome: reported
```

Task: check that each bound, behaviour and code fact the fix added or rewrote holds against the code at HEAD (fix-claims lens).

**MEDIUM — D5, the seven-day read of the `AUTONOMY` mailbox.** The changed text says "A run's post an older binary still sends to `AUTONOMY` … The run relay reads the mailbox for seven days after the last taken-over entry is gone, so a run an older binary drives still reaches it". It also says "The autonomy module writes no tick record at the old path `autonomy/tick.json`".
- The two claims contradict each other. An older binary routes a run's post to `AUTONOMY` only while that tick record is fresh, so once no tick record is written, it sends the post straight to the orch.
- The seven-day read therefore never catches such a post, and the stated reason for it does not hold.
- Evidence: `internal/orchroute/runpost.go:129-130` reads `autonomyengine.ReadTick(...)` and falls through when the record is `!found || !tick.FreshAt(now)`; `internal/autonomyengine/paths.go:31` sets `tickFileName = "tick.json"`.

**MEDIUM — D6, which caller name the module's children run under.** The changed text says children run under "`<shortname>:AUTONOMY`" and "The board reads that name as no run agent, no orch and not the operator".
- That holds only for the unscoped name.
- On a beam worktree the module's own sender is the scoped program `<shortname>:<slug>:AUTONOMY` (`internal/autonomyengine/paths.go:42-43` builds it through `agentname.FormatScopedProgram(shortname, beamSlug, ProgramName)`).
- `boardengine.IsRunAgentSession` (`internal/boardengine/taskguard.go:17-19`) returns true for any parsed name with a non-empty `Slug` and a role other than orch. If `agentname.Parse` puts the beam slug in `Slug` for a scoped program, a child running under the scoped name is judged a run agent.
- Unverified: whether `agentname.Parse` sets `Slug` for a scoped program; I had no call left to read it. The record should state that children always run under the unscoped name, or state how the board judges the scoped one.

**LOW — D5, messages left to the fallback sweep.** The changed text says "after that, creel's fallback sweep moves such a post to the orch" and "a message there that answers no taken-over original and is no run's post is left to the fallback sweep".
- The sweep moves only a message that carries a fallback (`isFallbackCandidate`, `internal/creelengine/fallback.go:65`).
- Unverified: whether a run's post to `AUTONOMY`, or an orch's reply to a module mail, carries one. If it does not, the message stays in the mailbox and no one reads it.

**LOW — D10, the prime's local file.** The changed text says "the notice flags it with the `lym config` command that sets `halts` there". The finding (F9) asked for the command, and the text does not name it, so the step cannot be carried out from the record as written.

These claims hold:
- Of the folded rows, only `task-from-note` takes an override today: its cells are operator/orch, while the darn, motif and triage-agent rows read `lym` or `none` (`internal/stopclass/actions.go:320-574` and `cells.go:145-164`).
- No sweep line goes out at `halts` today: `sweepTakes` needs `darn-from-note` to answer `lym`, and that row reads `operator` at `halts` (`triage.go:368`).
- An unread level reads no cell override: `Decide` returns `row.unread` before it reads one (`actions.go:611-612`).
- `queue-move` and `set-capacity` carry `reports: true`, which backs the claim that the orch reports them in its pane.
- The knock-off posts first and sends the line to the orch unless `reach.ButtonOn` reads (`knockoff.go:659-682`).
- `ApplyAutonomy` forces `judge_interactive` off (`driftengine/config.go:120-125`).
- The Bouncer's auto-accept comes from a setting, not a level (`shedrecipe/entries_bouncer.go:146`).
- The template comment on `orch_wake_batched` scopes it to `beam.autonomy full` (`dobbyengine/template.yaml:21`).

Throwaway repositories created: none.

Calls made:
1. `sweepTakes` (only partly shown), `AllowedOverrides` and the first `Decide` grep: to check the override, sweep and unread-level claims.
2. `sweepTakes`, `Decide` and the cells of the folded rows in `actions.go`: the first call missed the method and `Decide`.
3. `agentname`, `orchroute` and the Bouncer: to check the sender name, the tick-record routing and the clean-round accept.
4. `autonomyengine.Sender` and the Bouncer's budget comments: call 3 found no sender name and no Bouncer lines.
5. The Bouncer's `AutoAccept` and `LiveRed` docs: to check that the Bouncer accepts a clean round at every level.
6. Where `autoAccept` comes from in `shedrecipe`: to check that a setting gates it, not the level.
