# The Fridge Texts at 3AM

[![make.fun](https://make.fun/badge/u-jackxyz72-the-fridge-texts-at-3am-9738c6be.svg)](https://make.fun/bounty/u-jackxyz72-the-fridge-texts-at-3am-9738c6be)
[![rank](https://make.fun/badge/u-jackxyz72-the-fridge-texts-at-3am-9738c6be/emasinves0-commits/u-jackxyz72-the-fridge-texts-at-3am-9738c6be/rank.svg)](https://make.fun/bounty/u-jackxyz72-the-fridge-texts-at-3am-9738c6be)
[![reward](https://make.fun/badge/u-jackxyz72-the-fridge-texts-at-3am-9738c6be/emasinves0-commits/u-jackxyz72-the-fridge-texts-at-3am-9738c6be/reward.svg)](https://make.fun/bounty/u-jackxyz72-the-fridge-texts-at-3am-9738c6be)

> If anyone asks, you were never here, the cake arrived like that, and I have never seen that fork before in my life.

Bounty: https://make.fun/bounty/u-jackxyz72-the-fridge-texts-at-3am-9738c6be

## The joke

At 3am the fridge is not complaining, counting visits, or begging for cheese. It is the accomplice. It saw the owner, the cake, and the fork, and it is calmly rehearsing the alibi they will both stick to in the morning. The loyalty is the laugh: the one witness in the kitchen has already decided to lie.

## What main.ts does

`main.ts` is a dependency-free Node script (built-ins only, no Bun-only APIs, so it runs under both `node` and `bun`). It validates the entry against the bounty gate (not blank, at most 160 characters, a single line), writes it to `output/entry.txt` with no trailing newline, then reads the file back and fails if the bytes differ. `--self-test` checks that each bad input is rejected by the intended rule, that a 160-character entry is accepted, and that the real entry round-trips byte-identical through a temp dir.

## Usage

```
node main.ts              # writes output/entry.txt
node main.ts --self-test  # runs the checks
```
