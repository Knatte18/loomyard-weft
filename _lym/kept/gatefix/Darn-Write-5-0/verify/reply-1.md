# Gate fixer reply

Fixed every finding the report lists, all comment line breaks in `internal/fabricengine`.
Each flagged comment was reworded or re-broken so its lines end at a sentence or clause boundary and stay under the length limit.
Only comment lines changed.
Some comments gained sentences or semicolon-separated lists where joining the lines would have passed the length limit.
One of them, on `MergeUntrackedFiles`, also had a comma where a period belonged.

Left unfixed: none.

Commit: `761bfa1aa` `fix: break fabricengine comment lines at sentence and clause boundaries`.

Checks:

- `lym loom lint-comments --base 80ad14428`: ok.
- `lym gate test --gate darn-write`: exit 0, no failed tests.
  It skipped the tests its output names as outside this key's `//lym:only` markers.
