# Does Money Buy Wins in MLB?

When I started my graduate degree at USC, I moved to a city full of entertainment and celebrities. But as a big basketball and baseball fan, what caught my eye was Shohei Ohtani. Watching him play got me thinking: in a sport this competitive, can money really buy wins? Or is there something else behind winning that we don't usually see?

Our class model said money does buy wins and looked strong, but its biggest effect came from a vote cast after the season ends. So I rebuilt it using only what a front office knows before Opening Day, across 720 team-seasons (2000–2024, 2020 excluded), and worked out what one extra win costs.

## The answer

Money buys wins, but each one is expensive. Every +10% of payroll above the league average buys about 0.72 wins: roughly $21.3M per extra win in 2024 dollars, or about 14% of an average team's payroll. A stable roster is worth about as much as a big jump in spending.

![What drives MLB wins](images/drivers.png)

## What I found

### The class model gave credit to the wrong things
The class model explained about half of the swing in wins, which looked great. Then I asked of each variable: does it cause winning, or does winning cause it? Two of the five failed.
- Regressed wins on payroll, home attendance, roster churn (distinct players used in a season), average age and a manager score
- Found the biggest effect came from the manager score: +4.9 wins for a one-standard-deviation rise, about twice payroll's +2.4. The score is built from Manager of the Year votes, which are cast after the season and mostly go to teams that won
- Flagged home attendance for the same reason: fans show up when a team is winning

### A dollar in 2000 isn't a dollar in 2024
League-average payroll nearly tripled over these 24 seasons, so $100M meant something different each year. I re-expressed every payroll as a multiple of that season's league average.
- League-average payroll rose from $55.7M (2000) to $153.7M (2024): $100M was 1.8× the average in 2000, but 0.65× in 2024
- Payroll alone became a better predictor after the fix: it explained 15% of the swing in wins, up from 9%
- Back in the class model, though, payroll's effect fell to about zero (-0.01 wins). On paper, money stopped mattering
- Traced it to attendance: the two move together (correlation 0.75), because big-market teams both spend more and draw bigger crowds. Attendance was taking credit for what money bought

### Only what's known before the season
I wanted a number a front office could act on, so I kept only variables the season's result can't drive.
- Dropped the manager score and attendance; kept payroll (vs league average), roster churn and average age
- The model now explains about a quarter of the swing in wins (27%), down from about half. Lower, but it no longer relies on variables the season's result can drive
- Estimated +0.72 wins per +10% of league-average payroll, about $21.3M per win in 2024 dollars
- Found roster stability and age matter as much as money: roster churn -3.1 wins, average age +2.9, payroll +2.9 (each for a one-standard-deviation rise)

## Data fixes

I checked the data row by row before building anything on it.
- Found the 2022 Washington Nationals listed twice, once with 71 wins and once with 55. Their real record was 55–107, so I removed the 71-win row, leaving 720 team-seasons
- Corrected the date range: the data runs 2000–2024, not 2000–2025 as first reported
- Left out 2020, a 60-game season

Every model, number and check: [METHOD.md](METHOD.md)

## Limitations

- Observational data: this shows association, not a clean causal effect
- Money can follow wins too: winning raises revenue, which funds a bigger payroll
- Roster churn partly reflects injuries and mid-season sell-offs, which losing can cause
- The final model explains about a quarter of the swing in wins; injuries, trades and luck are not in it
- Stable team traits like market size and ownership are only partly controlled (no team fixed effects)

## Files

| Path | What it is |
|---|---|
| `mlb_regression.ipynb` | Full analysis, with outputs |
| `data/df_final_merged.csv` | Team-season dataset (Lahman Baseball Database plus public team payroll data) |
| `images/drivers.png` | Chart above |
| `METHOD.md` | Full method: every model and check |
| `requirements.txt` | Python packages |

## How to run

```
pip install -r requirements.txt
jupyter notebook mlb_regression.ipynb
```

## Credits

This began as a team project for DSO 510 at the USC Marshall School of Business (Group D4), where I did most of the data work and modeling. The data fixes, inflation adjustment, reverse-causality check and final model in this repository are my own follow-up re-analysis.
