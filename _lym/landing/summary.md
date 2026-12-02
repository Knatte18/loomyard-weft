# Board: list a project's members; refuse removing one with open members

No board verb said what a project holds.
`list` had no project filter, its `--text` listing showed no project, and `get` on a project did not list its members,
so a caller fell back to text searches over the JSON, which can miss members.
A project's `order` field is no full answer either, since membership is set by each entry's `project` field.

## What changes

- `lym board get <project>` carries `members` in its envelope:
  `open` holds the members not done and `done` the done ones, each as handle, slug, kind and status, in README order.
  Both lists print as arrays, so an empty project reads as `{"open":[],"done":[]}`.
  An entry that is not a project carries no `members` key.
- `lym board list --project <slug>` keeps only the entries whose `project` is that slug, open and done, in JSON and in `--text`.
  `--project root` keeps the entries under no project.
  A slug that names no project entry is refused, naming `root` and `lym board list --text` as the way forward.
  The filter combines with `--label` and `--sort`, and leaves out the P0 root row, as `--label` does.
- Every listed entry carries `project` in the `list` and `find` JSON, absent for an entry under no project.
  The `--text` listing of both verbs shows it as a `project <slug>` column after the labels,
  left out when no listed entry has a project.
- A write that removes a project is refused while an entry it leaves, not done, names the project.
  The refusal names each such member by handle and slug, and names the way forward:
  move it to another project, or out of every project with `"project":""`, or remove it, then remove the project.
  A done member does not hold the removal back and keeps its `project` field, as before.
  The rule sits in the project write rules every board write runs,
  so `remove` and a `merge` whose `remove_slugs` names the project both meet it.
  Prune already keeps a done project that a surviving entry names, so it never meets the refusal.

## Design decisions

- Membership is read from each entry's `project` field alone, never from the project's `order`.
- `get` lists the direct members only; a member that is itself a project is listed, but not its own members.
- `root` as the root's name follows the P0 row's slug and the `parent_beam` value already printed for the prime.
- `Board.ListMembersBrief` is a new engine read beside `ListTasksBrief`.
  `ListTasksBrief` keeps its signature, so its callers are untouched.

## Tests

- `internal/boardengine/project_test.go`'s `TestProjectMembers` pins the member listing of a project, of the root and of an empty project.
  It also pins the refusal of a name that is no project or not a project,
  and that removing a project is refused naming each open member, then passes once every member is done.
- `internal/boardcli`'s new `stepProjectMembers` step of `TestCLI` drives `get`, `list --project` in JSON and `--text`,
  the project column, the refusal of an unknown project, and `remove` refused and then accepted.

## Merge danger

**Door:** two-way
**Blast radius:** board
