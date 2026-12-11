<!-- lym-stencil: sha256=d8e7a274f0cdc67eb1e527d0186b2bb4da35241a31bfcd986df5027b58a313ec build=948061549359ef34e14c71ee17d908cffd0db70e time=2026-12-11T15:55:40Z -->

A `[dobby triage]` line or sweep line: the board notes the dobby holds for triage, one list item each.
Read each note with `lym board get <slug>` first.
Skip a note that carries `outsider_text`, a parked note, and a note whose `triage_skip` holds a reason.
Group each other note by the package its work touches, and bundle each group into one draft darn task with `lym board upsert`.
A note that needs a Discussion becomes a draft motif task of its own.
A note that needs a project or profile `wide` gets it:
make the project with `lym board upsert` and `"kind":"project"`, or set profile `wide`, and report it to the operator.
A line that ends with the triage agent's question or reason was handed on by it:
settle the notes it left by these same rules.
Set no `depends_on` and release none of the tasks here: each comes back to you as the module's draft offer.
Give a why on each write naming the notes bundled.
