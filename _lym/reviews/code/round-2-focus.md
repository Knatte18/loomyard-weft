---
round: 2
focus:
  - "internal/gitexec/confine.go programKey: check that every program-running config key whose subsection is empty or contains dots (for example filter..clean, merge..driver, filter.a.b.clean) reaches its override case, and that TestRepositoryOverrides in internal/gitexec/confine_test.go covers the empty-subsection form."
  - "internal/gitexec/confine.go neutralFilterValues and repositoryOverrides: when a repository-scope filter sets required=true, decide whether a lym git add or commit of a matching path fails loudly or stores unfiltered content, and whether the override of filter.<x>.process stops a clean or smudge that a trusted scope sets from running."
  - "internal/gitexec/repoconfig.go configFiles and overridesFor: when gitexec runs git from a subdirectory of a worktree, decide whether a relative --show-origin path such as file:.git/config resolves against the worktree root, so that include targets are stamped at the files git actually reads."
  - "internal/gitexec/confine.go parseConfigList and the add path: check whether a trusted-scope key listed with no value (implicit true) is passed back to git with the same meaning, and not as -c key= (false)."
  - "internal/fabricengine/hook.go InstallPostCheckoutHook and gitexec.HooksDir: the hook is one shared file under the per-user state directory that every lym git runs; check whether it is replaced atomically, and whether it can be installed and reached inside a closed area, given the grants internal/areaengine/ruleset.go Ruleset makes."
  - "Check the wording in pattern/PATTERN-gitrepo-client-boundary.md, its PATTERN.md entry, docs/research/README.md, the study outcome, internal/gitexec/doc.go, the runCoreWithin doc in gitexec.go, tools/sandbox/SANDBOX-FABRIC-SUITE.md F16 and _lym/landing/summary.md: decide whether each describes what the code overrides, which git spawns stay unconfined, which hooks stop running under lym's git (operator core.hooksPath, git-lfs pre-push), and whether each (test)-tagged clause has an enforcing test."
---

The focus covers the override builder, where round 1 found a bypass and contract questions, the shared hook's install and reach, and the docs that describe the confinement.
