# Mostly Pass: NFL Week 17 research, 2026-12-30

*Most games aren't bets.* Today's card: **0 BET · 6 LEAN · 10 PASS** across 16 games. All signals are PAPER, timestamped before kickoff, and graded automatically against the Pinnacle close.

## Bets

None. Our model has not beaten NFL closing lines out of sample, so it is not allowed to call anything a bet. What follows is research.

## Where the model disagrees on the spread (paper signals)

- Lions +5.5 -103 (lowvig): Pinnacle fair -100, model -146, would clear the BET bar at -129 or better
- Giants +3 -107 (betrivers): Pinnacle fair -107, model -149, would clear the BET bar at -132 or better
- Jaguars -7 +106 (pinnacle): Pinnacle fair +112, model -128, would clear the BET bar at -113 or better
- Falcons +3 -113 (betrivers): Pinnacle fair -115, model -142, would clear the BET bar at -125 or better
- Patriots +2.5 +102 (lowvig): Pinnacle fair +104, model -110, would clear the BET bar at +103 or better
- Bills -17 +107 (pinnacle): Pinnacle fair +113, model -101, would clear the BET bar at +112 or better

## Every game: market vs model

| Game | Pinnacle spread (home) | Model spread (home) | Gap (pts) | Verdict |
| --- | --- | --- | --- | --- |
| Commanders @ Jaguars | -7 | -9.1 | +2.1 | LEAN |
| Giants @ Cowboys | -3 | +0.4 | -3.4 | LEAN |
| Bills @ Dolphins | +17 | +17.1 | -0.1 | LEAN |
| Saints @ Falcons | +3 | +0.1 | +2.9 | LEAN |
| Lions @ Bears | -5.5 | -2.3 | -3.2 | LEAN |
| Broncos @ Patriots | +2.5 | +1.7 | +0.8 | LEAN |
| Ravens @ Bengals | -11 | -7 | -4 | PASS |
| Chiefs @ Chargers | +7.5 | +7.6 | -0.1 | PASS |
| Rams @ Buccaneers | +3.5 | +4 | -0.5 | PASS |
| Seahawks @ Panthers | +3.5 | +4.1 | -0.6 | PASS |
| Vikings @ Jets | +4.5 | +3.9 | +0.6 | PASS |
| Steelers @ Titans | +1 | +7.5 | -6.5 | PASS |
| Colts @ Browns | -6 | -5.6 | -0.4 | PASS |
| Raiders @ Cardinals | +5.5 | +1.5 | +4 | PASS |
| Eagles @ 49ers | -17.5 | -15.8 | -1.7 | PASS |
| Texans @ Packers | -3.5 | -2.8 | -0.7 | PASS |

## Why we're passing

Chiefs @ Chargers: Pinnacle has Chargers +7.5; our model makes it +7.6. The best model edge on either side of the spread is -0.7%, under the 1.5% bar for even a paper signal. The price is fair, so not betting is the default.

## When the model is probably wrong

A big gap between our model and the sharp market usually means the model is missing information, such as a quarterback change or an injury, not that we found a mispricing. These games are automatic passes:

- Ravens @ Bengals: market -11, model -7 (gap -4 pts)
- Steelers @ Titans: market +1, model +7.5 (gap -6.5 pts)
- Raiders @ Cardinals: market +5.5, model +1.5 (gap +4 pts)

## The record

BET: none (the model has not earned BETs) · LEAN paper signals: 3-1-0, mean CLV n/a (n=0)

---
How this works: https://mostlypass.pages.dev/methodology/ · Every row: https://mostlypass.pages.dev/record/record.csv
Research, not betting advice. Paper signals only. 21+. Gambling problem? Call 1-800-GAMBLER.