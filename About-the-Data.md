## Baseball Dataset

1. This database contains pitching, hitting, and fielding statistics for Major League Baseball. This database was created by Professor Julien Pierret years ago. 

2. The dataset consists of 20+ tables like annual_verage, batter_counts, book, box_score, fixstealing, etc.
3. Let's look into some major tables used for this project:
 * Team_batting_counts- This table consists of the basics of every game like- game_id(every game has unique id), team_id, opponent_team_id, atBat, Hit, caughtstealing, etc.
 * game- This table defines a description of each game that took place like- local_date(date when the game was played), inning_loaded, home_pitcher, away_picture, etc.

These were the major two tables used for the data analysis. We have joined these tables on game_id. 

## Data Cleaning/Fixing

One thing that was caught during the data exploration process was the 'stolenbases calculation'. We have corrected by pulling out the actual values for the said columns into a separate table called fixed stealing, which was then used to update the existing values in the table of team batting counts to produce a new table called fixed team batting counts that included accurate and up-to-date base stealing statistics calculations. The same problem also occurs in the pitching numbers of the team.

These corrections were combined and the result was team_batting_counts_fixed.

The next step was to calculate the Rolling average. This was achieved by using the team_batting_counts_fixed and game table which consisted of most of the batting statistics of the game. So, here we have calculated a 30 day, 90 days and 200 days interval(preceding the current game) rolling average.

Due to Computational limitations and the number of features, it might have built, it was better to go with just one, and hence for this project we have decided to work with the 200 days rolling average.

## Response Variable

For this project, we are trying to predict if the Home team wins or not. This was calculated using the query where if the home team wins then the value assigned will be 1 and if the away team wins then the value assigned is zero. This is calculated by the below-mentioned formula:
when b.away_runs < b.home_runs then 1
when b.away_runs > b.home_runs then 0 
else 0 end as Home_team_wins

Next: [Feature Engineering](https://github.com/vbihare/BDA696_MachineLearningEngineering/wiki/Baseball:-Features)