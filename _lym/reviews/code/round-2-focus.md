---
round: 2
focus:
  - "In internal/fabricengine/clone.go, read ignoredWork, mayHoldWork and holdsWritten: does a plain --reset treat every on-disk shape of an earlier layout's leftover lock files as the answer key asks, including a wholly ignored directory that git lists as one entry and that holds only such files, and does an ignored directory holding anything else still count as work?"
  - "In internal/fabricengine/clone.go, read hubWorkOriginLacks and the path from it to mayHoldWork: in which stores (prime code store, records store, Bolt checkout) is the earlierLayoutLockFiles skip applied, and does the answer key license it in each, judged also against what an operator's own ignored file of a listed name would lose?"
  - "In internal/fabricengine/clone_singlerepo_integration_test.go, do the tests fail when the base-name match in mayHoldWork is replaced by a whole-path match, when its trailing-slash directory guard is removed, and when the handling of a directory holding only lock files regresses? Does each test comment describe the hub shape it builds truthfully?"
  - "In internal/fabricengine/doc.go, near the text on ignored paths counting as work and on the lock files earlier layouts kept, does every sentence, the summary of exceptions included, agree with what internal/fabricengine/clone.go does?"
---
