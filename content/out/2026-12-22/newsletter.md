# Mostly Pass: NFL Week 16 research, 2026-12-22

*Most games aren't bets.* Today's card: **0 BET · 11 LEAN · 5 PASS** across 16 games. All signals are PAPER, timestamped before kickoff, and graded automatically against the Pinnacle close.

## Bets

None. Our model has not beaten NFL closing lines out of sample, so it is not allowed to call anything a bet. What follows is research.

## Where the model disagrees on the spread (paper signals)

- Bears -3.5 -103 (lowvig): Pinnacle fair +102, model -146, would clear the BET bar at -129 or better
- Dolphins +4 +100 (lowvig): Pinnacle fair +102, model -138, would clear the BET bar at -122 or better
- Jaguars -3.5 -110 (pinnacle): Pinnacle fair -104, model -151, would clear the BET bar at -133 or better
- Eagles +7.5 -114 (pinnacle): Pinnacle fair -107, model -155, would clear the BET bar at -137 or better
- Browns +2.5 +103 (lowvig): Pinnacle fair +109, model -125, would clear the BET bar at -111 or better
- Falcons +3 -114 (pinnacle): Pinnacle fair -107, model -146, would clear the BET bar at -129 or better
- Seahawks -3.5 +101 (pinnacle): Pinnacle fair +107, model -118, would clear the BET bar at -104 or better
- Colts +7.5 -115 (betrivers): Pinnacle fair -114, model -134, would clear the BET bar at -119 or better

## Every game: market vs model

| Game | Pinnacle spread (home) | Model spread (home) | Gap (pts) | Verdict |
| --- | --- | --- | --- | --- |
| Texans @ Eagles | +7.5 | +3.8 | +3.7 | LEAN |
| Packers @ Bears | -3.5 | -6.7 | +3.2 | LEAN |
| Bills @ Broncos | +3 | +2 | +1 | LEAN |
| Rams @ Seahawks | -3.5 | -4.9 | +1.4 | LEAN |
| Bengals @ Colts | +7.5 | +5 | +2.5 | LEAN |
| Commanders @ Vikings | -7 | -8.6 | +1.6 | LEAN |
| Browns @ Ravens | -2.5 | -0.6 | -1.9 | LEAN |
| Cardinals @ Saints | -6 | -5 | -1 | LEAN |
| Buccaneers @ Falcons | +3 | -0.2 | +3.2 | LEAN |
| Chargers @ Dolphins | +4 | +1.3 | +2.7 | LEAN |
| Jaguars @ Cowboys | +3.5 | +7 | -3.5 | LEAN |
| Patriots @ Jets | -2.5 | +6.1 | -8.6 | PASS |
| Panthers @ Steelers | +3 | -3.5 | +6.5 | PASS |
| Titans @ Raiders | -2.5 | -3.5 | +1 | PASS |
| 49ers @ Chiefs | +3 | +4.1 | -1.1 | PASS |
| Giants @ Lions | -5.5 | -8.7 | +3.2 | PASS |

## Why we're passing

Titans @ Raiders: Pinnacle has Raiders -2.5; our model makes it -3.5. The best model edge on either side of the spread is -0.4%, under the 1.5% bar for even a paper signal. The price is fair, so not betting is the default.

## When the model is probably wrong

A big gap between our model and the sharp market usually means the model is missing information, such as a quarterback change or an injury, not that we found a mispricing. These games are automatic passes:

- Patriots @ Jets: market -2.5, model +6.1 (gap -8.6 pts)
- Panthers @ Steelers: market +3, model -3.5 (gap +6.5 pts)
- Giants @ Lions: market -5.5, model -8.7 (gap +3.2 pts)

## The record

BET: none (the model has not earned BETs) · LEAN paper signals: 3-1-0, mean CLV n/a (n=0)

---
How this works: https://mostlypass.pages.dev/methodology/ · Every row: https://mostlypass.pages.dev/record/record.csv
Research, not betting advice. Paper signals only. 21+. Gambling problem? Call 1-800-GAMBLER.