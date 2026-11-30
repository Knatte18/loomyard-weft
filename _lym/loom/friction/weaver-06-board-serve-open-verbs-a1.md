# Implementing the board serve and open verbs

The card's integration scenario asks for a `board serve` run beside a live server, which can only end after the production five-second lock wait.
`PATTERN-test-speed` says no test waits out a production duration, so the step was left out, recorded as a `Pattern-Departure:` trailer, and its envelope is pinned at tier0 instead.
