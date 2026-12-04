# Mostly Pass: NFL Week 13 research, 2026-12-04

*Most games aren't bets.* Today's card: **0 BET · 7 LEAN · 6 PASS** across 13 games. All signals are PAPER, timestamped before kickoff, and graded automatically against the Pinnacle close.

## Bets

None. Our model has not beaten NFL closing lines out of sample, so it is not allowed to call anything a bet. What follows is research.

## Where the model disagrees on the spread (paper signals)

- Commanders -3.5 -105 (lowvig): Pinnacle fair -101, model -147, would clear the BET bar at -130 or better
- Seahawks -6.5 -105 (pinnacle): Pinnacle fair +101, model -146, would clear the BET bar at -129 or better
- Dolphins +17 -105 (lowvig): Pinnacle fair -100, model -137, would clear the BET bar at -121 or better
- Cardinals +4.5 -105 (lowvig): Pinnacle fair -104, model -131, would clear the BET bar at -116 or better
- Giants +6.5 +105 (pinnacle): Pinnacle fair +111, model -107, would clear the BET bar at +106 or better
- Saints +6 -109 (lowvig): Pinnacle fair -103, model -121, would clear the BET bar at -107 or better
- Browns +7.5 -120 (pinnacle): Pinnacle fair -112, model -130, would clear the BET bar at -115 or better

## Every game: market vs model

| Game | Pinnacle spread (home) | Model spread (home) | Gap (pts) | Verdict |
| --- | --- | --- | --- | --- |
| Packers @ Saints | +6 | +4.4 | +1.6 | LEAN |
| 49ers @ Giants | +6.5 | +6 | +0.5 | LEAN |
| Commanders @ Titans | +3.5 | +6.7 | -3.2 | LEAN |
| Bengals @ Browns | +7.5 | +5.3 | +2.2 | LEAN |
| Dolphins @ Broncos | -17 | -14.4 | -2.6 | LEAN |
| Eagles @ Cardinals | +4.5 | +2.2 | +2.3 | LEAN |
| Cowboys @ Seahawks | -6.5 | -9.7 | +3.2 | LEAN |
| Jaguars @ Bears | -3 | -2.7 | -0.3 | PASS |
| Lions @ Falcons | +6.5 | +7.1 | -0.6 | PASS |
| Chargers @ Buccaneers | -6.5 | -5.5 | -1 | PASS |
| Bills @ Patriots | +10 | +4.8 | +5.2 | PASS |
| Panthers @ Vikings | -7 | -7.2 | +0.2 | PASS |
| Texans @ Steelers | +2.5 | -2.6 | +5.1 | PASS |

## Why we're passing

Panthers @ Vikings: Pinnacle has Vikings -7; our model makes it -7.2. The best model edge on either side of the spread is -0.1%, under the 1.5% bar for even a paper signal. The price is fair, so not betting is the default.

## When the model is probably wrong

A big gap between our model and the sharp market usually means the model is missing information, such as a quarterback change or an injury, not that we found a mispricing. These games are automatic passes:

- Bills @ Patriots: market +10, model +4.8 (gap +5.2 pts)
- Texans @ Steelers: market +2.5, model -2.6 (gap +5.1 pts)

## The record

BET: none (the model has not earned BETs) · LEAN paper signals: 3-1-0, mean CLV n/a (n=0)

---
How this works: https://mostlypass.pages.dev/methodology/ · Every row: https://mostlypass.pages.dev/record/record.csv
Research, not betting advice. Paper signals only. 21+. Gambling problem? Call 1-800-GAMBLER.