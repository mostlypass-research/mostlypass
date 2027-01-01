# Mostly Pass: NFL Week 17 research, 2027-01-01

*Most games aren't bets.* Today's card: **0 BET · 5 LEAN · 10 PASS** across 15 games. All signals are PAPER, timestamped before kickoff, and graded automatically against the Pinnacle close.

## Bets

None. Our model has not beaten NFL closing lines out of sample, so it is not allowed to call anything a bet. What follows is research.

## Where the model disagrees on the spread (paper signals)

- Cardinals +5.5 -115 (pinnacle): Pinnacle fair -108, model -161, would clear the BET bar at -142 or better
- Jaguars -7 +105 (lowvig): Pinnacle fair +110, model -128, would clear the BET bar at -113 or better
- Falcons +2.5 -106 (betrivers): Pinnacle fair -107, model -134, would clear the BET bar at -118 or better
- Patriots +2.5 +100 (lowvig): Pinnacle fair +102, model -110, would clear the BET bar at +103 or better
- Colts +6.5 -102 (pinnacle): Pinnacle fair +104, model -112, would clear the BET bar at +101 or better

## Every game: market vs model

| Game | Pinnacle spread (home) | Model spread (home) | Gap (pts) | Verdict |
| --- | --- | --- | --- | --- |
| Commanders @ Jaguars | -7 | -9.1 | +2.1 | LEAN |
| Saints @ Falcons | +2.5 | +0.1 | +2.4 | LEAN |
| Colts @ Browns | -6.5 | -5.6 | -0.9 | LEAN |
| Raiders @ Cardinals | +5.5 | +1.5 | +4 | LEAN |
| Broncos @ Patriots | +2.5 | +1.7 | +0.8 | LEAN |
| Chiefs @ Chargers | +7.5 | +7.6 | -0.1 | PASS |
| Rams @ Buccaneers | +3.5 | +4 | -0.5 | PASS |
| Seahawks @ Panthers | +4 | +4.1 | -0.1 | PASS |
| Vikings @ Jets | +4 | +3.9 | +0.1 | PASS |
| Giants @ Cowboys | -2.5 | +0.4 | -2.9 | PASS |
| Steelers @ Titans | +2.5 | +7.5 | -5 | PASS |
| Bills @ Dolphins | +17 | +17.1 | -0.1 | PASS |
| Lions @ Bears | -5.5 | -2.3 | -3.2 | PASS |
| Eagles @ 49ers | -16 | -15.8 | -0.2 | PASS |
| Texans @ Packers | -3.5 | -2.8 | -0.7 | PASS |

## Why we're passing

Chiefs @ Chargers: Pinnacle has Chargers +7.5; our model makes it +7.6. The best model edge on either side of the spread is 1.2%, under the 1.5% bar for even a paper signal. The price is fair, so not betting is the default.

## When the model is probably wrong

A big gap between our model and the sharp market usually means the model is missing information, such as a quarterback change or an injury, not that we found a mispricing. These games are automatic passes:

- Giants @ Cowboys: market -2.5, model +0.4 (gap -2.9 pts)
- Steelers @ Titans: market +2.5, model +7.5 (gap -5 pts)
- Lions @ Bears: market -5.5, model -2.3 (gap -3.2 pts)

## The record

BET: none (the model has not earned BETs) · LEAN paper signals: 3-1-0, mean CLV n/a (n=0)

---
How this works: https://mostlypass.pages.dev/methodology/ · Every row: https://mostlypass.pages.dev/record/record.csv
Research, not betting advice. Paper signals only. 21+. Gambling problem? Call 1-800-GAMBLER.