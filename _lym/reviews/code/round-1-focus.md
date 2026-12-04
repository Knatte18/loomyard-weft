---
round: 1
focus:
  - "Empty range: confirm that `git log` and `git diff` over the review range hold nothing, and settle whether the amended entry, with the later `Close as no-build` decision winning, asks for any file in the diff, such as a stop report in the repository, or is met by the change description."
  - "Change description against the close decision: does `_lym/landing/summary.md` carry what that decision asks to land, namely the local figures (times and pass count) and the farm restore failure as the reason for building no warm tree?"
  - "Change description claims: check each figure and observation (the run table, the per-project restore times, the `NU1301` text, the packages-sent and transfer figures) against whatever run logs can be read, without writing to the measured checkout or rerunning farm calls, and say which claims could not be verified."
  - "Inferences in the change description: are the statements that the test projects need a package the sent set did not cover, that every farm run of the same tree stops at restore, and that a run on the farm has loopback networking only borne out by the logs or by this repository's farm code and docs, or stated more firmly than the evidence supports?"
  - "Claims about the farm install: check against the code at HEAD that the farm installs the named system libraries for a .NET caller, and that the bound the description puts on a warm tree's gain follows from the local figures it quotes, given that those runs were on a different machine and on an up-to-date tree."
  - "Names of the tooling and `Merge danger`: read the change description for names the rubric's tooling bullet covers, telling them apart from names the repository holds as its own subject, and check the door and blast radius calls and their format against the empty diff."
---

The review range holds no commit, so the change description is the only account of the outcome to check against the amended entry.
