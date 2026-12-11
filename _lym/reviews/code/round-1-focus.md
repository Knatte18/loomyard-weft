---
round: 1
focus:
  - "internal/proc/processscope_linux.go: does every transient unit lym starts for a pane (lym-pane-*.scope and lym-area-*-pane-*.scope) now carry Delegate=yes in the StartTransientUnit properties, and do other scope users (e.g. internal/areaengine/capmemory_linux.go) get it only where intended?"
  - "internal/reedengine/panememory.go, spawn.go, strand.go, hold.go: when the scope start fails and the start carries git_check, is the tent refused rather than launched uncapped; and does a start without git_check keep the old uncapped fallback unchanged?"
  - "internal/shuttleengine/tenter.go, open.go, reed.go and internal/tenting/tenting.go: is the git_check detection correct and applied on every path that tents a start (including nested starts, which carry no git_check and must stay as they were), and is the refusal error clear to the caller?"
  - "internal/proc/processscope_windows.go and processscope.go: do the signature changes keep the non-Linux build compiling and behaving the same?"
  - "Tests (processscope_linux_test.go, panememory_test.go, tenter_test.go, tenting_test.go): do they assert the Delegate property, the refusal, and the nested-start exemption, rather than only exercising the path?"
  - "doc.go files and pattern/PATTERN-sole-parsers.md: do the comment and PATTERN edits match the code and the repository's comment conventions, and is the PATTERN change a declared one that landed?"
  - "Scope against the decision record: the record's Scope, Decisions and Acceptance sections are empty, so judge against the Goal's Idea list (Delegate=yes, refuse on failed scope start with git_check, nested starts untouched) and flag any diff beyond it."
---

Seed focus drawn from the Goal's three Idea bullets and the 24-file diff stat; the record has no Rulings section.
