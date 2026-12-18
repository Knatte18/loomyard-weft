```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each change the diff makes, check everything outside its lines that reads, asserts or describes it.

**Per change, the set found:**

- **Parent-mode `raddle-propose` posts no notice** (`raddleverbs.go:135`). Covered:
  - its doc comment (`:108-113`) and `--help` text (`:283-287`);
  - the `notice_posted` envelope field (`:153`), which is false in parent mode and has no other reader;
  - `TestRaddleProposeVerb`'s Parent row;
  - the parent-mode rules (`raddletable.go:89-91`) and the interactive rules (`raddletable.go:82`), which are still true;
  - `docs/overview.md:1530`;
  - `role-raddle-split.md:5-13`, where the parent-mode "waits for your approval" line is gone.
  - A grep finds "waits for your approval" nowhere else outside `docs/research`.
- **`raddle-approve` skips the notice check in parent mode** (`raddleverbs.go:186`). Covered:
  - its doc comment (`:164`) and `--help` text (`:300-301`);
  - the new `AParentModeProposeNeedsNoNotice` row in the test table;
  - the refusal at `:187` only fires outside parent mode now, so its wording "which posts the waiting notice" stays true.
- **New `agentname.RoleRaddle`, and `raddleRole` now uses it**. Covered: `raddletable.go:21`, `answerer.go:214`. `agentconfig.RoleRaddle` is a separate config-role type with the same value and is unaffected.
- **The relay skips the answerer for a raddle sender** (`answerer.go:196`). Covered:
  - the caller `mailbox.go:328`, which falls through to `dispatch` and forwards as a question;
  - `doc.go:40-41`, `docs/overview.md:2764-2765` and `answerer_test.go:208-222`;
  - the `PATTERN-run-relay` background line 13 ("starts the answerer, or mails the orch"), which stays true;
  - the closing narrow-reading line the question forward carries, which `role-raddle-split.md:24` already addresses.
- **Raddle bullet removed from `autonomy-answerer.md`**. Covered: the stencil holds no other raddle text. The `jobtexts_list_test.go:9` overlap count is the gate's to judge.
- **Orch index and `role-raddle-split.md` name the raddle sender as `&lt;shortname&gt;:&lt;slug&gt;:raddle`**. Partly covered: `reedengine/strand.go:258` names strands through `agentname.NumberRole`, so a raddle strand can be `raddle-2`. The code accepts that through `MatchesRole`, but the orch texts name only the bare `raddle` role (finding 1).
- **Commit message**: the `Root-Cause:` trailer names both defects, and the diff removes both. There is no `Pattern-Departure:` trailer, none is needed, and no PATTERN changes are declared.

**Findings:**

1. LOW · consistency · `contracts/orchrole/orch-role.md:44` and `contracts/orchrole/role-raddle-split.md:12`. The orch texts name the raddle sender only as `&lt;shortname&gt;:&lt;slug&gt;:raddle`. Strands are numbered through `agentname.NumberRole` (`internal/reedengine/strand.go:258`), so a sender can be `raddle-2`. The relay sends such a question to the orch (`internal/relayengine/answerer.go:214`, `MatchesRole`), but the orch's file trigger names no numbered form. Evidence: `internal/agentname/agentname.go:327-353`, `internal/reedengine/strand.go:258`.

No other member of the affected set is left wrong.

Tool calls:
1. Grep for notice wording, PATTERN answerer and raddle references, and stencil tests: the manifest had not covered the docs, `pattern/` or the stencil tests.
2. Grep of the `PATTERN-run-relay` background for answerer text: its background file was not read.
3. Grep of `autonomy-answerer.md`, its tests, and docs mentioning raddle with the relay: needed to confirm no stale raddle text remains.
4. Grep for agentname numbering helpers: needed to learn whether a raddle strand role can be numbered.
5. Grep for callers of `NumberRole`: needed to confirm strand naming numbers roles.

No throwaway repositories were created.
