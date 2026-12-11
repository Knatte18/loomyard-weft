# Orch session title is lym's skill-load launch prompt, not the strand name

`session-title-strand-name` · Task · bug, shuttle, claude, orch · running · Code-Burler-Review

Imported from [issue #442](https://github.com/Knatte18/loomyard/issues/442).

Seen: in a hub's prime orch session, Claude Code's session title showed the first line of lym's launch prompt, 'Load these skills now, all in this one turn, with one Skill tool call each, in this order: scribe:pr...', instead of the strand name '<shortname>:orch'. The operator noticed it after the orch had relaunched itself through 'lym claude account set <letter>' in the prime, which resumes the session on the new account; the first launch prompt was the same text, so the title may have come from either launch. Workaround: the operator typed '/rename <shortname>:orch' in the session. Expected: lym names every session it launches by its strand name (orch, beam orch, run agents), at the first launch and on every relaunch or resume, so the operator never sees the launch prompt as the title.