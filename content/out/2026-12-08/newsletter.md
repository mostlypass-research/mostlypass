# Mostly Pass: NFL Week 14 research, 2026-12-08

*Most games aren't bets.* Today's card: **0 BET · 10 LEAN · 5 PASS** across 15 games. All signals are PAPER, timestamped before kickoff, and graded automatically against the Pinnacle close.

## Bets

None. Our model has not beaten NFL closing lines out of sample, so it is not allowed to call anything a bet. What follows is research.

## Where the model disagrees on the spread (paper signals)

- Steelers +6.5 -101 (lowvig): Pinnacle fair -103, model -149, would clear the BET bar at -132 or better
- Dolphins +17.5 -120 (fanduel): Pinnacle fair -114, model -169, would clear the BET bar at -149 or better
- Bengals +2.5 +102 (pinnacle): Pinnacle fair +108, model -129, would clear the BET bar at -114 or better
- Eagles -3 +104 (lowvig): Pinnacle fair +110, model -118, would clear the BET bar at -104 or better
- Seahawks -7 -105 (pinnacle): Pinnacle fair +101, model -129, would clear the BET bar at -114 or better
- Bills -2.5 -110 (fanduel): Pinnacle fair -104, model -129, would clear the BET bar at -114 or better
- Raiders -3 +100 (lowvig): Pinnacle fair +104, model -116, would clear the BET bar at -103 or better
- Buccaneers +2.5 -105 (pinnacle): Pinnacle fair +101, model -114, would clear the BET bar at -101 or better

## Every game: market vs model

| Game | Pinnacle spread (home) | Model spread (home) | Gap (pts) | Verdict |
| --- | --- | --- | --- | --- |
| Chiefs @ Bengals | +2.5 | +0.4 | +2.1 | LEAN |
| Bears @ Dolphins | +17.5 | +13.1 | +4.4 | LEAN |
| Colts @ Eagles | -3 | -4.4 | +1.4 | LEAN |
| Buccaneers @ Ravens | -2.5 | -1.4 | -1.1 | LEAN |
| Falcons @ Browns | -4.5 | -5.1 | +0.6 | LEAN |
| Chargers @ Raiders | -3 | -4.3 | +1.3 | LEAN |
| Rams @ 49ers | -6.5 | -5.4 | -1.1 | LEAN |
| Giants @ Seahawks | -7 | -9.1 | +2.1 | LEAN |
| Bills @ Packers | +2.5 | +4.7 | -2.2 | LEAN |
| Steelers @ Jaguars | -6.5 | -3.1 | -3.4 | LEAN |
| Vikings @ Patriots | +5 | PK | +5 | PASS |
| Broncos @ Jets | +2.5 | +9.1 | -6.6 | PASS |
| Texans @ Commanders | +3 | +2 | +1 | PASS |
| Titans @ Lions | -8.5 | -15.8 | +7.3 | PASS |
| Saints @ Panthers | -5.5 | -6.2 | +0.7 | PASS |

## Why we're passing

Saints @ Panthers: Pinnacle has Panthers -5.5; our model makes it -6.2. The best model edge on either side of the spread is 1.0%, under the 1.5% bar for even a paper signal. The price is fair, so not betting is the default.

## When the model is probably wrong

A big gap between our model and the sharp market usually means the model is missing information, such as a quarterback change or an injury, not that we found a mispricing. These games are automatic passes:

- Vikings @ Patriots: market +5, model PK (gap +5 pts)
- Broncos @ Jets: market +2.5, model +9.1 (gap -6.6 pts)
- Titans @ Lions: market -8.5, model -15.8 (gap +7.3 pts)

## The record

BET: none (the model has not earned BETs) · LEAN paper signals: 3-1-0, mean CLV n/a (n=0)

---
How this works: https://mostlypass.pages.dev/methodology/ · Every row: https://mostlypass.pages.dev/record/record.csv
Research, not betting advice. Paper signals only. 21+. Gambling problem? Call 1-800-GAMBLER.