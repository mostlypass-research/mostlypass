# Mostly Pass: NFL Week 13 research, 2026-12-03

*Most games aren't bets.* Today's card: **0 BET · 8 LEAN · 6 PASS** across 14 games. All signals are PAPER, timestamped before kickoff, and graded automatically against the Pinnacle close.

## Bets

None. Our model has not beaten NFL closing lines out of sample, so it is not allowed to call anything a bet. What follows is research.

## Where the model disagrees on the spread (paper signals)

- Commanders -3.5 -105 (lowvig): Pinnacle fair -100, model -147, would clear the BET bar at -130 or better
- Seahawks -6.5 -105 (lowvig): Pinnacle fair +101, model -146, would clear the BET bar at -129 or better
- Cardinals +4.5 -103 (lowvig): Pinnacle fair -100, model -131, would clear the BET bar at -116 or better
- Lions -5.5 -101 (pinnacle): Pinnacle fair +105, model -121, would clear the BET bar at -108 or better
- Dolphins +17 -114 (pinnacle): Pinnacle fair -107, model -137, would clear the BET bar at -121 or better
- Browns +7 -104 (lowvig): Pinnacle fair -104, model -122, would clear the BET bar at -108 or better
- Chargers +6.5 +100 (lowvig): Pinnacle fair -100, model -112, would clear the BET bar at +100 or better
- Saints +6 -109 (lowvig): Pinnacle fair -103, model -121, would clear the BET bar at -107 or better

## Every game: market vs model

| Game | Pinnacle spread (home) | Model spread (home) | Gap (pts) | Verdict |
| --- | --- | --- | --- | --- |
| Packers @ Saints | +6 | +4.4 | +1.6 | LEAN |
| Commanders @ Titans | +3.5 | +6.7 | -3.2 | LEAN |
| Bengals @ Browns | +7 | +5.3 | +1.7 | LEAN |
| Lions @ Falcons | +5.5 | +7.1 | -1.6 | LEAN |
| Chargers @ Buccaneers | -6.5 | -5.5 | -1 | LEAN |
| Dolphins @ Broncos | -17 | -14.4 | -2.6 | LEAN |
| Eagles @ Cardinals | +4.5 | +2.2 | +2.3 | LEAN |
| Cowboys @ Seahawks | -6.5 | -9.7 | +3.2 | LEAN |
| Chiefs @ Rams | +1.5 | -3.9 | +5.4 | PASS |
| Jaguars @ Bears | -3 | -2.7 | -0.3 | PASS |
| 49ers @ Giants | +6 | +6 | PK | PASS |
| Bills @ Patriots | +10 | +4.8 | +5.2 | PASS |
| Panthers @ Vikings | -7 | -7.2 | +0.2 | PASS |
| Texans @ Steelers | +2.5 | -2.6 | +5.1 | PASS |

## Why we're passing

49ers @ Giants: Pinnacle has Giants +6; our model makes it +6. The best model edge on either side of the spread is 0.1%, under the 1.5% bar for even a paper signal. The price is fair, so not betting is the default.

## When the model is probably wrong

A big gap between our model and the sharp market usually means the model is missing information, such as a quarterback change or an injury, not that we found a mispricing. These games are automatic passes:

- Chiefs @ Rams: market +1.5, model -3.9 (gap +5.4 pts)
- Bills @ Patriots: market +10, model +4.8 (gap +5.2 pts)
- Texans @ Steelers: market +2.5, model -2.6 (gap +5.1 pts)

## The record

BET: none (the model has not earned BETs) · LEAN paper signals: 3-1-0, mean CLV n/a (n=0)

---
How this works: https://mostlypass.pages.dev/methodology/ · Every row: https://mostlypass.pages.dev/record/record.csv
Research, not betting advice. Paper signals only. 21+. Gambling problem? Call 1-800-GAMBLER.