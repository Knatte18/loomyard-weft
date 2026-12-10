# Restart running LLM sessions under tenter when tenting turns on, and back when it turns off

`tenting-restarts-sessions` · Note · enhancement, shuttle, reed

Depends on: [`tenter-wraps-each-agent`](design-tenter-wraps-each-agent.md)

The config key `tenting` chooses whether lym starts LLM sessions and gate test runs under tenter.
Today a change of the key applies only to sessions started after it.

Idea: when `tenting` turns on, lym stops each running LLM session that runs without tenter, the orch included,
and starts it again under tenter with `--resume <session id>`.
When it turns off, lym does the same the other way.
A session in the middle of a turn is restarted only once the turn ends.
