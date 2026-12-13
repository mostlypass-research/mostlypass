# Mostly Pass: NFL Week 14 research, 2026-12-12

*Most games aren't bets.* Today's card: **0 BET · 7 LEAN · 7 PASS** across 14 games. All signals are PAPER, timestamped before kickoff, and graded automatically against the Pinnacle close.

## Bets

None. Our model has not beaten NFL closing lines out of sample, so it is not allowed to call anything a bet. What follows is research.

## Where the model disagrees on the spread (paper signals)

- Browns -3.5 +109 (pinnacle): Pinnacle fair +115, model -121, would clear the BET bar at -108 or better
- Bengals +2.5 -101 (pinnacle): Pinnacle fair +105, model -129, would clear the BET bar at -114 or better
- Eagles -3 +104 (pinnacle): Pinnacle fair +110, model -118, would clear the BET bar at -104 or better
- Bills -2.5 -109 (lowvig): Pinnacle fair -105, model -129, would clear the BET bar at -114 or better
- Raiders -3 -105 (lowvig): Pinnacle fair -104, model -116, would clear the BET bar at -103 or better
- Buccaneers +2.5 -104 (lowvig): Pinnacle fair -104, model -114, would clear the BET bar at -101 or better
- Commanders +3 -103 (lowvig): Pinnacle fair +102, model -112, would clear the BET bar at +101 or better

## Every game: market vs model

| Game | Pinnacle spread (home) | Model spread (home) | Gap (pts) | Verdict |
| --- | --- | --- | --- | --- |
| Chiefs @ Bengals | +2.5 | +0.4 | +2.1 | LEAN |
| Colts @ Eagles | -3 | -4.4 | +1.4 | LEAN |
| Texans @ Commanders | +3 | +2 | +1 | LEAN |
| Buccaneers @ Ravens | -2.5 | -1.4 | -1.1 | LEAN |
| Falcons @ Browns | -3.5 | -5.1 | +1.6 | LEAN |
| Chargers @ Raiders | -3 | -4.3 | +1.3 | LEAN |
| Bills @ Packers | +2.5 | +4.7 | -2.2 | LEAN |
| Bears @ Dolphins | +17 | +13.1 | +3.9 | PASS |
| Broncos @ Jets | +3 | +9.1 | -6.1 | PASS |
| Titans @ Lions | -10 | -15.8 | +5.8 | PASS |
| Saints @ Panthers | -6 | -6.2 | +0.2 | PASS |
| Rams @ 49ers | -6 | -5.4 | -0.6 | PASS |
| Giants @ Seahawks | -10 | -9.1 | -0.9 | PASS |
| Steelers @ Jaguars | -6.5 | -3.1 | -3.4 | PASS |

## Why we're passing

Saints @ Panthers: Pinnacle has Panthers -6; our model makes it -6.2. The best model edge on either side of the spread is 0.5%, under the 1.5% bar for even a paper signal. The price is fair, so not betting is the default.

## When the model is probably wrong

A big gap between our model and the sharp market usually means the model is missing information, such as a quarterback change or an injury, not that we found a mispricing. These games are automatic passes:

- Bears @ Dolphins: market +17, model +13.1 (gap +3.9 pts)
- Broncos @ Jets: market +3, model +9.1 (gap -6.1 pts)
- Titans @ Lions: market -10, model -15.8 (gap +5.8 pts)
- Steelers @ Jaguars: market -6.5, model -3.1 (gap -3.4 pts)

## The record

BET: none (the model has not earned BETs) · LEAN paper signals: 3-1-0, mean CLV n/a (n=0)

---
How this works: https://mostlypass.pages.dev/methodology/ · Every row: https://mostlypass.pages.dev/record/record.csv
Research, not betting advice. Paper signals only. 21+. Gambling problem? Call 1-800-GAMBLER.