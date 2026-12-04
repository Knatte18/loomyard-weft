# Fixing code round 1 of farm-dotnet-on-path

F2 and the decision entry behind it ask for a whole tier2 farm run, but `lym gate test` refuses a run agent's tier2 call that names no package, so a fixer cannot carry that out.
The one tier1 farm call the finding allows ended before any test ran, on a segmentation fault of the Go compiler on septim.
Together they left the proof the finding asks for out of reach.
