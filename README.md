# Does Money Buy Wins in MLB?

When I started my graduate degree at USC, I moved to a city full of entertainment and celebrities. But as a big basketball and baseball fan, what caught my eye was Shohei Ohtani. Watching him play got me thinking: in a sport this competitive, can money really buy wins? Or is there something else behind winning that we don't usually see?

Our class model in DSO 510 (Business Analytics) said money does buy wins, and it looked strong. But its biggest effect came from a vote cast after the season ends. So I rebuilt it without the variables that only rise because a team wins, using 720 team-seasons (2000–2024, 2020 excluded), and worked out what one extra win costs.

## The answer

Money does buy wins, but each one is expensive. Spending an extra 10% of the league-average payroll buys about 0.72 wins, which works out to roughly $21.3M per win at 2024 payroll levels, about 14% of an average team's payroll. That rate holds whether a team spends a little or a lot. What surprised me more is that a stable roster is worth about as much as a big jump in spending.

![What drives MLB wins](images/drivers.png)

## What I found

### The class model gave credit to the wrong things
At first the class model looked great: it explained about half of the swing in wins. Then I asked one question of each variable: does it help a team win, or does winning create it? Two of the five failed.
- The model predicted wins from payroll, home attendance, roster churn (how many different players a team used that season), average age and a manager score
- The biggest effect was the manager score: +4.9 wins for a one-standard-deviation rise, about twice payroll's +2.4. That score comes from Manager of the Year votes, which are cast after the season and mostly go to teams that won
- Home attendance has the same problem in a milder form: fans show up when a team is winning

### A dollar in 2000 isn't a dollar in 2024
Before fixing the model, I ran into a simpler problem. League-average payroll nearly tripled over these seasons, so $100M meant something different each year. I decided to measure every team against its own league that season instead of using a price index like CPI, since baseball salaries grew much faster than prices.
- League-average payroll rose from $55.7M in 2000 to $153.7M in 2024, so $100M was 1.8× the average in 2000 but only 0.65× in 2024
- After the fix, payroll on its own explained 15% of the swing in wins, up from 9%
- When I put it back into the class model, though, payroll's effect dropped to about zero (-0.01 wins). On paper, money stopped mattering, which didn't sound right to me
- What I found was that attendance was taking its credit: the two move together (correlation 0.75), because big-market teams both spend more and draw bigger crowds

### Taking out what winning creates
I wanted a number a front office could act on, so I took out the manager score and attendance, and kept payroll (vs. league average), roster churn and average age.
- The model now explains about a quarter of the swing in wins (27%), down from about half. Lower, but it no longer leans on votes and crowds that come after the wins
- Each extra 10% of league-average payroll buys about 0.72 wins, or $21.3M per win at 2024 payroll levels
- Roster stability and age matter as much as money. Each of these is worth about 3 wins: spending 40% more than the league average (about $61M at 2024 levels), using 6 fewer players in a season, or an Opening Day roster about one year older
- Roster churn is counted over the whole season, so losing can push it up too. I checked it by using last season's churn instead, and the payroll answer barely moved (0.65 vs. 0.72 wins)

### Every dollar buys about the same
Going in, I expected the biggest spenders to get less out of each extra dollar. Turns out they don't.
- I split the 720 team-seasons into four equal payroll tiers. Average wins rose with each tier: 76.0, 78.2, 82.5 and 87.2, bottom to top
- The top tier still gains about 5 wins over the tier below it
- To test it properly, I let the payroll line in the final model bend. It did not clearly flatten out at the top

### Who beats their payroll
This took me back to my starting question: is there something else behind winning? I compared each team's actual wins with what its payroll alone predicts, then averaged the gap for each club, after linking clubs that moved or were renamed (Montreal to Washington, Florida to Miami, Anaheim to Los Angeles).
- Beat their payroll the most: Cardinals +7.3, A's +6.6, Braves +6.0, Guardians +5.6 wins a season
- Missed it the most: Royals -6.1, Tigers -6.0, Rockies -5.3, Orioles -5.2
- What interested me most was Tampa Bay, which shows up on both sides: 64 wins a season in 2000–2007 and 88 in 2008–2024, on about the same budget (0.54 vs. 0.57 of the league average). Roster churn and age barely moved, so whatever changed is not in this data. My guess is scouting, player development and front office decisions

## Data fixes

I checked the data row by row before building anything on it.
- The 2022 Washington Nationals were listed twice, once with 71 wins and once with 55. Their real record was 55–107, so I removed the 71-win row, leaving 720 team-seasons
- Our class presentation reported 750 team-seasons. I found that number came from the payroll-only data (2000–2025); the other team stats stop at 2024
- 2020 is left out on purpose: it was the COVID season, 60 games instead of 162

The full method, with every model and check, is in [METHOD.md](METHOD.md).

## Limitations

- This is observational data, so it shows how payroll and wins move together, not a clean cause and effect
- Money can follow wins too: winning brings in revenue, which pays for a bigger payroll. When I also held last season's wins fixed, the payroll effect dropped from about 0.74 to 0.29 wins per extra 10%
- Roster churn partly reflects injuries and summer sell-offs, which losing can cause
- The final model explains about a quarter of the swing in wins; injuries, trades and luck are not in it
- Stable traits like market size and ownership are only partly controlled, since each season is treated on its own (no team fixed effects)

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

This began as a team project for DSO 510 at the USC Marshall School of Business (Group D4), where I did most of the data work and modeling. The data fixes, payroll adjustment, reverse-causality checks, final model, payroll tiers and team comparison here are my own follow-up analysis.
