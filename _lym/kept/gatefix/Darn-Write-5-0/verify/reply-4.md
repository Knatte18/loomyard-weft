# Gate fixer reply: blocked, nothing fixed

**Left: no farm is connected to take the gate run.**
The report shows no code failure.
The call stopped before any test ran: `the peer septim: no farm is connected to the farm listener`.

- `lym gate test --gate darn-guards`, run twice, failed the same way on tier0.
- `lym gate test --gate darn-write` failed the same way on tier1, so neither gate has judged the tree.
- Each call began a start of the farm's server over SSH, and no farm had dialled in when the call failed.
  `lym gate status` afterwards is not re-read; its reading before the runs was `farm.up: false`, `no farm is connected`.

No source change and no commit; `git status --short` is empty.

**For the parent:** bring the farm on `septim` back before the gate runs again.
`lym gate status` says a farm connects once its server starts (`lym gate farm start`),
and that a failed start probe is named in the start's log on the farm machine, where `lym farm --probe` lists every cause.
