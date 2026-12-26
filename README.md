# Typing dots, then nothing

[![make.fun · u-jackxyz72-typing-dots-then-nothing-the-one-liner-530f6dc3](https://make.fun/badge/u-jackxyz72-typing-dots-then-nothing-the-one-liner-530f6dc3.svg)](https://make.fun/bounty/u-jackxyz72-typing-dots-then-nothing-the-one-liner-530f6dc3)
[![rank](https://make.fun/badge/u-jackxyz72-typing-dots-then-nothing-the-one-liner-530f6dc3/AARenor/mf_u_jackxyz72_typing_dots_then_n_1_0803/rank.svg)](https://make.fun/bounty/u-jackxyz72-typing-dots-then-nothing-the-one-liner-530f6dc3/leaderboard)
[![reward](https://make.fun/badge/u-jackxyz72-typing-dots-then-nothing-the-one-liner-530f6dc3/AARenor/mf_u_jackxyz72_typing_dots_then_n_1_0803/reward.svg)](https://make.fun/bounty/u-jackxyz72-typing-dots-then-nothing-the-one-liner-530f6dc3)

A minimal Python 3.13 entrypoint that uses only the standard library to emit one short text.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

This creates `out/` when necessary and writes `out/entry.txt`. The character count is printed to stderr. The output is UTF-8 encoded and ends immediately after the last character, with no trailing newline.

When `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR` is used if set; otherwise the program writes to `/output`.
