## Stats used to build the Features

There are tons of statistics available for baseball- You can find them [here](https://en.wikipedia.org/wiki/Baseball_statistics). For this project, we will be focusing on the batting statistics, and below are some of them we have used:

1. Batting Average- hits divided by at-bats (both home and away)
2. Batting Average ratio and difference
3. Total bases- one for each single, two for each double, three for each triple, and four for each home run
4. Extra bases on long hits- total hits greater than singles (2B + 3B + HR)
5. Times on bases- times reaching base as a result of hits, walks, and hit-by-pitches (H + BB + HBP)
6. On-base percentage- times reached base (H + BB + HBP) divided by at-bats plus walks plus hit by pitch plus sacrifice flies (AB + BB + HBP + SF)
7. Slugging percentage- total bases achieved on hits divided by at-bats (TB/AB)
8. Slugging ratio and difference
9. On-base plus slugging- on-base percentage plus slugging average
10. Total average- total bases, plus walks, plus hit by a pitch, plus steals, minus caught stealing divided by at-bats, minus hits, plus caught stealing, plus grounded into double plays [(TB + BB + HBP + SB – CS)/(AB – H + CS + GIDP)]
11. At bats per home run
12. Plate appearances per strikeout
13. Walk to strikeout ratio
14. Home runs per hit
15. Stolen base percentage home-  the percentage of bases stolen successfully. (SB) divided by (SBA) (stolen bases attempted).
16. Gross production average- 1.8 times on-base percentage plus slugging percentage, divided by four

Each of these stats was calculated for both the home and away teams. That made the around 30+ features. But as we all know the stats will be quite similar for the home and away team, and hence, they'll be of no use, we decided to calculate the diff and the ratio. For example The ratio and the difference between Batting Average home and Batting away. 

These features were aggregated together in features.csv for further analysis in python. 

Next: [Feature Analysis](https://github.com/vbihare/BDA696_MachineLearningEngineering/wiki/Analyzing-the-Features)
