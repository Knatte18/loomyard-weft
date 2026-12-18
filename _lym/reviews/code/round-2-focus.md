---
round: 2
focus:
  - "internal/beamcli/dobbytriage.go (triageNotes and its doc comment), the reader runPathsReader with branchChangedPaths and planTargetDirs in internal/boardcli/touches.go, and Board.expectedPaths: does every consumer of waits judge a task whose run has started by its branch and plan paths, as the record's Design asks, and does any moved or shared reader keep the package imports sound?"
  - "offerLine in internal/autonomyengine/release.go, its assertions in internal/autonomyengine/release_test.go, and contracts/stencils/autonomy/autonomy-kind-draft-offer.md: do the line and the stencil describe how planOffers picks waits, including for a started run whose paths `lym board get` does not show?"
  - "contracts/specs/beam-triage-spec.md, the rule on setting `touches`, against triageOutsideRefusal and judgeTriageChange in internal/boardengine/triageguard.go: can the agent follow every instruction, and does it have a rule for a waited-on task outside its listing?"
  - "Wording of the chaining rule in the Waits doc comment in internal/autonomyengine/release.go, the release-offers help in internal/boardcli/releaseoffers.go, the upsert Long text in internal/boardcli/cli.go, the package doc in internal/dobbyengine/doc.go, docs/overview.md, the scopeChanged doc comment in internal/boardengine/runlock.go, and the release refusal in internal/boardengine/triageguard.go: does each match what the code does?"
  - "planTargetDirs in internal/boardcli/touches.go and the target helpers in internal/planparser/targetdirs.go: which paths does a plan card target add to a run's paths, and do they match the targets the record asks for?"
  - "Error handling in runPathsReader and branchChangedPaths (internal/boardcli/touches.go, or wherever they now live): can a failed read change which tasks are chained without anything telling the operator?"
---

The entries cover where the path-overlap rule meets its consumers and the text that describes it.
