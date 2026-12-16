<!-- This is the declared-changes fragment of a PATTERN directive.
     internal/pattern.Directive reads it through stencilstore.Read when the caller passes declared changes.
     It strips this banner and fills the pattern_change_list marker with the declared bullet lines joined by newlines.
     The result fills the optional pattern_changes marker of the role's directive stencil.
     This file declares only that marker, and the marker is required.
lym-stencil: sha256=a21c088db470fe6ea5d8cae21d5f41be9ca923de591c1cbe2d8d79c470770bc7 build=df8702a293e329ffd802e5abe88173ef44198cc7 time=2026-12-16T18:27:05Z -->

### Declared PATTERN changes

This task declares these changes to PATTERN entries, and its own diff makes them, bar those of local entries:

{{.pattern_change_list}}

- A local entry is one `PATTERN.local.md` holds and `PATTERN.md` lacks, and any entry of a repository that has `PATTERN.local.md` and no `PATTERN.md`. No card and no commit makes its change: the task's landing writes the declared text.
- An entry listed here is followed and judged by its listed new text, never by the overview's current text.
- An entry listed as `removes` no longer binds.
- A departure from a listed entry cites the listed text.
- Only the entries listed here are judged by their listed text; every other entry is judged by the overview's current text.
