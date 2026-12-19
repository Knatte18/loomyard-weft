# Card 2 — sheddriver-rig

**Create:**
- `internal/sheddriver/rig_test.go`

**Move:**
- `internal/sheddriver#driveEnvelopeJSON`
- `internal/sheddriver#driveStatusFor`
- `internal/sheddriver#landingEnvelope`
- `internal/sheddriver#landingStatus`
- `internal/sheddriver#landingEntry`
- `internal/sheddriver#failedTransientEnvelope`
- `internal/sheddriver#failedTransientStatus`
- `internal/sheddriver#blockedEnvelope`
- `internal/sheddriver#stuckStatus`
- `internal/sheddriver#haltStatus`
- `internal/sheddriver#haltFailedStatus`
- `internal/sheddriver#haltBlockedStatus`
- `internal/sheddriver#handsOnArbiter`
- `internal/sheddriver#newerBuildSeam`

**Intent:** Give `internal/sheddriver` its one rig (D3): the envelope, status and stop builders that the drive, stop-identity, settle, lym-settle and landing-rerun tests now build separately.

`internal/sheddriver/rig_test.go` (new) is `untagged`: a support-only file of package `sheddriver` that declares no test function.
Each listed builder moves into it unchanged, with its doc comment; a move within one package changes no caller.
The file's header comment says it is the package's one rig, and that a test needing a new envelope, status or stop builder adds it here.

The inline envelope and status closures at the head of `TestGoDriver_Settle` stay where they are in this card;
the loop-flow card reshapes that test over the rig.
The clones the move gathers side by side, such as the blocked-at-Build envelope that `landingEnvelope` and `blockedEnvelope` both build,
fold into one builder in the package's cut card, once the tests that call them have shrunk.
