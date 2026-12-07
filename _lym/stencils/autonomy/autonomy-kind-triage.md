<!-- lym-stencil: sha256=6b772f1dabe4108511d6ed6ef254069429d0ee4bf6a7c7702b52b2f3ced945bb build=ceefcc4c0279ed2458ae7ec94452fbae8bfa2f47 time=2026-12-07T10:31:31Z -->

A `[dobby triage]` line or sweep line: the board notes the dobby holds for triage, one list item each.
Read each note with `lym board get <slug>` first.
Skip a note that carries `outsider_text`, a parked note, and a note whose `triage_skip` holds a reason.
Group each other note by the package its work touches, and bundle each group into one draft darn task with `lym board upsert`.
A note that needs a Discussion becomes a draft motif task of its own.
Set no `depends_on` and release none of the tasks, since lym does both.
Give a why on each write naming the notes bundled.
