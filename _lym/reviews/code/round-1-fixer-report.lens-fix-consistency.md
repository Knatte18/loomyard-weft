```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the fix change set (F1–F4, F6, F7) against its surroundings.

1. **MEDIUM** — `role-autonomy.md`, Releasing every other note, "A task in any other project is released only through that project": the Triage of bug notes section above it was left as it was.
   - Triage keeps its bundle "in the project of the kept note, or the project the hub's board rules name for bundled fixes", then says "Then release it", which releases that project member on its own.
   - Both sections can target the same bundled-fixes project, so one member is released alone by triage and only through the whole project here. This is the two-ways handling F3 raised.
   - `_lym/landing/summary.md`'s Design decisions states "A task inside a project is released only with its project, by the orch under `full`" without qualification, which triage contradicts.

2. **MEDIUM** — same section, "each task the pass made or took for release before it" together with "until then the whole project waits": a task taken for release can sit in a project that then waits, because another member does not qualify.
   - A later task sharing a module label names it in `depends_on`, is released, and waits behind a draft with no end in sight.
   - That is the outcome the new exception ("a wait that leads … to an entry that itself waits on something outside lym") is written to prevent.
   - The chaining rule leaves out only tasks that already wait on the new one.

3. **LOW** — same section, the outside-wait bullets: "Leave a note that waits on something outside lym" covers only notes, but the new exception ends "such a draft task stays draft".
   - A draft task that depends on an outside-waiting entry therefore stays draft, while a draft task that itself waits on a credential or another machine has no bullet leaving it. The opening says to "release every draft task, leaving only what the two sections below leave waiting".
   - "Release the project once each of those members qualifies under this section" inherits the same gap.

4. **LOW** — `role-autonomy.md`'s research-cap bullet against `board-policy.md`'s bench bullet: the policy's cap includes "one or two inputs unless the operator names more". The new bullet and the added policy sentence ("releases one whose body states that cap without the operator's approval") ask only for numbers. A body naming many inputs that the operator never named would pass the orch's check.

The glossary's task entry and the `orch-role.md` F7 line agree with the change. `raddlefile.go`'s "draft until the operator releases it" notice (`internal/loomshed/raddlefile.go:640`) is untouched code text that `full` now overrides for those drafts. I note it only, as the change did not make that string.

Tool calls (2 of 6):
- `sed -n 11p internal/heddleengine/glossary.md`: read the glossary's task entry, which my context had only as a grep hit without its text.
- `grep` for release statements across `internal`, `contracts` and `plugins`: looked for unchanged twins elsewhere, which my context had not searched.

I created no throwaway repositories.
