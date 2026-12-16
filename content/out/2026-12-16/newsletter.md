# Mostly Pass: NFL Week 15 research, 2026-12-16

*Most games aren't bets.* Today's card: **0 BET · 8 LEAN · 8 PASS** across 16 games. All signals are PAPER, timestamped before kickoff, and graded automatically against the Pinnacle close.

## Bets

None. Our model has not beaten NFL closing lines out of sample, so it is not allowed to call anything a bet. What follows is research.

## Where the model disagrees on the spread (paper signals)

- Lions +4.5 -102 (lowvig): Pinnacle fair +101, model -142, would clear the BET bar at -126 or better
- Broncos -6.5 -105 (fanduel): Pinnacle fair -100, model -144, would clear the BET bar at -127 or better
- Colts -1 -103 (pinnacle): Pinnacle fair +103, model -124, would clear the BET bar at -110 or better
- Dolphins +13.5 -105 (lowvig): Pinnacle fair -101, model -125, would clear the BET bar at -111 or better
- Browns +3 -108 (pinnacle): Pinnacle fair -101, model -124, would clear the BET bar at -110 or better
- 49ers -11.5 +105 (pinnacle): Pinnacle fair +111, model -107, would clear the BET bar at +105 or better
- Panthers +3.5 -102 (lowvig): Pinnacle fair -102, model -112, would clear the BET bar at +101 or better
- Eagles +11.5 -110 (fanduel): Pinnacle fair -104, model -118, would clear the BET bar at -105 or better

## Every game: market vs model

| Game | Pinnacle spread (home) | Model spread (home) | Gap (pts) | Verdict |
| --- | --- | --- | --- | --- |
| 49ers @ Chargers | +11.5 | +12.1 | -0.6 | LEAN |
| Seahawks @ Eagles | +11.5 | +10.1 | +1.4 | LEAN |
| Bengals @ Panthers | +3.5 | +2.5 | +1 | LEAN |
| Browns @ Giants | -3 | -1.2 | -1.8 | LEAN |
| Colts @ Titans | +1 | +2.8 | -1.8 | LEAN |
| Dolphins @ Packers | -13.5 | -11.6 | -1.9 | LEAN |
| Broncos @ Raiders | +6.5 | +9.6 | -3.1 | LEAN |
| Lions @ Vikings | -4.5 | -1.5 | -3 | LEAN |
| Bears @ Bills | -2.5 | -3.5 | +1 | PASS |
| Jaguars @ Texans | -3.5 | +2.4 | -5.9 | PASS |
| Ravens @ Steelers | -2.5 | -7 | +4.5 | PASS |
| Falcons @ Commanders | -6 | -5.6 | -0.4 | PASS |
| Saints @ Buccaneers | -6.5 | -6.8 | +0.3 | PASS |
| Jets @ Cardinals | +4.5 | -1.2 | +5.7 | PASS |
| Cowboys @ Rams | -3.5 | -8.4 | +4.9 | PASS |
| Patriots @ Chiefs | -10.5 | -3.1 | -7.4 | PASS |

## Why we're passing

Saints @ Buccaneers: Pinnacle has Buccaneers -6.5; our model makes it -6.8. The best model edge on either side of the spread is -0.4%, under the 1.5% bar for even a paper signal. The price is fair, so not betting is the default.

## When the model is probably wrong

A big gap between our model and the sharp market usually means the model is missing information, such as a quarterback change or an injury, not that we found a mispricing. These games are automatic passes:

- Jaguars @ Texans: market -3.5, model +2.4 (gap -5.9 pts)
- Ravens @ Steelers: market -2.5, model -7 (gap +4.5 pts)
- Jets @ Cardinals: market +4.5, model -1.2 (gap +5.7 pts)
- Cowboys @ Rams: market -3.5, model -8.4 (gap +4.9 pts)
- Patriots @ Chiefs: market -10.5, model -3.1 (gap -7.4 pts)

## The record

BET: none (the model has not earned BETs) · LEAN paper signals: 3-1-0, mean CLV n/a (n=0)

---
How this works: https://mostlypass.pages.dev/methodology/ · Every row: https://mostlypass.pages.dev/record/record.csv
Research, not betting advice. Paper signals only. 21+. Gambling problem? Call 1-800-GAMBLER.