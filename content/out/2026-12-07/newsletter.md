# Mostly Pass: NFL Week 14 research, 2026-12-07

*Most games aren't bets.* Today's card: **0 BET · 7 LEAN · 7 PASS** across 14 games. All signals are PAPER, timestamped before kickoff, and graded automatically against the Pinnacle close.

## Bets

None. Our model has not beaten NFL closing lines out of sample, so it is not allowed to call anything a bet. What follows is research.

## Where the model disagrees on the spread (paper signals)

- Dolphins +17.5 -120 (fanduel): Pinnacle fair -114, model -169, would clear the BET bar at -149 or better
- Bengals +2.5 +105 (pinnacle): Pinnacle fair +111, model -129, would clear the BET bar at -114 or better
- Bills -2.5 -106 (fanduel): Pinnacle fair -104, model -129, would clear the BET bar at -114 or better
- Eagles -3 -101 (pinnacle): Pinnacle fair +105, model -118, would clear the BET bar at -104 or better
- Raiders -3.5 +102 (pinnacle): Pinnacle fair +108, model -109, would clear the BET bar at +103 or better
- Rams +6 +101 (pinnacle): Pinnacle fair +107, model -107, would clear the BET bar at +106 or better
- Buccaneers +2 +100 (lowvig): Pinnacle fair +102, model -107, would clear the BET bar at +105 or better

## Every game: market vs model

| Game | Pinnacle spread (home) | Model spread (home) | Gap (pts) | Verdict |
| --- | --- | --- | --- | --- |
| Chiefs @ Bengals | +2.5 | +0.4 | +2.1 | LEAN |
| Bears @ Dolphins | +17.5 | +13.1 | +4.4 | LEAN |
| Colts @ Eagles | -3 | -4.4 | +1.4 | LEAN |
| Buccaneers @ Ravens | -2 | -1.4 | -0.6 | LEAN |
| Chargers @ Raiders | -3.5 | -4.3 | +0.8 | LEAN |
| Rams @ 49ers | -6 | -5.4 | -0.6 | LEAN |
| Bills @ Packers | +2.5 | +4.7 | -2.2 | LEAN |
| Vikings @ Patriots | +5 | PK | +5 | PASS |
| Broncos @ Jets | +3 | +9.1 | -6.1 | PASS |
| Texans @ Commanders | +3 | +2 | +1 | PASS |
| Titans @ Lions | -8.5 | -15.8 | +7.3 | PASS |
| Saints @ Panthers | -5.5 | -6.2 | +0.7 | PASS |
| Falcons @ Browns | -4 | -5.1 | +1.1 | PASS |
| Steelers @ Jaguars | -6.5 | -3.1 | -3.4 | PASS |

## Why we're passing

Saints @ Panthers: Pinnacle has Panthers -5.5; our model makes it -6.2. The best model edge on either side of the spread is 0.7%, under the 1.5% bar for even a paper signal. The price is fair, so not betting is the default.

## When the model is probably wrong

A big gap between our model and the sharp market usually means the model is missing information, such as a quarterback change or an injury, not that we found a mispricing. These games are automatic passes:

- Vikings @ Patriots: market +5, model PK (gap +5 pts)
- Broncos @ Jets: market +3, model +9.1 (gap -6.1 pts)
- Titans @ Lions: market -8.5, model -15.8 (gap +7.3 pts)
- Steelers @ Jaguars: market -6.5, model -3.1 (gap -3.4 pts)

## The record

BET: none (the model has not earned BETs) · LEAN paper signals: 3-1-0, mean CLV n/a (n=0)

---
How this works: https://mostlypass.pages.dev/methodology/ · Every row: https://mostlypass.pages.dev/record/record.csv
Research, not betting advice. Paper signals only. 21+. Gambling problem? Call 1-800-GAMBLER.