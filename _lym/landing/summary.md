# Say what a cost finding, tier refusal and plan check rest on

Three gate outputs left an agent to work out, with an extra run, what the output could have said.

Closes #519
Closes #516
Closes #532

## Cost findings

- A cost finding now names, for each rise, the tier, machine, landing commit and day its baseline was measured at,
  and what the newest landing measured of the same figure.
  A CPU time is compared only with a landing measured on the same machine.
- When no such figure is recorded, the finding says how the parent branch's session measures one.
- The baseline record gains `counts_source`, `cpu_source` and `landed`.
  `lym gate report` shows them inside each baseline.

## Tiers that take no targets

- The refusal of explicit targets already offered a filter after `--`.
  For a `vstest` tier it now also gives `--logger "console;verbosity=detailed"`,
  which prints a passing test's own output.
- `lym gate test --help` states both rules.
  To stay within the help text's size cap, it loses one example, the line on `--wait`, which the flag's own help covers,
  and the reason for re-running a call in a turn of its own.

## Plan check

- `lym loom validate-plan` waits for a gate slot up to the keep-warm cap of the calling role, 250 seconds by default,
  instead of one minute.
- When the type load fails, for want of a slot or for any other cause,
  the result holds an informational `reference-scan-only` finding.
  It names the cause and says that the weaker import-path scan judged
  `caller-uncovered` and `delete-before-reference`.
  It never blocks a plan, and it appears also when the scan found nothing.

## Design decisions

- The type load still takes a slot, since every gate build or test must hold one.
- The longer wait applies to the index `lym loom` builds for its own plan checks.
  The Webster and Weaver indexes keep the one-minute wait, and they report the new finding too.
- There is no new flag for passing tests' output: the words go to the test runner, and the refusal and help now give them.
- Baselines recorded before this change name no source.
  Until a landing measures the package again, a finding names the landing that last lowered the figure, if any,
  or says that the record names none.

## Merge danger

**Door:** two-way
**Blast radius:** gate
