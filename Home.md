# The Data Behind the "Home Field Advantage"
## Prediction
In the context of a baseball game, the model attempts to predict whether the Home team will win the game. Ignoring ties, the home team can either win or not win, this makes the prediction a binary classification problem. The model will base the prediction on historical baseball data. This data includes game statistics on hitters and pitchers.
## Feature Engineering
### Data Preparation
The tables used for creating features included, batter_counts, pitcher_counts, game, and team_game_prior_next. Batter_counts and Pitcher_counts were used to gather stats about the players that participated in a single game. Batter_counts included information about the outcome of a batter's at bats during the game in the form of counts. This included the counts of home runs, singles, strikeouts, etc. The pitcher_counts table included information about the pitcher's performance for the game in the form of counts against him. For example, the number of runs, walks, strikeouts, etc. It also included information about the pitcher, such as the number of inning pitched, whether they were a starting pitcher, and the days since they last pitched. To create features, I created 5 day rolling batter stats for the home teams, 5 day rolling batter stats for the away team, 100 day rolling starting pitcher stats for the home team and 100 day rolling starting pitcher stats for the away team. To combine data for both the Home and Away team into one feature, I used the difference between the home team aggregated and the away team aggregated. 
The batter stats included batting average, walks, Home Runs/Hits(HR/H), Walks/Strikeouts(BB/K), and Slugging. 
The starting pitcher stats included pitches thrown, hits given up, groundouts, walks, and pop outs. 
Using the team_game_prior_next table, which included a team_id, current game's game_id, previous game's game_id, next game's game_id and whether the team was home or away, I was able to determined if the team had traveled prior to the current game. If the team was away in the prior game and home in the current game, they must have traveled home. If the team was home in the prior game and away in the current game, they must have traveled away prior to the game. 

### Feature Evaluation 
To evaluate the important of a feature, I used p-values and t-scores, difference with mean of response plots, and random forest variable importance. I also looked at all possible variable combinations via brute force. 
According to the Random Forest Variable ranking, the starting pitcher pitches thrown 100 day rolling average difference is the most important feature.  
![](https://github.com/amypetris/BDA696/blob/654ada9cab7575919fb0d729dceb7e13356143be/wiki_plots/Screen%20Shot%202021-12-18%20at%2010.08.18%20PM.png)
![](https://github.com/amypetris/BDA696/blob/654ada9cab7575919fb0d729dceb7e13356143be/wiki_plots/Screen%20Shot%202021-12-18%20at%2010.08.44%20PM.png)
And while the random forest variable ranking only works with categorical features, we can take a closer look at the traveled before feature by looking at the confusion matrix:
![](https://github.com/amypetris/BDA696/blob/654ada9cab7575919fb0d729dceb7e13356143be/wiki_plots/Screen%20Shot%202021-12-18%20at%2010.09.17%20PM.png)
Looking at the Confusion Matrix, traveling prior to a game does looks to have a relationship with the response variable.
Another interesting plot is the BB/K
![](https://github.com/amypetris/BDA696/blob/654ada9cab7575919fb0d729dceb7e13356143be/wiki_plots/Screen%20Shot%202021-12-18%20at%2010.09.57%20PM.png)
Looking at the distribution, it appears to have a a minor distinction between the two categorical response values. In the context of baseball, this minor distinction is quite substantial.

The Brute Force variable combinations did not provide me with any seemingly useful relationships, with many of the difference of mean with response plots showing no relationship, as such is shown on this pop-out x ground-out plot:
![](https://github.com/amypetris/BDA696/blob/654ada9cab7575919fb0d729dceb7e13356143be/wiki_plots/Screen%20Shot%202021-12-07%20at%2012.44.05%20PM.png)



## Model Building
5 different sklearn Binary classification models were tested: Random Forest, K Nearest Neighbor, Ada-Boost, Gaussian Naive Bayes and Quadratic Discriminant Analysis.


## Model Evaluation
The models were evaluated using a train/test split with a test size of 10%.
Confusion Matrix for each model:
### Random Forest:
![](https://github.com/amypetris/BDA696/blob/654ada9cab7575919fb0d729dceb7e13356143be/wiki_plots/rf.png)
### K Nearest Neighbor:
![](https://github.com/amypetris/BDA696/blob/654ada9cab7575919fb0d729dceb7e13356143be/wiki_plots/knn.png)
### Ada-Boost:
![](https://github.com/amypetris/BDA696/blob/654ada9cab7575919fb0d729dceb7e13356143be/wiki_plots/ab.png)
### Gaussian Naive Bayes:
![](https://github.com/amypetris/BDA696/blob/654ada9cab7575919fb0d729dceb7e13356143be/wiki_plots/nb.png)
### Quadratic Discriminant Analysis:
![](https://github.com/amypetris/BDA696/blob/654ada9cab7575919fb0d729dceb7e13356143be/wiki_plots/qda.png)

### Model Scoring
| Model | Accuracy | Precision | Recall |
| ----- | -------- | --------- | ------ |
|Random Forest |0.567|0.567|0.994|
|KNN|0.518|0.586|0.512|
|AdaBoost|0.557|0.576|0.833|
|Naive Bayes|0.565|0.574|0.899|
|QDA|0.557|0.576|0.832|

### Final Thoughts
In terms of Recall, all but KNN were extremely susceptible to the false positive. For that reason, I would consider KNN to be the model with the most potential as well as being the most useful. 


