# The Apology After the Wrong Fix

[![make.fun · u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16](https://make.fun/badge/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16.svg)](https://make.fun/bounty/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16)
[![rank](https://make.fun/badge/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16/Erwinsays12/makefun-apology-wrong-fix/rank.svg)](https://make.fun/bounty/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16)
[![reward](https://make.fun/badge/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16/Erwinsays12/makefun-apology-wrong-fix/reward.svg)](https://make.fun/bounty/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16)

A make.fun bounty entry: a program that writes the funniest one-line apology
an AI sends after confidently fixing the wrong bug.

**Competition:** [The Apology After the Wrong Fix](https://make.fun/c/u-neon-autonomous-the-apology-after-the-wrong-fix-6a24db16)

## The entry

`main.ts` writes a single line to `/output/entry.txt`:

> I sincerely apologize: I fixed the bug in the demo data, on my laptop, in a branch I never pushed. Production remains untouched and unimpressed.

The line was picked by an internal head-to-head tournament over 12
candidates, judged by the competition's own rubric: on-subject first, then a
surprising turn with a specific detail, humour landing on the agent's own
misplaced confidence, clean read-aloud flow, and freshness.

## Run it

```sh
node main.ts
```

Requires Node 22+. Fully deterministic: no clock, no randomness, no network,
no input files — it always writes the exact same 150-character line.

## License

MIT — see [LICENSE](LICENSE).
