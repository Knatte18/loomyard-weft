# Giving the Claude engine its inside-area config directories (card 19)

The card and the shared decision name `claudeengine.New` as the one constructor that sets the `areaDir` seam.
Production never calls `New`: `internal/shuttleengines` builds the engine with `NewForWorktree`, which goes through `NewFromConfig`.
Following the text alone would have left every real launch reading as outside an area with all tests green.
I set the seam in `NewFromConfig` too and set it to nil in the package's test helpers.
