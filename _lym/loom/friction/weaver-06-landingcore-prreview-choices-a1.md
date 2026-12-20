# Running the card gate and committing card 6

The card gate refused to run: the call's host was the farm, and the farm on septim runs another lym build than this hub, with no verified release here.
Its cold fixer started on that refusal although no code had failed, and on an earlier attempt of the same call it reworded comments.
`--host local` got the gate through.

The card gate also passed a new production file of 1080 lines, since the file-length test is left out of the `card` key.
I saw it by `wc -l` after the commit and fixed it in a `(fix)` commit.
