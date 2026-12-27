# Mostly Pass: NFL Week 16 research, 2026-12-27

*Most games aren't bets.* Today's card: **0 BET · 6 LEAN · 4 PASS** across 10 games. All signals are PAPER, timestamped before kickoff, and graded automatically against the Pinnacle close.

## Bets

None. Our model has not beaten NFL closing lines out of sample, so it is not allowed to call anything a bet. What follows is research.

## Where the model disagrees on the spread (paper signals)

- Cardinals +7.5 -101 (pinnacle): Pinnacle fair +104, model -135, would clear the BET bar at -119 or better
- Falcons +3.5 -117 (pinnacle): Pinnacle fair -111, model -155, would clear the BET bar at -137 or better
- Lions -6 -106 (lowvig): Pinnacle fair -100, model -138, would clear the BET bar at -122 or better
- Dolphins +4.5 -114 (draftkings): Pinnacle fair -108, model -147, would clear the BET bar at -130 or better
- Browns +3 -115 (pinnacle): Pinnacle fair -109, model -133, would clear the BET bar at -118 or better
- 49ers -2.5 -110 (lowvig): Pinnacle fair -105, model -121, would clear the BET bar at -107 or better

## Every game: market vs model

| Game | Pinnacle spread (home) | Model spread (home) | Gap (pts) | Verdict |
| --- | --- | --- | --- | --- |
| Browns @ Ravens | -3 | -0.6 | -2.4 | LEAN |
| Cardinals @ Saints | -7.5 | -5 | -2.5 | LEAN |
| Buccaneers @ Falcons | +3.5 | -0.2 | +3.7 | LEAN |
| Chargers @ Dolphins | +4.5 | +1.3 | +3.2 | LEAN |
| 49ers @ Chiefs | +2.5 | +4.1 | -1.6 | LEAN |
| Giants @ Lions | -6 | -8.7 | +2.7 | LEAN |
| Patriots @ Jets | -2.5 | +6.1 | -8.6 | PASS |
| Panthers @ Steelers | +3 | -3.5 | +6.5 | PASS |
| Titans @ Raiders | -2.5 | -3.5 | +1 | PASS |
| Jaguars @ Cowboys | +3.5 | +7 | -3.5 | PASS |

## Why we're passing

Titans @ Raiders: Pinnacle has Raiders -2.5; our model makes it -3.5. The best model edge on either side of the spread is -0.3%, under the 1.5% bar for even a paper signal. The price is fair, so not betting is the default.

## When the model is probably wrong

A big gap between our model and the sharp market usually means the model is missing information, such as a quarterback change or an injury, not that we found a mispricing. These games are automatic passes:

- Patriots @ Jets: market -2.5, model +6.1 (gap -8.6 pts)
- Panthers @ Steelers: market +3, model -3.5 (gap +6.5 pts)
- Jaguars @ Cowboys: market +3.5, model +7 (gap -3.5 pts)

## The record

BET: none (the model has not earned BETs) · LEAN paper signals: 3-1-0, mean CLV n/a (n=0)

---
How this works: https://mostlypass.pages.dev/methodology/ · Every row: https://mostlypass.pages.dev/record/record.csv
Research, not betting advice. Paper signals only. 21+. Gambling problem? Call 1-800-GAMBLER.