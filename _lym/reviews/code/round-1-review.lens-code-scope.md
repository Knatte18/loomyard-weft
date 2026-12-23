```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the board entry's goal points and back.

**Changes → decisions** (the record holds no `Added after Discussion` entries)

| Change | Traces to |
|---|---|
| `languages.yaml`: Python and TypeScript rows | Presets |
| `configcli/preset_test.go` | Presets ("update the tests that pin those lists") |
| `languageconfig/reinterpret.go`, its `configreg.go` row, `languageconfig/doc.go` | Hub configs |
| `ensure_integration_test.go`: marker, fixture, assertions | Hub configs; Done when 2 |
| `languageconfig/template.yaml` comment | Template |
| `python-hub.md`, `typescript-hub.md`, `skills.md`, `code-comment-conventions.md` | Docs. The "Comments" to "Docstrings" section edits are forced: scribe's `code-quality` now holds those rules there. |
| `loom-fragment-test-economy.md` | Test economy |
| `agentconfig/template.yaml`: `discussion` gains `scribe:testing` | Forced by Test economy: the discussion brief includes the fragment, which now leaves its general rules to that skill |
| `pattern/PATTERN-test-speed.md` | Forced by Test economy: it said the full rule stands in the stencil |
| Fixture names in the agentconfig, landingshed, loomcli, samplerengine, claudeengine and webstercli tests | Done when 1 |

No change traces to none.

**Decisions → changes**

- **Presets:** built. Both rows name `-code` and `-testing`, and no `-build`.
- **Hub configs:** built. It renames, drops `-build` and lists a new name once. How it handles other file shapes belongs to code-correctness.
- **Template:** built. The condition "if it does so for other keys" is not met: a hub's `language.yaml` is a sparse base that reconcile prunes but never fills (`internal/configsync/configsync.go:5-7`). Leaving the old comment's build-skill sentence in place is therefore within scope, and the change description says so.
- **Docs:** all four built. `docs/research` and `testdata` are untouched.
- **Test economy:** built, apart from finding 1.
- **Done when 1:** met. A tracked-file search outside `docs/research` finds only `reinterpret.go`, `ensure_integration_test.go` and two `testdata` corpus files.
- **Done when 2:** built. The stale-hub walk asserts the new list and that the second walk lands no commit. I did not run it.

**Findings**

1. **LOW, `scope`**, `contracts/stencils/loom/loom-fragment-test-economy.md:14-15`
   - **Summary:** the cut loosens a rule scribe's skill lacks, though the entry says "A rule it lacks stays in the fragment".
   - **Before:** a case got a test or row only when it "broke before or guards something critical", and "Critical means a break that lands wrong code, loses data, or corrupts a record or run state". That was a closed definition.
   - **After:** the fragment says only that such a break "is a costly mistake in the skill's sense". The skill's own test is open: "when a mistake there is costly, such as lost data".
   - **Effect:** a writer may now give a case its own row for any other cost they judge high. The review side stays closed, since line 37 still requires a case that "broke before or is critical".
   - **Fix:** say that only a critical case counts as a costly mistake in the skill's sense.
   - **Evidence:** the fragment at `dd1c69214`, its "A case gets a test or a row of its own only when" bullet; the new fragment, lines 14-15 and 37; scribe `testing/SKILL.md`, "What to test", second bullet.

**Tool calls** (4; no throwaway repository created)

1. `git grep` for the old skill names over tracked files: the inherited search was cut off at 80 lines inside `docs/research`.
2. Grep for comment handling in `yamlengine` and `configsync`: context did not show whether reconcile refreshes comments.
3. `yamlengine/reconcile.go` and its callers: to see which reconcile path a hub base file takes.
4. Grep for "sparse" in `configsync` and `yamlengine`: to confirm that a hub's `language.yaml` is never filled from the template.
