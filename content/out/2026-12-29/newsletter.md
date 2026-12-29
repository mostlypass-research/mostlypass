# Mostly Pass: NFL Week 17 research, 2026-12-29

*Most games aren't bets.* Today's card: **0 BET · 4 LEAN · 12 PASS** across 16 games. All signals are PAPER, timestamped before kickoff, and graded automatically against the Pinnacle close.

## Bets

None. Our model has not beaten NFL closing lines out of sample, so it is not allowed to call anything a bet. What follows is research.

## Where the model disagrees on the spread (paper signals)

- Lions +4.5 -104 (pinnacle): Pinnacle fair +102, model -129, would clear the BET bar at -115 or better
- Seahawks -3.5 +107 (pinnacle): Pinnacle fair +113, model -108, would clear the BET bar at +105 or better
- Ravens +10 -124 (pinnacle): Pinnacle fair -116, model -142, would clear the BET bar at -126 or better
- Browns -4.5 -106 (pinnacle): Pinnacle fair -100, model -113, would clear the BET bar at -101 or better

## Every game: market vs model

| Game | Pinnacle spread (home) | Model spread (home) | Gap (pts) | Verdict |
| --- | --- | --- | --- | --- |
| Ravens @ Bengals | -10 | -7 | -3 | LEAN |
| Seahawks @ Panthers | +3.5 | +4.1 | -0.6 | LEAN |
| Colts @ Browns | -4.5 | -5.6 | +1.1 | LEAN |
| Lions @ Bears | -4.5 | -2.3 | -2.2 | LEAN |
| Commanders @ Jaguars | -7 | -9.1 | +2.1 | PASS |
| Chiefs @ Chargers | +7 | +7.6 | -0.6 | PASS |
| Rams @ Buccaneers | +3.5 | +4 | -0.5 | PASS |
| Vikings @ Jets | +4.5 | +3.9 | +0.6 | PASS |
| Giants @ Cowboys | -3 | +0.4 | -3.4 | PASS |
| Steelers @ Titans | +1 | +7.5 | -6.5 | PASS |
| Bills @ Dolphins | +17 | +17.1 | -0.1 | PASS |
| Saints @ Falcons | +2.5 | +0.1 | +2.4 | PASS |
| Raiders @ Cardinals | +5.5 | +1.5 | +4 | PASS |
| Eagles @ 49ers | -17.5 | -15.8 | -1.7 | PASS |
| Broncos @ Patriots | +3 | +1.7 | +1.3 | PASS |
| Texans @ Packers | -3.5 | -2.8 | -0.7 | PASS |

## Why we're passing

Bills @ Dolphins: Pinnacle has Dolphins +17; our model makes it +17.1. The best model edge on either side of the spread is -1.0%, under the 1.5% bar for even a paper signal. The price is fair, so not betting is the default.

## When the model is probably wrong

A big gap between our model and the sharp market usually means the model is missing information, such as a quarterback change or an injury, not that we found a mispricing. These games are automatic passes:

- Commanders @ Jaguars: market -7, model -9.1 (gap +2.1 pts)
- Giants @ Cowboys: market -3, model +0.4 (gap -3.4 pts)
- Steelers @ Titans: market +1, model +7.5 (gap -6.5 pts)
- Saints @ Falcons: market +2.5, model +0.1 (gap +2.4 pts)
- Raiders @ Cardinals: market +5.5, model +1.5 (gap +4 pts)

## The record

BET: none (the model has not earned BETs) · LEAN paper signals: 3-1-0, mean CLV n/a (n=0)

---
How this works: https://mostlypass.pages.dev/methodology/ · Every row: https://mostlypass.pages.dev/record/record.csv
Research, not betting advice. Paper signals only. 21+. Gambling problem? Call 1-800-GAMBLER.