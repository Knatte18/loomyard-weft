```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set. I traced what the diff's changes force outside the lines it touches.

**List: per change, the set found, covered or not**

1. **Motif refusal (`checkMotifReasons`)**
   - Board write paths all pass the critical section: covered.
   - `TestMakeSketch` and `TestTriageStrandGuard`: covered.
   - Recurring filing: not covered (F2).
   - Refusals elsewhere that tell the reader to set recipe motif: not covered (F1).
   - Triage agent's Go-filled write text: not covered (F3).
   - Raddle parts are only arras or darn: unaffected.
2. **`motif_reason` field**
   - Task struct, upsert keys, replay table, normalize, upsert help and package docs: covered.
   - `changedFields` (triage and intake guards) reads the replay table: covered.
   - `scopeChanged` does not compare the field, and its doc comment, which lists every field never compared, omits it: not covered (F7).
   - Overview's board section: not covered (F6).
3. **Verb `lym board entry-types`**
   - `ly:board` skill, board policy, boardcli doc: covered.
   - Read-only shell-guard allowlist: not covered (F4).
   - Overview's board section: package-tree line only (F6).
   - `sandboxhub` table lists `board labels` and `board profiles` but not this verb. It is a deliberately closed table, so I raise no finding.
4. **Verb `lym beam triage-rules`**
   - beamcli doc, triage prompt, autonomy mail, role file: covered.
5. **Entry-type rule set as the source of recipe and profile**
   - Triage strand's profile guard and write text for `research` notes: not covered (F3).
6. **Triage rules moved out of prompt and role file**
   - `dobbyengine/doc.go` still credits the prompt with the grouping rules: not covered (F5).
   - `stopclass` enforcement cells name `role-triage.md`, which now only points on. `TestActions…` checks only that the file exists, and the file still reaches the rule by pointer: acceptable.
   - Overview triage paragraphs: not covered (F5).
7. **New specs registered**
   - Registry, name and path tests, seeding pass: covered.
8. **PATTERN change**
   - `PATTERN.md` and the stencil-ownership background section: covered.
   - `PATTERN-heddle-instructions` carrier list: not covered (F8).
   - The directive declares no PATTERN changes, so none is missing.
9. **`filelength` ratchet**: lowered, which is correct.
10. **Commit messages**: the `Root-Cause:` trailer names the real defect. There are no departures or loosened checks to explain.

**Findings**

**F1. MEDIUM, design.** `internal/battencli/startguard.go:284` and `:298`, `internal/loomcli/sharedbootstrap.go:298-309`
- Three start refusals give the way forward `lym board upsert '{"slug":"…","recipe":"motif"}'`.
- For a `bug` or `enhancement` task the board now refuses that write without a `motif_reason`, so the printed recovery fails for the commonest types.
- `PATTERN-refusal-way-forward` binds loom. The board's own refusal does name a next step, which limits the harm.
- Evidence: those lines, and `internal/boardengine/motifreason.go:35-41`.
- Fix: have the three texts name `motif_reason` for a bug or enhancement entry.

**F2. MEDIUM, design.** `internal/boardengine/recur.go`, `recurringTaskFields`
- A recurring `bug` or `enhancement` note with recipe `motif` files its task without copying `motif_reason`. The board therefore refuses the filing every period, even when the note states a reason.
- The refusal's advice, an upsert on the filed slug, names a task that does not exist.
- `recurGuardedFields` also lacks the key.
- Evidence: the `recurringTaskFields` field list (title, brief, body, labels, recipe, run_settings, profile, account, project), and `motifreason.go:35`.
- Fix: copy `motif_reason` in `recurringTaskFields` and add it to `recurGuardedFields`.

**F3. MEDIUM, design.** `internal/dobbyengine/triageagent.go:71-81`, with `internal/boardengine/triageguard.go` (`triageProfiles`)
- The prompt's filled write list still says "A note whose work needs a Discussion before any code becomes a draft motif task of its own", with no type limit. That is the instruction behind the seen fault. It contradicts the rule set the same prompt points at for bug and enhancement notes.
- The darn write text restates `light` for one note and `solid` for a bundle, and the guard allows only those two. The rule set gives a `research` note profile `research` or `driver`.
- A research note that waits on an open entry falls outside the `research-note` row, so it can reach the agent. Following the rule set then gets its write refused.
- Evidence: `triageagent.go:71-81`; `triageProfiles = []string{"light", "solid"}`; `contracts/specs/board-entry-types-spec.md:16`; `beam-triage-spec.md:39`.
- Fix: word both writes by `lym board entry-types`, and settle what the agent does with a research note.

**F4. MEDIUM, design.** `internal/shellguard/readonly.go:30`
- The read-only lym row admits `board` subcommands `find, get, labels, list, list-full, profiles`. The new read `entry-types` is missing, so a read-only session is refused it.
- The autonomy module's answerer is such a session (`internal/autonomyengine/answerer.go:143`, `ReadOnly: true`), and the board entry names the autonomy module among the readers.
- `internal/shellguard/rows_integration_test.go:493-494` pins the sibling reads.
- Fix: add `entry-types` to the list, with a row beside the siblings.

**F5. LOW, consistency.** `docs/overview.md:2557-2559`, `internal/dobbyengine/doc.go` (triage agent section)
- The overview still says the agent makes "a draft motif task for a note that needs a Discussion", with no type limit.
- `doc.go` says "Its prompt groups…", "leaves out…" and "Its prompt has each package group…become one task". Grouping and leaving out now live in the triage instruction.
- Fix: correct both to the new source and the bug/enhancement limit.

**F6. LOW, consistency.** `docs/overview.md:513-610` (board module section)
- The section documents `board labels`, `board profiles`, `recur` and the profile field, but neither `lym board entry-types` nor the new refusal and `motif_reason`.
- The diff adds only the `internal/specverb` package-tree line.
- Fix: add the verb and the rule there.

**F7. NIT, consistency.** `internal/boardengine/runlock.go:217-227`
- `scopeChanged`'s comment lists the fields never compared, and `MotifReason` is now one of them, unlisted. A run-held entry therefore takes a changed reason.
- Fix: name it in the comment.

**F8. LOW, consistency.** `pattern/PATTERN-heddle-instructions.md:72`
- The rule document's carrier list reads "a heddle target, the orch role, an autonomy stencil, a role's stencil, the `board-policy` skill, or a command's skill or `--help`". It omits the carrier the diff adds to `placement-rules.md`: one spec under `contracts/specs` printed by its verb.
- Fix: add that carrier to the line.

**Tool calls (6)**
1. `startguard.go`, `sharedbootstrap.go`, `scopeChanged`: context had only grep hits for the motif way-forwards, not the messages or the scope comparison.
2. Grep of docs, pattern, plugins and code for spec, verb and role-file mentions: context lacked the set that lists sibling verbs.
3. Triage prompt tests and `covered()`: context lacked what the tests assert and which notes reach the agent.
4. `shellguard`, `sandboxhub` and the `stopclass` enforcement test: call 2 surfaced them as tables that classify lym verbs.
5. Overview's board and beam sections: context lacked the lines that document board verbs.
6. `readonly.go` and the users of `ReadOnly`: call 4 showed the allowlist but not which sessions carry it.

I created no throwaway repository.
