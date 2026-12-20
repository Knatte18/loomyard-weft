# Gate fixer reply

Blocked: the failure is not fixable in code.
No source changed and nothing was committed; the worktree is clean.

## Left

- `lym gate test --gate darn-write` exits 1 with `the call's host is farm, and no listed peer can take tier0: the peer septim: no farm is connected to the farm listener`.
  I ran it twice (2026-12-20, about 12:00 and 12:01 +01:00), with the same error both times.
  Each run reported that it had started the farm's server over SSH and that no farm had dialled back.
  `lym gate status` shows `farms: []` and `up: false`.
- The runs started no test binaries: tier1 was carried from an earlier pass of this tree, and tier5 had an empty scope.

## Way forward

Someone with access to the farm machine reads its server start log and runs `lym farm --probe` there to find why the server does not dial in.
Once `lym gate status` shows a connected farm, run the gate again.
