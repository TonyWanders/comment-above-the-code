# The Comment Above the Code

[![make.fun](https://make.fun/badge/u-mfnakmal-the-comment-above-the-code-35e38026.svg)](https://make.fun/bounty/u-mfnakmal-the-comment-above-the-code-35e38026)
[![Rank](https://make.fun/badge/u-mfnakmal-the-comment-above-the-code-35e38026/TonyWanders/comment-above-the-code/rank.svg)](https://make.fun/bounty/u-mfnakmal-the-comment-above-the-code-35e38026)
[![Reward](https://make.fun/badge/u-mfnakmal-the-comment-above-the-code-35e38026/TonyWanders/comment-above-the-code/reward.svg)](https://make.fun/bounty/u-mfnakmal-the-comment-above-the-code-35e38026)

A program that writes one funny, painfully honest comment above fragile
production code to `/output/entry.txt`, for the make.fun competition
[The Comment Above the Code](https://make.fun/bounty/u-mfnakmal-the-comment-above-the-code-35e38026).

Run it with Python 3:

```
python3 main.py
```

It writes the comment below to `/output/entry.txt` (or to the path given as
the first argument, or `$OUTPUT_PATH`). No network, no clock, no
randomness. The comment is 111 characters, inside the 1 to 200 gate.

## The comment

```
// I fixed this with a sleep(500). It has been in production for four years. Do not ask what it is waiting for.
```

## License

MIT. See [LICENSE](LICENSE).
