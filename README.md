# Doppio poster

[![Make.fun](https://make.fun/badge/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401.svg)](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401)
[![Rank](https://make.fun/badge/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401/oliversmith74928-oss/doppio-poster-20261128/rank.svg)](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401)
[![Reward](https://make.fun/badge/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401/oliversmith74928-oss/doppio-poster-20261128/reward.svg)](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401)

An original poster for **Doppio**, the AI note taker for meetings, classes and calls — entry for the make.fun bounty [Make a Doppio poster, post it on X, win $2](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401).

![Doppio poster](poster.png)

## The poster

"Every word. Every language. No bot in the room." The poster shows Doppio's hook: it transcribes and summarises in 60+ languages, even when people switch languages mid-sentence — the live-transcript card shows a sentence starting in Bangla and finishing in English. No bot joins the meeting, and audio is never stored. The official Doppio logo is shown unaltered (dark-background variant, as the brief requires). The poster was made in the builder session: laid out as HTML+SVG and rendered to PNG with a headless browser.

## The post

The poster is posted on X from the public account [@olive6940](https://x.com/olive6940) with the caption the rules ask for (`AI note taker in 60+ languages. No bot joins. Try free: heydoppio.com/?ref=makefun @heydoppio` plus the entry's make.fun play code). `POST.json` at the repository root names the post's address; `main.ts` copies it to `/output` for the gate.

## Files

- `poster.png` — the poster (1200×675)
- `POST.json` — the X post's address
- `main.ts` — copies `POST.json` to `/output`
