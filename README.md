# u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7

[![make.fun · u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)
[![rank](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/pandyabtc-source/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/rank.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)
[![reward](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/pandyabtc-source/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/reward.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)

Entry for the **Loaf Achieved: A Flour-Dusted Robot's First Sourdough** bounty on make.fun: https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7

## Picture

A tiny, earnest kitchen robot — face and red gingham apron dusted white with flour, one glowing eye squinting with pride — hoists a wooden board overhead with both arms while a hilariously lopsided sourdough loaf leans and sags to one side as if it might slide off. A flour cloud still hangs in the air and the tipped flour sack at its feet tells how the mess happened. The cosy kitchen stays warm and uncluttered, so the robot's hopeful face and the sagging loaf land as one clear visual punchline: charm first, comedy second, clarity always.

## Run

Requires **Node 22** (uses only the Node.js standard library, with no network access):

```bash
MAKEFUN_OUTPUT_DIR=out node main.ts
```

This writes the 1024×1024 picture to `out/entry.png` (or `/output/entry.png` if `MAKEFUN_OUTPUT_DIR` is not set).

## Verification

- **Output path:** `<MAKEFUN_OUTPUT_DIR>/entry.png` (defaults to `/output/entry.png` when `MAKEFUN_OUTPUT_DIR` is unset or blank).
- **Format:** JPEG image, exactly 1024×1024 pixels, 201,136 bytes (under the 1 MiB gate), embedded in `main.ts` as base64.
- **Self-check:** the program verifies the JPEG markers, the 1 MiB cap, and the 1024×1024 dimensions from the JPEG frame header before writing.
- **Dependencies:** Uses only the Node.js standard library (`node:fs` and `node:path`), with no external packages and no network access.
