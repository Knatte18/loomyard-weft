---
round: 1
focus:
  - "internal/runprofile/reinterpret.go and reinterpret_test.go: does the profiles-arras-dropped reinterpretation drop every profile's arras block and defaults.arras, flag each drop, and leave other keys and profile ordering intact, including a block holding loom.split keys?"
  - "internal/loomengine/movedkeys.go, config.go, template.yaml: does a hub still holding a loom.split key get the ordinary unknown-key warning, with no stale move-table row or template line left?"
  - "internal/loomshed/raddlefile.go, raddlewrite.go and internal/raddleparser/check.go: after the perch-mode and SplitPerch removal, do the one-task outcome check and the approve and propose branches still behave correctly in auto and interactive mode?"
  - "internal/shedrun/seed.go and internal/battencli: after the filing-mark removal, does a seed or board entry naming recipe arras get refused as an unknown recipe, and do batten's start guard and cleanup still work without the mark?"
  - "internal/boardengine: are the entry conversion, run-lock allowance and record-upsert allowance removed without loosening the lock for any other entry shape?"
  - "docs/reference/weaving-glossary.md row for arras, docs/overview.md, contracts/recipes and docs/reference: does any arras, split-perch or family-filing mention remain outside docs/research, and do the docs the removal touches land in the diff?"
  - "internal/stopclass and the orch texts: is ActionSplitApproval gone together with its orch-text row, and does any other table or stencil still list it or the loom-rubric-raddle-review stencil?"
  - "Deleted tests across loomrecipe, loomcli, loomengine, loomshed and raddleparser: was any assertion that covered behaviour surviving the removal dropped or loosened, and does any test still name arras only to pin the unknown-name refusal twice (shedrun seed_test, battencli childrecipe_test)?"
  - "_lym/landing/summary.md: does it say what took arras's place, and does its Merge danger door and blast radius match a diff that changes config key meaning and a profile reinterpretation?"
---

The diff is four commits that match the decision record's planned split: recipe, split perch and perch mode, family filing, profiles.
