---
round: 1
focus:
  - "Each of the four corrected texts (contracts/specs/loom-plan-spec.md, docs/hub-view.md, docs/overview.md, docs/shared-libs/configengine.md): read the code behind it and settle whether the new wording is exact in its conditions and exceptions, including when weaver skips the verify fixer and which `lym config` writes start the hub reconcile."
  - "The same facts stated elsewhere: search README.md, docs/ (without docs/research/ and docs/benchmarks/) and contracts/specs/ for other places that describe the weave gate's fixer, the records the hub view shows, or what triggers the hub config reconcile, and settle whether they agree with the code and with the corrected texts."
  - "Coverage of code changed in c2fcc0054..e779db993, user-visible behaviour first: the groundwork profile and its dossier note, the tackler's handling of a stop with missing log paths, Land pull during another run's landing, and the landing batch discarding gate changes to tracked files. Settle whether any in-scope doc claim about these is now wrong or has lost its subject."
  - "Coverage of the same range, gate and test behaviour: whole and named .NET test project runs, early test failure output, `lym gate test` and farm placement fixes, weaver's missing-baseline merge and named failed step. Settle whether in-scope doc claims still match."
  - "Coverage of the same range, remaining changes: autonomy levels renamed to off and on, the beam auto button returning to inherit, archived runs on a subdirectory-anchored hub, the WSL farm gaming mode, manual farm start on Windows, local-network discovery, stencil change counts sent to the parent orch, run agent notes with no project, and removal of committed study raw data. Settle whether any in-scope doc still states the earlier behaviour or points at something deleted."
  - "Where an in-scope text disagrees with code because a PATTERN.md rule or a spec says otherwise, settle whether the text was left alone and a note filed with both sides, as the goal asks."
---

Seed focus only. The committed diff is one commit touching four doc files, while the range the goal names holds many code changes, so both the accuracy of the edits and what the sweep may have missed are worth checking.
