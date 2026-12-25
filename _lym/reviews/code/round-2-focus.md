---
round: 2
focus:
  - "pattern/PATTERN-cwd-resolution.md, section Told geometry: for each engine the text names (fabricengine, loomengine, ideengine), is every statement about taking a Location and resolving a cwd true against the code? Check `lymcwd.Resolve` callers, including `Unwire` in internal/fabricengine/unwire.go and `readPrime` in internal/fabricengine/cloneflow.go."
  - "pattern/PATTERN-cwd-resolution.md, section Constructors: does the list of production code that builds a Geometry outside internal/hubgeom and internal/standalonegeom match every composite literal in the tree, including `EndSessionByName` in internal/reedengine/overlay.go? Do package docs that restate the rule agree with it, including internal/cliwire/doc.go and internal/burlerengine/doc.go?"
  - "pattern/PATTERN-fabric-core.md, section Tests: does the stated set of exceptions to the ban on narrow engine tests cover every narrow test in internal/fabricengine, including snapshotread_reftable_test.go and spawn_test.go?"
  - "pattern/PATTERN-single-repo-hub.md, section The pair lifecycle runs the two-repository paths, and its Rule line: does the stated count of layout branches and of differences match the code, including `refuseUnseededBoard` in internal/fabricengine/pushclassified.go and `UnseededBoardRefusal` in internal/fabriccore/pushside.go?"
  - "pattern/PATTERN-test-isolation.md, section Enforcement: is the list of kit assertions beyond a kit's own setup complete? Sweep every package under internal/testkit and lymnet/testkit for failure calls, including formkit, testmain, farmkit and tmuxrec."
  - "pattern/PATTERN-config-layers.md, sentence on where callers take config from and section Strictness: does every production reader outside Load and LoadOrTemplate appear among the named ones, including `hubAccountLetters` in internal/hubreconcile/accountletters.go, which calls `configengine.TopLevelValue`?"
  - "Across every other exception clause or list the diff adds to a file under pattern/ that says only, one, or names a fixed set: does the code hold more cases than the text names? Report a recurring enumeration gap as one finding about the method."
---

The round 1 findings were nearly all of one kind, a new claim of completeness in a rule's text, so this round checks those claims against the code as a set.
