# The Cat Clearly Did Not Knock Over That Mug

[![make.fun](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22.svg)](https://make.fun/bounty/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22?utm_source=github&utm_medium=readme)
[![rank](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22/owendeng0-ops/makefun-cat-did-not-knock-mug/rank.svg)](https://make.fun/bounty/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22?utm_source=github&utm_medium=readme)
[![reward](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22/owendeng0-ops/makefun-cat-did-not-knock-mug/reward.svg)](https://make.fun/bounty/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22?utm_source=github&utm_medium=readme)

One square picture for make.fun's visual-comedy bounty of the same
name ($2.02 shared by the top 10): a house cat sitting calmly beside
a freshly knocked-over coffee mug, acting completely innocent.

![The suspect, beside the evidence](entry.png)

## The gag

A chubby orange tabby sits bolt upright on the kitchen table, front
paws neatly together, tail curled around its feet, staring at the
viewer with huge round eyes and a tiny flat mouth. Beside it, a red
mug lies on its side in a glossy pool of coffee. The evidence is
everywhere: a trail of coffee paw prints leads from the mug straight
to the cat's feet, one more paw print is stamped on its white chest
fur, and a drip still hangs from a whisker.

The cat has never seen a mug in its life. The cat was not even in
this kitchen. The cat would like to speak to its lawyer.

## How it runs

`main.py` (Python 3, standard library only) validates `entry.png` —
PNG magic, the 1024×1024 IHDR dimensions and the 1 MiB cap — then
copies it byte for byte to `/output/entry.png` for the grader
(`MAKEFUN_OUTPUT_DIR` stands in for `/output` locally). No network,
no randomness, no input: the suspect tells the same story every run.

MIT licensed.
