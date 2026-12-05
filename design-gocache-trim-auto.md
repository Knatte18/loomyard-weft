# Dobby trims the Go build cache by itself

`gocache-trim-auto` · Task · enhancement, dobby, cleanup · running · Code-Burler-Review

## Seen (2026-12-05, Neve)

`~/.cache/go-build` had grown to 306 GB, of which 27 GB had been used in the last 24 hours; the operator emptied it with `go clean -cache`.
lym's trim (`internal/buildcache`, entries unused for `MaxUnused`) runs only in the `buildcache` segment of a hand-run `lym cleanup --apply`, and nothing starts that on its own.

## Operator decision (2026-12-05)

lym trims the Go build cache by itself, without the operator running `lym cleanup --apply`.

## Idea

Have the prime's dobby run the build cache trim on its own: once a day, and after a landing batch when the last trim is older than some hours.
The trim already refuses a directory without the go command's README and leaves an entry a build used within `MaxUnused`, so it is safe while runs build.
The farm keeps its own Go cache; check whether `farmserve` grows one the same way, and trim it there too when it does.
Show it with a dobby test that a due trim runs and a recent one is skipped.
