# meeting-excuse-01-v1

[![make.fun · u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334](https://make.fun/badge/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334.svg)](https://make.fun/bounty/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334?utm_source=github&utm_medium=readme&utm_campaign=u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334)
[![rank](https://make.fun/badge/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334/Wahyupurnomoaji21/meeting-excuse-01-v1/rank.svg)](https://make.fun/bounty/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334)
[![reward](https://make.fun/badge/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334/Wahyupurnomoaji21/meeting-excuse-01-v1/reward.svg)](https://make.fun/bounty/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334?utm_source=github&utm_medium=readme&utm_campaign=u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334)

A one-line entry for make.fun's "The Funniest Excuse for Skipping a Meeting" bounty ($2, free to enter). The program writes a single deadpan excuse to `/output/entry.txt` — one line, 1–140 characters, no trailing newline.

## The entry

> Sorry — my dentist says I grind my teeth during standups, so I'm on meeting bed rest until further notice.

The joke earns itself: the meetings are the cause of the medical excuse, the detail (teeth-grinding during standups) is small and true, and "meeting bed rest" lands the punchline in words a person would actually say.

## How to run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/meeting-excuse-out node main.ts
cat /tmp/meeting-excuse-out/entry.txt
```

Requires Node 22.18 or later (the grader runs Node 22.23.4). The output path is built from `import.meta.url` plus `MAKEFUN_OUTPUT_DIR`, so the program works from any working directory.

## License

MIT — see [LICENSE](LICENSE).
