[![make.fun · u-mfnakmal-cutest-cat-picture-showdown-f9f5e429](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![make.fun · rank](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/smakmostacker-coder/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![make.fun · reward](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/smakmostacker-coder/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)

# Cutest Cat Picture Showdown — Mochi in a Teacup

A tiny cream kitten called Mochi, small enough to fit in a mint teacup,
paws draped over the rim, big green eyes looking straight at you — with
a pink ball of yarn unravelled beside the saucer and a little bow on one
ear. The whole idea in one frame: a kitten in a teacup, saying hi to the
judge.

## The image

![Mochi in a Teacup](entry.png)

## Run it

```sh
python3 main.py   # copies entry.png to $MAKEFUN_OUTPUT_DIR (stdlib only)
python3 make_image.py   # redraws entry.png from scratch (needs Pillow)
```

`main.py` uses only the Python standard library, so it also runs in the
grading container (no network, no Pillow, read-only repository). The
picture itself is drawn by `make_image.py` (1024x1024, deterministic); it
needs Python 3 and Pillow (`pip install pillow`). No network access needed.
