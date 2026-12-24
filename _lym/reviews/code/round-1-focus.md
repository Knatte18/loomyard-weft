---
round: 1
focus:
  - "Truth of each rewritten sentence: check every changed comment against the code it describes, including callees and all branches, and settle whether the new wording is true and not merely closer than the old. Start with the comments that now enumerate cases or an order: Reset and resetRefusal in weaverengine/reset.go, runVerify, RunDeps and Halts in verify.go, finishRun in run.go, the SetSparse, SetValues, SetResult and KV comments in yamlengine, and the homes paragraphs in kwinplace/doc.go."
  - "Coverage of the listed comments: walk the decision record's Goal list item by item. For each item the diff does not change, settle from the code whether the old comment is true. Do this also for the items the list itself doubts."
  - "Sibling statements: where a claim was corrected in one comment, look for the same claim elsewhere in the same package (package docs, field comments, neighbouring docstrings) and settle whether those copies now agree with the code and with the corrected text."
  - "Code-wrong cases: for each corrected comment, settle whether the old comment stated intended behaviour that the code fails to deliver. The record asks for such a case to be reported as a bug, with neither comment nor code changed."
  - "Comment conventions: check the added and rewritten comment lines against the repository's own comment rules."
---

Seed focus for round 1. The diff is meant to change comments and docstrings only, so the main risk is a replacement sentence that is itself inaccurate or incomplete.
