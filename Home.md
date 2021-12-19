# The Data Behind the "Home Field Advantage"
## Prediction
In the context of a baseball game, the model attempts to predict whether the Home team will win the game. The model will base the prediction on historical baseball data. This data includes game statistics on hitters and pitchers.
## Feature Engineering
### Data Preparation
The tables used for creating features included, batter_counts, pitcher_counts, game, and team_game_prior_next. Batter_counts and Pitcher_counts were used to gather stats about the players that participated in a single game. Batter_counts included information about the outcome of a batter's at bats during the game in the form of counts. This included the counts of home runs, singles, strikeouts, etc. The pitcher_counts table included information about the pitcher's performance for the game in the form of counts against him. For example, the number of runs, walks, strikeouts, etc. It also included information about the pitcher, such as the number of inning pitched, whether they were a starting pitcher, and the days since they last pitched. To create features, I created 5 day rolling batter stats for the home teams, 5 day rolling batter stats for the away team, 100 day rolling pitcher stats for the home team and 100 day rolling pitcher stats for the away team. To combine data for both the Home and Away team into one feature, I used the difference between the home team aggregated and the away team aggregated. 
The batter stats included batting average, walks, Home Runs/Hits(HR/H), Walks/Strikeouts(BB/K), and Slugging. The players in the game were
### Feature Evaluation 

## Model Building
## Model Evaluation

