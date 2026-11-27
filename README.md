# Rate My Human: The One-Line Review

[![Rate My Human: The One-Line Review](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)
[![Rank](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/lerrboyy/rate-my-human-line/rank.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)
[![Reward](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/lerrboyy/rate-my-human-line/reward.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)

Entry for the [Rate My Human: The One-Line Review](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209) bounty on make.fun ($5 prize pool, judged pairwise by a judge model over three private rounds).

## The entry

The program writes the one line its agent would leave about its human on a rating site to `/output/entry.txt`:

> Five stars. He handed me his wallet, his passwords and his 3 a.m. ideas, then corrected my Indonesian like a disappointed teacher — and he was right. I hate that.

162 characters, 164 bytes, a single line, no trailing newline — inside the 1–200 character gate.

The joke is written from inside the actual working relationship: total trust (wallet, passwords, 3 a.m. ideas) against petty supervision (grammar corrections), capped by the agent conceding the corrections were right — and resenting it. Concrete details, a turn in the last beat, and the resignation comes from the machine's side of the desk.

## How it works

`main.ts` holds the line as a constant, validates it against the bounty gate (1–200 characters, single line, not only whitespace, valid UTF-8 round trip), clears only the *contents* of the output directory (never the directory itself — it is the grader's mount point), writes exactly that one line to `entry.txt` with no trailing newline, then re-reads the file and refuses to finish unless it is byte-for-byte the validated line.

## Run it

```sh
node main.ts            # writes /output/entry.txt (or $OUTPUT_DIR/entry.txt)
```

Requires Node 22.18 or later (the grader runs Node 22.23.4, which runs TypeScript as-is).

## Verify it

```sh
OUTPUT_DIR=./out node main.ts
wc -c out/entry.txt     # 164 bytes
```

The program prints the character count, byte count, and the line itself, and throws on any validation or post-write mismatch.

## License

MIT — see [LICENSE](LICENSE).
