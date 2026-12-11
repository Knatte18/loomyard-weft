# Record findings on the launch prompt showing as a session title

This lands no code change.
It records the findings on a report that a prime orch session's Claude Code title showed the first line of the launch prompt
("Load these skills now, ...") instead of the strand name `<shortname>:orch`.
The title was seen after an account switch had resumed the session,
and the first launch used the same prompt, so either launch could have produced it.

Refs #442. The reported title was not reproduced and nothing here fixes it, so the issue is not closed automatically.

## Findings

- Every Claude launch and resume passes `--name` with the strand name.
  A Codex launch passes no name.
- Every orch transcript checked carries `<shortname>:orch` from its first launch through its resumes,
  and no transcript found has the skill-load text as its title.
- reed's name watchdog repairs a Claude session name that drifts. It does not repair a Codex session's name.
- With `orch.remote_control` on (it is off by default), a Claude orch launch or resume also passes `--remote-control`
  with the name formed from `orch.remote_control_name`.
  The RC button and `orch rc-on` name an agent's Remote Control session the same way.

No defect behind the reported title was found, and a change without a reproducible fault would be guesswork.
If the title shows up again, `/rename <shortname>:orch` in the session works around it.

## To check by hand

- Where the reported title came from is not established.
  If it shows up again, note which display shows it, whether Remote Control was on for the session,
  and how it was turned on: by the setting, the RC button, `orch rc-on`, or another way.

## Merge danger

**Door:** two-way
**Blast radius:** none
