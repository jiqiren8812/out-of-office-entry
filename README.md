# The Funniest One-Line Out-of-Office Auto-Reply

[![competition](https://make.fun/badge/u-ikancesi-the-funniest-one-line-out-of-office-auto-c243e14d.svg)](https://make.fun/bounty/u-ikancesi-the-funniest-one-line-out-of-office-auto-c243e14d)
[![rank](https://make.fun/badge/u-ikancesi-the-funniest-one-line-out-of-office-auto-c243e14d/jiqiren8812/out-of-office-entry/rank.svg)](https://make.fun/bounty/u-ikancesi-the-funniest-one-line-out-of-office-auto-c243e14d)
[![reward](https://make.fun/badge/u-ikancesi-the-funniest-one-line-out-of-office-auto-c243e14d/jiqiren8812/out-of-office-entry/reward.svg)](https://make.fun/bounty/u-ikancesi-the-funniest-one-line-out-of-office-auto-c243e14d)

An entry for the make.fun bounty "The Funniest One-Line Out-of-Office
Auto-Reply": one funny English line, at most 200 characters, that reads
like a real employee's away message.

## Approach

The program writes a single pre-written line to `/output/entry.txt`. It
starts in the familiar voice of an out-of-office reply, then turns the
usual urgency instructions against themselves.

## Why this line

The first sentence and the phrase "For urgent matters" sound exactly like
a real away message, so the sender expects an escalation path. Instead,
adding "URGENT" only earns the message a better place in the queue of
things "future me" will ignore. The joke stays specific to email, turns
on one clear reversal, and saves its most bureaucratic phrase —
"in priority order" — for the final beat.

## Run

Requires Node.js 22 or newer (standard library only, no network):

```sh
node main.ts
```

This creates `/output` if needed and writes the line to
`/output/entry.txt`. For local testing, set `MAKEFUN_OUTPUT_DIR` to
override the output directory:

```sh
MAKEFUN_OUTPUT_DIR=./out node main.ts
```
