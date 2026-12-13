---
round: 1
focus:
  - "gitConfigKeys (internal/burlerengine/cluster.go): does it pick the word git really reads as the key or section across git config's forms? Check the valued options in gitConfigValuedOptions against git's own, including attached and abbreviated spellings, action flags such as --add, --unset, --replace-all, --get-regexp, --get-urlmatch and --rename-section, and a subcommand with options before or after it."
  - "Word splitting ahead of gitConfigKeys and settingMayRedirectPush (splitShellSegments and shellVariables.apply/expand in shellwords.go): can a command substitution or an unquoted unexpanded value that spans several words move the unresolved key out of the position that is inspected, for example as the value of -f, -C or -c, or before the key?"
  - "Coverage of the answer key's 'a git config whose key stays unresolved': list every route by which a config key reaches the audit (git config, -c, --config-env, clone -c/--config in each spelling cloneConfigValues accepts) and settle whether any route still lets an unresolved key pass, or now counts a call whose key is resolved."
  - "Comments and docs against behaviour: do the doc comments on mutatingGitCommands, gitInvocation.redirectsPush, gitConfigValuedOptions and gitConfigKeys, the added sentence in internal/burlerengine/doc.go, and the rule wording rulePushAfterRedirectKey agree with what the code now counts?"
  - "Tests (cluster_test.go): does each added row fail without the code path it is named for, and are both sections of a rename, --config-env and the clone -c spellings exercised where the diff changed behaviour?"
  - "Change description (_lym/landing/summary.md) and commit message: check each claim against the code and tests, including the named test function and the description of where gitConfigKeys finds the key."
---

Seed focus for round 1. The diff is one commit touching the fork audit's push-redirect check, its test table and the package doc.
The decision record holds only a goal, with no rulings and no plan, so the answer key is that goal's Idea paragraph.
