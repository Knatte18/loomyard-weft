# Cap a flood of untrusted issues at intake

Intake keeps an issue that an untrusted account wrote to off the board until the operator vets it,
but nothing capped how many such issues it handled.
Every timed intake listed all open issues, fetched each one's comments,
started the intake agent with every waiting issue's number in its prompt,
and named every waiting issue in the lines to the orch.
A flood of thousands of outside issues would slow each intake, fill the agent's prompt and spend GitHub API calls every interval.

What changes:

- `lym board intake start` starts no agent, trusted issues included, when more issues wait for vetting than one intake takes (`intakeagent.FloodThreshold`, 20).
  It then prints `"flood":true`, only the first five waiting issues under `"waiting"`, and a `"waiting_summary"` such as `21 issues, the first #1, #2, #3, #4, #5`.
  Issues the payload leaves out, such as those already named as waiting, do not count toward the threshold.
  Every output of the verb now carries `"waiting_summary"`.
- The autonomy module's intake timer mails the orch one line for a flood, by count and first numbers, and no other until a listing finds no flood.
- The `[dobby intake]` line and the timer's waiting line name waiting issues by count and first numbers (`intakeagent.WaitingSummary`), never as a whole list.
- `hubissues.ReadOpenIssues` fetches no comments of an issue an untrusted account opened, since that issue reads untrusted whatever its comments say.
  A flood of outside issues so costs only the listing's pages.
- The orch's intake role text and the autonomy intake kind text tell the orch how to report a flood to the operator; `docs/overview.md` says the same.

Design decisions:

- The threshold is a named constant, not a config key: no hub has asked to tune it, and a key would need a config layer, docs and a move table for a number no one sets.
- The cap counts the issues the listing would name as waiting, after the payload's leave-outs.
  The timer leaves out issues it has already named, so a slow trickle of outside issues is named in batches and never stalls intake;
  only a burst of more than the threshold within one interval is a flood.
  A start by hand passes no leave-outs, so there a standing backlog above the threshold stays a flood until the operator vets or closes enough of it.
- During a flood the trusted issues wait too, as asked: a flood costs one notice and no agent run.
- Below the threshold `"waiting"` still lists every waiting issue, at most 20, since the timer's memory of named issues relies on it.
  The agent's prompt still lists the waiting issues it reports on, now bounded by the same threshold.

## Merge danger

**Door:** two-way
**Blast radius:** intake
