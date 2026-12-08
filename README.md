[![make.fun · u-gabrieldo-one-shot-typescript-prompt-formula-7166b351](https://make.fun/badge/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351.svg)](https://make.fun/bounty/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351?utm_source=github&utm_medium=readme&utm_campaign=u-gabrieldo-one-shot-typescript-prompt-formula-7166b351)
[![rank](https://make.fun/badge/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351/mizuseii/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351/rank.svg)](https://make.fun/bounty/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gabrieldo-one-shot-typescript-prompt-formula-7166b351)
[![reward](https://make.fun/badge/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351/mizuseii/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351/reward.svg)](https://make.fun/bounty/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351?utm_source=github&utm_medium=readme&utm_campaign=u-gabrieldo-one-shot-typescript-prompt-formula-7166b351)

# One-Shot TypeScript Prompt Formula

A reusable prompt formula for the make.fun [u-gabrieldo-one-shot-typescript-prompt-formula-7166b351](https://make.fun/bounty/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351) bounty ("One-Shot TypeScript Prompt Formula"). Paste it to an AI coding agent before a sprint and it ships a clean, zero-bug TypeScript app in one pass.

**Repository owner:** [mizuseii](https://github.com/mizuseii)
**Intended public repo:** https://github.com/mizuseii/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351
**License:** MIT

## The formula

Fill in `[APP]`, `[FEATURE]` and `[STACK]`, then hand the agent its role (senior TypeScript engineer), hard rules (strict mode, no `any`, no `as any`, no `@ts-ignore`, no `@ts-expect-error`, typed errors everywhere, no silent catches, no TODOs), small pure functions, a test for every behaviour including edge cases and failures, and a non-negotiable gate — `tsc --noEmit`, lint, build and test, all passing with zero warnings — plus a verification loop: show the passing output, list what was verified, and never claim shipped until every gate passes.

## Run it

`main.ts` (Node 22, no dependencies) writes the formula to `/output/entry.txt`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

The output is UTF-8 text, 760 characters, no trailing newline — inside the bounty gate of 1–1000 characters.
