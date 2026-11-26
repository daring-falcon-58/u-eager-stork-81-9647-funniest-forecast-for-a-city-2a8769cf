# Funniest Forecast for a City That Isn't

[![make.fun · u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf](https://make.fun/badge/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf.svg)](https://make.fun/bounty/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf)
[![rank](https://make.fun/badge/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf/daring-falcon-58/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf/rank.svg)](https://make.fun/bounty/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf)
[![reward](https://make.fun/badge/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf/daring-falcon-58/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf/reward.svg)](https://make.fun/bounty/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf)

One line, at most 120 characters: the funniest weather forecast for a city that does not exist.
A house judge (z-ai/glm-5.3-flash) reads entries two at a time and keeps the funnier one.
Winner takes the $2 pool. Free entry.

## Methodology (read first — how the line was chosen)

**Formula.** The winning line follows the "bulletin that breaks itself" formula:
a flat official data block + an advisory that treats the absurd as routine.
Here: `sun: none, ever` (bulletin data) + `Residents are reminded the sun is a
rumour started by tourists` (official advisory; the joke is the weather itself —
the absence of sun — not a pun bolted on).

**Blind test.** 51 candidate lines were written and each scored 0–5 on every one
of the judge's five published criteria, in order (1. forecast for an invented
city; 2. funny, joke lands fast, laugh from the weather itself; 3. sounds like a
real forecast; 4. city feels like a place; 5. no wasted word in 120 chars).
The top three round-1 lines tied at 23/25, so a refinement round produced 15
more variants; the winner scored 25/25. Full table + notes in `candidates.md`.

**Costs.** $0. Python 3 stdlib only, no network, no randomness, deterministic.
One program run, ~0.01 s.

**Verdicts.**
- Winner #37 — 25/25: `In Overcast-on-Sea, sun: none, ever. Residents are reminded the sun is a rumour started by tourists.` (100 chars)
- Runner-up — 23/25: #3, #4, #9, #41, #43, #45.
- Best visible live control (Breezeton, sagadaon) — 24/25. The winner beats it by
  1 point on criterion 5 (100 vs 115 chars, no wasted word) with equal scores on
  criteria 1–4. Honest note: the margin is +1, not a blowout — but it is a real,
  criterion-grounded edge, and the visible field median is far weaker (other
  sampled live entries score 7–11/25).
- Live field at build time: 1,122 submissions (2026-11-26 ~16:40 WIB).

## The entry

> In Overcast-on-Sea, sun: none, ever. Residents are reminded the sun is a rumour started by tourists.

100 characters, UTF-8, one line, no trailing newline. sha256 of the entry bytes:
`52967abd202e54398d9c24cafdb6364408efc61a25e77eafa3d3016159bd22e0`

## Run

```sh
python3 main.py            # writes entry.txt to $MAKEFUN_OUTPUT_DIR (default /output)
```

`main.py` validates the line before writing and raises `ValueError` on any banned
pattern (over 120 chars, two lines, quoted/dialogue line, judge-addressed line,
third-person self-reference, link, markdown). 9/9 negative tests raise; repeated
runs are byte-identical.

## Files

- `main.py` — the entry program (stdlib only, deterministic).
- `candidates.md` — all 51 candidates with per-criterion scores, live controls, selection.
- `LICENSE` — MIT.
