# Apply the heddle entry moves after the placement change lands

`heddle-rules-pla-followup-cade22` · Note · enhancement, heddle, orch

Once the landed lym that writes repo-orch-rules is installed, apply the heddle store changes the board entry asks for and the change description's Design decisions list.
1. Write repo-orch-rules with `lym orch rules --from` (this also removes orch-rules). It holds update-plugins.sh, pushing main after `lym gate test --upto 2`, Codex disabled, OSL-1046, the sandbox hubs lyt, cs and sbone, and the idle-note rule.
2. Placement rule 4 in internal/heddleengine/placement-rules.md says a rule names no count, model or bound, and it applies to every layer. So write the Haiku 100k context bound into repo-orch-rules only as a pointer to the command or config that shows it; where none does, leave it out.
3. Add the operator-layer entry operator-rules with `lym heddle set --layer operator` aimed at orch-prompt. It holds the Norwegian words never used, file and machine names in English, "er stuck" as a go-ahead, few broad tests over many narrow ones, and naming an entry by its handle and slug with what it does.
4. Remove orch-operator-rules, operator-profile and motif-threshold with `lym heddle remove`.
Until all of this is done, each moved rule renders twice in the orch prompt and the board-policy skill.

The arbiter of run heddle-rules-placement left this work outside the run when it ruled finding F1 of round 1 at Code-Bouncer: The heddle store writes are deferred to after landing, which is accepted since writing them earlier drops the shipped rules from the orch until the new lym is installed. The fixer changes only the opening line of _lym/landing/summary.md, "Every rule now stands once, in the place internal/heddleengine/placement-rules.md gives it.", to say each rule stands once in the shipped text, and that the repository and operator heddle entries are applied after landing.
