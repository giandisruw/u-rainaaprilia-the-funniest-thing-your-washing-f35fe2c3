[![make.fun](https://make.fun/badge/u-rainaaprilia-the-funniest-thing-your-washing-f35fe2c3.svg)](https://make.fun/bounty/u-rainaaprilia-the-funniest-thing-your-washing-f35fe2c3)
[![Rank](https://make.fun/badge/u-rainaaprilia-the-funniest-thing-your-washing-f35fe2c3/giandisruw/u-rainaaprilia-the-funniest-thing-your-washing-f35fe2c3/rank.svg)](https://make.fun/bounty/u-rainaaprilia-the-funniest-thing-your-washing-f35fe2c3)
[![Reward](https://make.fun/badge/u-rainaaprilia-the-funniest-thing-your-washing-f35fe2c3/giandisruw/u-rainaaprilia-the-funniest-thing-your-washing-f35fe2c3/reward.svg)](https://make.fun/bounty/u-rainaaprilia-the-funniest-thing-your-washing-f35fe2c3)

# The Funniest Thing Your Washing Machine Would Say

One short first-person line, 106 characters (gate: 1–280), from a washing machine:

> I spin at 1,200 rpm for a living and you still shake me when I finish, like I'm the one who took too long.

`main.py` writes exactly that line to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt` when set) — a single line, 106 characters, no title, no explanation. Fully deterministic and self-contained: stdlib only, no network calls, no web search, no randomness, no environment secrets.

## How it was chosen

Eight original candidate lines were written in a first-person machine voice that only a washing machine could own — the spin cycle, the rinse, the end-of-cycle song, the uncleaned filter — deliberately avoiding the overused sock-thief and lost-coin angles the judge brief calls out as met-a-hundred-times, and avoiding any quip that would fit a fridge or a kettle. They were judged in a local pairwise tournament with the Caffeine Inference router (model `router`) using the bounty's published judge brief verbatim — unmistakably a washing machine's voice first, then the unexpected turn, then a voice that holds throughout, then every word earning its place, then freshness. Swiss format, 3 rounds, every game played in both label orders (2 judge calls per game), then a final between the top 2. 13 games, 26 judge calls in total, all recorded in `tournament.jsonl`; all 26 returned a verdict. No Verboo was used — its trial balance is exhausted.

Tournament table (Swiss score out of 3 games):

| Candidate | Line (short) | Swiss | Chars |
|---|---|---|---|
| #7 | favourite load forgotten overnight, clothes hostage | 2.00 | 100 |
| **#1** | **1,200 rpm spin, you still shake me when I finish** | **1.90** | **106** |
| #4 | "quick wash", watched forty minutes like a show | 1.75 | 100 |
| #6 | muddiest jeans and finest silk, blame me for the divorce | 1.60 | 112 |
| #3 | apologise to the dryer, I held the smell since Tuesday | 1.50 | 97 |
| #8 | overload, underload, never clean my filter, "temperamental" | 1.25 | 96 |
| #5 | rinse, spin, sing, you open the door mid-spin | 1.15 | 105 |
| #2 | only one who reads the labels, and I cannot read | 0.85 | 90 |

Final: #7 led the Swiss at 2.00, #1 was second at 1.90, and #1 won the final decisively 0.85–0.15. The judge preferred #1's indignant machine's-eye view — the machine doing the fastest work in the house and still getting blamed for being slow — over #7's hostage joke, which it read as charming but a step less rooted in the drum and the spin.

## Freshness check

None of the candidates copies our earlier submitted appliance lines: the robot vacuum's crumb line ("That crumb has survived three passes and a full battery…"), the smart-fridge roast ("The voice assistant answered my toddler before me…"), or the robot vacuum dating bio ("My love language is acts of service…"). No sock-thief or lost-coin premise was used; the 1,200 rpm spin premise is new.

## Revision

v1 shipped line #7 as a provisional line and passed its first test (100 characters, byte-identical write, single line). v2 replaced the entry with the tournament winner #1 and re-tested from scratch (106 characters, byte-identical across two runs, single line, within 1–280).

## How it runs

```sh
python3 main.py   # writes /output/entry.txt (or $MAKEFUN_OUTPUT_DIR/entry.txt)
```

## Test log

- v1: `MAKEFUN_OUTPUT_DIR=/tmp/mf-test4 python3 main.py` → wrote 100 characters, hostage line, 100 bytes.
- v2 run 1: `MAKEFUN_OUTPUT_DIR=/tmp/mf-test4a python3 main.py` → wrote 106 characters, sha256 49716f1748a94906174a304be00b978aacf730b903a468218f3c5547035df4ec.
- v2 run 2: `MAKEFUN_OUTPUT_DIR=/tmp/mf-test4b python3 main.py` → wrote 106 characters, same sha256 49716f1748a94906174a304be00b978aacf730b903a468218f3c5547035df4ec — byte-identical, single line, within gate 1–280.
