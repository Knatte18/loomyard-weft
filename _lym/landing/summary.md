# lym area show prints the closed area's contract

The closed area's rules were spread over design records and the area's ruleset file.
Nobody pitching the area to an outside reader could point at one place that says what a process inside may touch and what it reaches outside.
`lym area show` now prints that contract, and `docs/area-contract.md` states it for a reader who has never used lym.

## What changes

- `lym area show` gains a `contract` field, computed from the same `areaengine.Ruleset` the area enforces, so no list is kept by hand beside it.
  - **Inside:** the paths a process may read, execute and write, and the directories where it may make its own sockets.
  - **Outside:** each host exit by verb with what the supervisor does for it, each unix socket it may connect to, the network (open) and its signal reach.
- The contract comes twice: `contract.hub` for the hub's domain, and `contract.session` for one worktree's narrowed session.
  The new `--task <worktree>` flag names that worktree by its directory under the hub root.
  Without it the session contract names the worktree `<task>`.
- `areaengine.ContractOf` turns a rule list into a `Contract`.
  Each path lands once, under the widest of write, execute and read it grants; a connect grant also lands in `Connect`.
- `docs/area-contract.md` is new and `docs/overview.md` links to it.
  The module docs of `areaengine` and `areacli` mention the contract.

## Design decisions

- The contract is computed when the command runs, from the area file and the machine.
  A running area keeps the ruleset it started with until it restarts; the verb's help and the doc page say so.
- `show` never reads inside the hub.
  The session's git directories and the area's run directory are therefore named in angle brackets, as stand-ins, not resolved paths.
  The farm directory is named whether or not it exists, though a session is granted it only once it does.
- Every recorded anchor marker reads as absent while locating the session's worktree,
  because a process inside the area writes under the hub and a read of a marker there could follow a link out of it.
- `--task` is refused when it is not one path element, or when it names a records sibling or the Bolt checkout, since neither is a task worktree.
- Host exits are a fixed list in `areaengine/contract.go`; `attach-scope` is left out because every process inside carries a seccomp filter that refuses it.
  Network is stated as open because the ruleset handles no Landlock network right and the seccomp filter adds no connect rule.

## To check by hand

- `internal/areacli/area_test.go` runs `lym area show --task linked` through the test rig against a hub it builds,
  with the records worktree's anchor marker linked to a secret file, and fails when the output holds the secret.
  Confirm that the test covers the boundary `describeSession` keeps by reading anchor markers as absent.
- The tests run `lym area show` against a hub the rig builds, not against a real hub of the machine.
- Read `docs/area-contract.md` once as a reader new to lym.

## Merge danger

**Door:** two-way
**Blast radius:** areacli
