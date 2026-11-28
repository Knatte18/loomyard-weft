# Implementing the fabric verbs' landing-queue backstop

Card 11 asks the backstop error to name the mark file, but `landingqueue.Store` exports no path for it and the card targets nothing in that package.
The error therefore names the branch and the queue directory, not the file.

Seen outside this batch: `TestStore_Entries` in `internal/landingqueue/queue_test.go` calls `t.Parallel` before `tiergate.Require`.
The batch 09 fork reported `TestTierTags_OneTierPerTestFile` failing on it; that guard runs only in the landing gate keys, so the earlier gates pass over it.
