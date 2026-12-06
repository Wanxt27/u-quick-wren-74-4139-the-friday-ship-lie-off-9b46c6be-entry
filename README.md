# The Friday Ship Lie-Off

[![make.fun · u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be](https://make.fun/badge/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be/Wanxt27/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be-entry/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be/Wanxt27/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be-entry/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be)

One line: the most convincing lie a developer tells themselves right
before shipping on a Friday. It opens on the clock — 4:58, one-line
fix, tests green — then the excuse: weekend traffic is so low that
if it breaks, the bug itself gets a soft launch first. The laugh lands
on the last five words.

`main.ts` (Node 22, stdlib only) writes the line to `$OUTPUT_DIR/entry.txt`
(default `/output/entry.txt`), deterministically: repeated runs produce
byte-identical output. It re-reads the file and verifies the gate (1–140
characters, not only white space, exactly one line) plus every concrete
part the line must carry.

## Entry text (124 characters)

> It's 4:58 on a Friday, one-line fix, tests green — if it breaks, weekend traffic is so low the bug gets a soft launch first.
