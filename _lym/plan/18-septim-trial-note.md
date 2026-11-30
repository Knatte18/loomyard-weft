# Card 18 — septim-trial-note

**Create:**
- `.scratch/septim-trial-note.md`

**Intent:** File D21's one board note, never a task, for the Septim trial only the operator can start.
Write the note's body to the `.scratch` draft, then file it with `lym board upsert --body-file .scratch/septim-trial-note.md` and a payload with `kind` `note`, a slug and title naming the Septim farm trial, and the one label the board takes for gate work.
The body lists what the trial measures:
the pairing from a fresh base distro, `sha256sum` present in it included;
the start probes on a Septim set up as D19 says;
two concurrent runs with their peak memory beside a full RAM root;
a night idle and a wake from sleep;
verdict parity with Neve on one tree;
a listing of what changed on WSL2's disk across a run;
whether `/mnt/wslg` is still mounted once `guiApplications=false` is set;
and a comparison of a real `apt-get update` and install, including a held-lock answer, run as root, with their recordings.
The card changes no tracked file, and its draft may be removed once filed.
The acceptance criterion, that the board holds the note, is met by the review reading the board.
