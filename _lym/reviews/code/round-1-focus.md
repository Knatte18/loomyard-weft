---
round: 1
focus:
  - "internal/languageconfig/reinterpret.go, RenameScribeSkills: does it meet the record's rewrite rules (rename, drop build skills, a new name listed once, a second reconcile changes nothing) across the shapes a hub's language.yaml can take, such as block or flow lists, quoted entries, comments, duplicates and a file with no skills list? Compare its behaviour, including what re-encoding does to the file, with RenameBoardPolicySkill in internal/agentconfig/reinterpret.go."
  - "contracts/stencils/loom/loom-fragment-test-economy.md: check each removed or reworded rule against scribe's landed testing skill. Is every removed rule stated there, and does any rewording change what a writer may add or what a review raises?"
  - "Every role whose brief or rubric includes or points at the test-economy fragment: does it load scribe:testing, both under the shipped internal/agentconfig/template.yaml and in an existing hub that sets its own role list?"
  - "internal/languageconfig/template.yaml and reconcile's handling of comments: does an existing language.yaml get the new skills comment wherever reconcile does so for other keys?"
  - "Search the whole tree for scribe -comments and -build skill names, short forms without the scribe: prefix included: what remains outside the places the record's Done when allows?"
  - "Claims in the changed docs, pattern/PATTERN-test-speed.md, commit messages and the change description: do they agree with the code and with the scribe skills they cite?"
---

The seed reads the diff (two commits) against the decision record; no plan was found.
The first three entries carry the most risk: the rewrite changes files in every hub, and the stencil cut moves rules to a skill that a role has to load.
