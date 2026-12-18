```yaml
lens: fix-way-forward
outcome: reported
```

fix-way-forward: checked that each way forward the fix introduced can be carried out from the state it names.

**[MEDIUM] Decision record, D7: the second before run after a catch-up cannot be taken from the part's own tree**
- **Changed text:** "A catch-up of the part's branch onto its parent moves that base, so the part takes the before run again on the new base; both runs then differ only by the part's own change."
- **Summary:** After a catch-up, the part's tree already holds its own change. A run on the new base without that change needs a second checkout or a temporary revert of the change. D7 names neither.
- **Evidence:**
  - `lym gate test --help` shows the gate runs the tests in the working tree. It has no flag that runs them at another commit; `--base` only sets the diff scope.
  - The same D7 sentence says the before run is taken "ahead of the part's first change". That is the only point where the working tree is the base.
  - The fixer instructions treat a second checkout as something a run does not make. Nothing in the record authorizes one for a part.

**[MEDIUM] Decision record, D8: the builder-cap test does not print the count the part must read**
- **Changed text:** "so part 1 reads it from the builder-cap test before it adds a registration."
- **Summary:** The test reports the count only when it is over the cap, so a run at or under the cap passes silently.
- **Evidence:** `internal/testkit/scankit/buildercalls.go:90-91` reads `if total &lt;= limit { return }`. The count shows only in the failure message at lines 98-99. If the count is at or under 66 today, part 1 cannot read it from the test as written.

No throwaway repositories were created.

Tool calls:
- `lym gate test --help`: my context did not show the gate's flags, and I needed to know whether `--no-carry` exists (it does) and whether any flag runs at another commit (none does).
