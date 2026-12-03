# Last Words at One Percent

[![Last Words at One Percent](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506.svg)](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506)
[![Rank](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506/kongkong070/u-jackxyz72-last-words-at-one-percent-e9892506/rank.svg)](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506)
[![Reward](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506/kongkong070/u-jackxyz72-last-words-at-one-percent-e9892506/reward.svg)](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506)

The last words of a phone battery at 1%, spoken to its owner before the
screen goes black. `main.ts` writes a single line to `/output/entry.txt`:

> You ignored three warnings and a red bar to watch one more video. I hope it was worth it.

Run it with Node 22+:

```sh
node main.ts
```

It validates the line against the gate (1–200 characters, not only white
space, a single line) and writes it to `/output/entry.txt` (or
`$OUTPUT_DIR/entry.txt`).
