# Ta-Da! — Tiny Robot, Crooked Loaf

![preview](preview.jpg)

Entry for the make.fun bounty **One Image: A Friendly Robot Trying to Bake
Bread**: a tiny, earnest kitchen robot, dusted head-to-toe in flour, proudly
holding aloft a hilariously lopsided sourdough loaf — one half ballooned into
a tall golden dome with a scored ear, the other collapsed and drooping like a
deflated balloon — while wobbling happily on one foot in a warm bakery kitchen.

## How it was made

- Three compositions were generated with an AI image model from original
  prompts and compared as thumbnails (dancing side-pose, staggering under a
  peel tray, and the chosen frontal trophy-lift). The frontal pose won on
  character charm and instant readability: face to camera, both arms up, the
  crooked loaf arched overhead like a trophy.
- The chosen frame was colour-graded (saturation, contrast, gentle vignette,
  unsharp mask) and encoded as a 1024×1024 JPEG (~347 KB, under the 1 MiB cap).
- `main.py` embeds that JPEG as base64 and writes it to `/output/entry.png`.
  Standard library only; no network, no external files.

## Run

```sh
python3 main.py          # writes /output/entry.png
OUTPUT_DIR=out python3 main.py   # local alternative
```

[![make.fun](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)
![rank](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/luoluo17386-lgtm/tiny-robot-crooked-loaf/rank.svg)
![reward](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/luoluo17386-lgtm/tiny-robot-crooked-loaf/reward.svg)
