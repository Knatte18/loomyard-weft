---
round: 1
focus:
  - "internal/burlerengine/cluster.go gitTagListsOnly: an option-only git tag now passes, so check every word shape that can reach the function for one that makes git create, delete or sign a tag while hasOperand stays false. Cover unquoted expansions the shell may split (invocation.splitting, e.g. --sort=$X or --format $(cmd)), abbreviated long options, writing options missing from gitTagWritingOptions, and options that consume the following word."
  - "internal/burlerengine/cluster.go gitTagListsOnly and the segment and word splitting that feeds it: settle whether no-operand list calls as a fork would really write them still count as mutating, such as with a redirection (2>/dev/null, > file), a quoted --format value holding spaces or separators, or a trailing comment."
  - "internal/burlerengine/cluster.go gitTagListsOnly: check the handling of -- (before and after an operand, with and without list mode, and -- taken as the value of --sort or --format) against what git does, and whether cluster_test.go exercises each branch the diff changed."
  - "internal/burlerengine: check that the gitTagListsOnly doc comment, the mutatingGitCommands doc comment, the doc.go paragraph and any fork-facing wording elsewhere in the repository state the same rule the code now applies, and follow the repository's comment and wording conventions."
---
The diff is one commit touching three files in internal/burlerengine.
It widens what the fork audit lets through, so the first question is whether anything that writes a tag now passes,
and the second is whether the reported false positive is closed for the forms forks actually type.
