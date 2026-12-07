---
round: 1
focus:
  - "docs/research/area-outside-needs-survey.md against data/walk-1 and data/walk-2: does each claimed denial, need, cause and count follow from the tables, and does every denial in the tables appear in the report under its step?"
  - "The report against the amended entry: does each need carry one of the three choices, are the design questions named, are the unobserved steps and their cause stated, and is the driver-profile setup proposed?"
  - "areatrace parser and table builder (parse.go, lineage.go, paths.go, syscalls.go, sockaddr.go, tables.go): can a trace line, process lineage, Landlock domain or relative path be dropped or misread so that the tables miss or misattribute a need?"
  - "Committed walk data and report: do they hold secrets, tokens, account identifiers or other private data of the machine or user?"
  - "internal/areacli/survey_linux_test.go: is it kept out of every gate run as tier3 hand-only, does it keep the real claude at the login screen with no model turn, let nothing reach Slack or a real remote, and clean up the processes and state it starts?"
  - "internal/areacli/survey_linux_test.go against the entry and its added decisions: does each walked step do what the report says it did, including the untraced fallback after a failed start or attach?"
  - "Scope: the diff adds non-test Go code under docs/research and changes internal/gatecli/farmrun_integration_linux_test.go. Does the amended entry license each, and does the farm test change do what its commit says without loosening a check?"
---
