# Mostly Pass: NFL Week 14 research, 2026-12-09

*Most games aren't bets.* Today's card: **0 BET · 9 LEAN · 6 PASS** across 15 games. All signals are PAPER, timestamped before kickoff, and graded automatically against the Pinnacle close.

## Bets

None. Our model has not beaten NFL closing lines out of sample, so it is not allowed to call anything a bet. What follows is research.

## Where the model disagrees on the spread (paper signals)

- Bengals +2.5 +106 (lowvig): Pinnacle fair +109, model -129, would clear the BET bar at -114 or better
- Seahawks -7.5 +107 (pinnacle): Pinnacle fair +113, model -121, would clear the BET bar at -108 or better
- Browns -3.5 +106 (pinnacle): Pinnacle fair +112, model -121, would clear the BET bar at -108 or better
- Dolphins +16.5 -120 (pinnacle): Pinnacle fair -113, model -150, would clear the BET bar at -133 or better
- Eagles -2.5 -106 (pinnacle): Pinnacle fair -100, model -125, would clear the BET bar at -111 or better
- Bills -2.5 -110 (pinnacle): Pinnacle fair -104, model -129, would clear the BET bar at -114 or better
- Buccaneers +1 +116 (pinnacle): Pinnacle fair +122, model +105, would clear the BET bar at +119 or better
- Raiders -2.5 -112 (pinnacle): Pinnacle fair -106, model -123, would clear the BET bar at -109 or better

## Every game: market vs model

| Game | Pinnacle spread (home) | Model spread (home) | Gap (pts) | Verdict |
| --- | --- | --- | --- | --- |
| Chiefs @ Bengals | +2.5 | +0.4 | +2.1 | LEAN |
| Bears @ Dolphins | +16.5 | +13.1 | +3.4 | LEAN |
| Colts @ Eagles | -2.5 | -4.4 | +1.9 | LEAN |
| Texans @ Commanders | +3 | +2 | +1 | LEAN |
| Buccaneers @ Ravens | -1 | -1.4 | +0.4 | LEAN |
| Falcons @ Browns | -3.5 | -5.1 | +1.6 | LEAN |
| Chargers @ Raiders | -2.5 | -4.3 | +1.8 | LEAN |
| Giants @ Seahawks | -7.5 | -9.1 | +1.6 | LEAN |
| Bills @ Packers | +2.5 | +4.7 | -2.2 | LEAN |
| Vikings @ Patriots | +4.5 | PK | +4.5 | PASS |
| Broncos @ Jets | +2.5 | +9.1 | -6.6 | PASS |
| Titans @ Lions | -10.5 | -15.8 | +5.3 | PASS |
| Saints @ Panthers | -5.5 | -6.2 | +0.7 | PASS |
| Rams @ 49ers | -6 | -5.4 | -0.6 | PASS |
| Steelers @ Jaguars | -6.5 | -3.1 | -3.4 | PASS |

## Why we're passing

Rams @ 49ers: Pinnacle has 49ers -6; our model makes it -5.4. The best model edge on either side of the spread is 0.2%, under the 1.5% bar for even a paper signal. The price is fair, so not betting is the default.

## When the model is probably wrong

A big gap between our model and the sharp market usually means the model is missing information, such as a quarterback change or an injury, not that we found a mispricing. These games are automatic passes:

- Vikings @ Patriots: market +4.5, model PK (gap +4.5 pts)
- Broncos @ Jets: market +2.5, model +9.1 (gap -6.6 pts)
- Titans @ Lions: market -10.5, model -15.8 (gap +5.3 pts)
- Steelers @ Jaguars: market -6.5, model -3.1 (gap -3.4 pts)

## The record

BET: none (the model has not earned BETs) · LEAN paper signals: 3-1-0, mean CLV n/a (n=0)

---
How this works: https://mostlypass.pages.dev/methodology/ · Every row: https://mostlypass.pages.dev/record/record.csv
Research, not betting advice. Paper signals only. 21+. Gambling problem? Call 1-800-GAMBLER.