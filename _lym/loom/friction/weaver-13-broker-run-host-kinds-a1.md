# Implementing card 14's in-tent routing of the merge steps

The card has `fabriccli` import `creelcli` for the broker dial and states that `creelcli` does not import `fabriccli`.
`creelcli`'s tests do, through `hubforge`, so the import closed a test cycle that `PATTERN-test-isolation` forbids.
Card 14's own gate passed, since it builds no `creelcli` test; the cycle showed only at card 17's gate.

The card gates also run no tier2, so card 17's test needed a separate `--tier 2 --host local` run;
on the farm host it skips, because tenter cannot write its approval store there.
