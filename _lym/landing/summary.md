# Record the tenter trial on the sandbox hub lyt, red at step 3

Adds `docs/research/area-trial-lyt.md`, the report of a step-by-step trial of agents started under `lym tenter` on the sandbox hub `lyt`,
and its entry in `docs/research/README.md`.
The trial tries the setup before any real hub turns `shuttle.tenting` on, so a fault the tests miss does not stop a real hub's agents.
The change is documentation only; no code changes.

## Result

- Step 1, way out first, is green: with `shuttle.tenting` off again, the next agent started unconfined.
- Step 2, start, is green with a fault.
  Tented agents ran under `lym tenter`, but tented starts often fail with `the provider never became ready`,
  because the session's process is read as gone.
  The report's process-chain, environment and seccomp claims rest on an earlier session's mail, not on a fresh read.
- Step 3, two runs, is red.
  A tented agent's `lym gate test --gate darn-write ./services/api` was refused before any test:
  `tenter refused the start: this start is nested in another tenter start`.
  The refusal cites the `account` grant, which covers a token file of the trusted route `anthropic` with write.
  The small rename task that landed did so from an unconfined session, so it shows nothing about a tented landing.
  The farm-gated run landed, and its `darn-write` tier passed 16 of 16 discovered tests on host `septim`.
- Steps 4 to 7 are not run.
  The trial was set to stop at the first red step and to file at most six `lyt` tasks; step 3 is red and all six were filed.
  The stop was not kept to the letter: step 8 only reads a file and ran after the red step, and the report says so.
  A second trial covers steps 4 to 7 once the gate refusal is fixed.
- Step 8, hosts, is green: the proxy's events file lists only the `anthropic` route, with no refusals.
  The file covers every agent on the machine under `lym-agent`, not `lyt` alone.
  The list was mailed to `ten:orch`.

The README entry marks the study open, since nothing has yet acted on it.
The README statement that agents under tenter are supported is not added, as not every step is green.

## Design decisions

- The report separates what the trial saw from what rests on earlier records.
  Where a claim comes from a session's mail or a trace file instead of a fresh read, the report says so.
- The report lists its faults as findings that ask for a decision, so each can become a task of its own.

## To check by hand

- Gate under tenter: a tented `lym gate test` is refused for the nested start and the `account` write grant.
  Until fixed, no tented agent can run a local gate tier.
- Idle tented session: mail posted to an idle tented session was never read, and the cause is not established.
  The probe task of step 4 sat idle for this reason and ran none of its probes.
- Tented start failure: whether a task already exists for the `the provider never became ready` start failure is unverified.
- Brokered Bolt writes not checked: no board write from inside a tent was seen committing and pushing,
  no records pull was seen landing, and `runHostRecordsPull` was not seen refusing a diverged Bolt or one with no upstream.
- Steps 4 to 7 not run: no claim is made about reads or writes outside an agent's grants, creel posts from a tent, or run time with the switch on and off.
- The report's step 2 claims about seccomp, `LYM_TENTED=1` and the process chain were not read again in this trial.
- A `lym reed attach --help` call boots the hub's reed session and execs `tmux attach` instead of printing help.

## Merge danger

**Door:** two-way
**Blast radius:** docs
