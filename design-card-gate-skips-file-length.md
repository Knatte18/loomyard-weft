# Card gate passes a production file over the file-length cap

`card-gate-skips-file-length` · Note · bug, gate

Imported from [issue #542](https://github.com/Knatte18/loomyard/issues/542).

**What happened.** A card gate passed a change that added a production file over the file-length cap.

> The card gate also passed a new production file of 1080 lines, since the file-length test is left out of the `card` key.
> I saw it by `wc -l` after the commit and fixed it in a `(fix)` commit.

**Why it is abnormal.** The card is committed as gated while it breaks a repository rule that a later gate enforces, so the failure surfaces after the card that caused it.

**What to do.** Run the file-length test (`TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`) in the card gate when the card adds or edits a production file, or at least name it in the card gate's output as a test the call did not run.

Provenance: test-cut-landing-fabric/weaver-06-landingcore-prreview-choices-a1.md
