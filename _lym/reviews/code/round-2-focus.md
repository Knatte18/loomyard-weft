---
round: 2
focus:
  - "PATTERN-research-preamble: the diff fixes five faults filed in docs/research/bug-hunt-fabric.md (board-note-slug-path-escape, board-write-error-after-save, board-replay-skips-write-checks, boardserve-refuses-landed-write, boardserve-exit-skips-drain). Do that report's preamble outcome and its entry in docs/research/README.md now record that action and agree with the preamble status?"
  - "internal/boardengine/replay.go, replayRun.changeEntry: when a replayed commit changes a project's kind away from project while open members still name it, is the project removal rule (checkRemovedProject) applied as a direct write applies it in project.go, and does a TestFabricReplay row cover it?"
  - "internal/boardengine/replay.go, the removal loop over parent tasks calling removeEntry: when one replayed commit removes a project together with all its open members, does the replay accept it as a direct write of the same final state would?"
  - "internal/boardengine/doc.go around line 134 (slug file-name rule) and internal/boardserve run.go Run doc plus doc.go Lifecycle paragraph: does each doc statement agree with what checkRenders and http.Server.Close actually do?"
---

Round 1 left one gating finding on the research preamble and several replay and doc gaps; the entries above restate each site so round 2 can settle them on the new diff.
