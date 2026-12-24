# IADAI204_2505205-Phreya_Shethwala-
Interactive Tableau dashboard exploring IPL batting and bowling performance, team rivalries, and how often toss winners win the match.

# IPL Performance, Rivalries, and Toss Outcomes

**Student:** Phreya Dhaval Shethwala  
**CRS:** Artificial Intelligence  
**Course:** The Art of Storytelling with Data  
**Assessment:** Summative Assessment, Task 1 — IPL Cricket Data Analysis  
**School Name:** Udgam School For Chlidren 

## Project Overview

As part of the IPL Insights Team at Sports Analytics Hub, I built a Tableau
dashboard to answer three questions: Which players stand out in batting and
bowling? How do teams compare in head-to-head matchups? How often do teams
that win the toss also win the match?

The dashboard is intended for IPL franchises, coaches, broadcasters, and fans.

**Tableau Public dashboard:** [Paste the published dashboard link here]

## Data Summary and Preparation

- `matches.csv` contains match-level details such as season, teams, venue,
  toss winner, toss decision, and match winner.
- `deliveries.csv` contains ball-by-ball details such as batter, bowler,
  runs scored, extras, and dismissals.
- I used an inner join in Tableau on `matches.id = deliveries.match_id`.
  Since one match appears on many delivery rows, I used a distinct count of
  match IDs for match counts. My joined data check showed 1,095 distinct
  matches.
- For the venue map, I added country information to help Tableau locate
  IPL host cities in India, South Africa, and the United Arab Emirates.
  The map uses city coordinates, so stadiums in the same city can overlap.

## Exploratory Data Analysis and Visualisations

| Question | Tableau visual | How to read it |
|---|---|---|
| Who scored the most runs? | Batters by Total Runs | Bars rank batters by the sum of runs scored off the bat. |
| Who scored fastest? | Batters by Strike Rate | Bars compare runs per 100 balls faced, using a minimum balls-faced filter. |
| Who took the most wickets? | Bowlers by Wickets | Bars rank bowlers by wickets credited to them. |
| Who conceded the fewest runs per over? | Bowlers by Economy Rate | Bars compare runs conceded per over, with lower values ranked first. |
| Who won each team rivalry? | Team Rivalries Heatmap | Colour intensity shows the distinct match count for each rivalry and winner. |
| Did toss outcomes vary across seasons? | Toss-Winner Win Rate by Season | Two lines compare toss-winner win rates when teams chose to bat or field. |
| Did toss outcomes vary across venues? | Toss-Winner Win Rate by Venue | Map colours show win rates. Hovering over a mark shows the venue and match count. |

## Key Findings

1. **Virat Kohli led in total batting runs**, followed by Shikhar Dhawan
   and Rohit Sharma in the dashboard ranking.
2. **Phil Salt led the strike-rate chart** among the batters included by
   the worksheet filter. This gives coaches a different view of batting
   performance alongside total runs.
3. **Yuzvendra Chahal led in wickets**, followed by Piyush Chawla and
   Dwayne Bravo. The economy chart adds a separate comparison of how
   effectively bowlers limit scoring.
4. **The higher toss-winner win rate switched between batting and fielding
   across seasons.** Coaches can use the season chart to identify periods
   worth investigating alongside venue and match counts.

## Dashboard Features and Screenshots

The dashboard brings together seven views. Hover over the marks for details.
On the venue map, check the match count alongside the win rate because a
percentage based on a few matches can change substantially after one result.

[Insert a screenshot of the finished dashboard here.]

## Conclusion and Limitations

The dashboard compares player performance, team rivalries, and toss outcomes.
These patterns can guide further analysis, but they cannot establish that
winning the toss caused a team to win. A follow-up analysis could compare toss
decisions within the same venue and season, with a minimum match count for
each comparison.

# Tableau link: https://public.tableau.com/views/SA-IPLPerformanceRivalriesandTossOutcomes/IPLPerformanceRivalriesandTossOutcomesastheheadingforallsevencharts_?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

<img width="943" height="486" alt="Screenshot 2026-12-24 223510" src="https://github.com/user-attachments/assets/b3192079-26aa-424d-8df5-f4430a865ab4" /> ![IPL Tableau dashboard](./ipl-dashboard.png)





