by Ziyang Hao

## Introduction
I want to determine whether each team's side affects the final result of a game in different leagues, this research is important because it determines whether the competition is fair. There are total 150228 rows and 165 columns of data, I will use 'league', 'result', and 'side' column to support my hypothesis.

- 'side' : Blue or Red
- 'result' : 1 = win, 0 = loss
- 'league' : the league of the game

## Data Cleaning and Exploratory Data Analysis
The original data has 12 rows per game by 10 players and 2 different teams. Since my question is about which side's team wins, I only keep the team rows. I also keep columns I need: side, result and league. After data cleaning, there are 25038 rows in the data, 1 for win and 0 for loss in result.

| side | result | league |
|---|---|---|
| Blue | 0 | LCKC |
| Red | 1 | LCKC |
| Blue | 0 | LCKC |
| Red | 1 | LCKC |
| Blue | 1 | LPL |

### Univariate Analysis

<iframe src="assets/games-per-league.html" width="800" height="500" frameborder="0"></iframe>

The number of each games has a lot difference across 55 leagues. Data from small leagues are less reliable.

<iframe src="assets/blue_winrate-distribution.html" width="800" height="500" frameborder="0"></iframe>

The Blue side with win rate is above 0.5 in most leagues, which means Blue may have an advantage.

### Bivariate Analysis

<iframe src="assets/winrate-by-side.html" width="800" height="500" frameborder="0"></iframe>

The win rate of Blue side is around 0.525 and Red side is 0.475. To determine this gap could happened by chance is using Hypothesis testing.

<iframe src="assets/clue-winrate-by-league.html" width="800" height="500" frameborder="0"></iframe>

The win rate of Blue side is different between leagues.

### Interesting Aggregates

The first 5 rows of the pivot table, showing the win rate of each side in each league:

| League | Blue win rate | Red win rate |
|---|---|---|
| ASCI | 0.541 | 0.459 |
| CBLOL | 0.539 | 0.461 |
| CBLOLA | 0.546 | 0.454 |
| CDF | 0.474 | 0.526 |
| CT | 0.500 | 0.500 |

The win rates from different League is close to 0.5, but more Blue side is about 0.5.

## Assessment of Missingness

### NMAR Analysis
'golddiffat15' is missing for about 0.15 of team rows. I Think it is not NMAR. Some leagues does not provide 15 minute data, it does not depend on the gold difference itself. So the missingness is likely MAR, depending on 'league'.

### Missingness Dependency
I used permutation test with TVD as the test statistic.

**Does the missingness of 'golddiffat15' depend on 'league'?**

- H0: The distribution of 'league' is the same whether golddiffat15 is missing or not.
- H1: The distribution of 'league' is different when golddiffat15 is missing vs not missing.
- TVD = 0.993, p-value = 0, we reject the null.

<iframe src="assets/missingness-by-league.html" width="800" height="500" frameborder="0"></iframe>

Most rows is from LDL and LPL

**Does the missingness of 'golddiffat15' depend on 'side'?**

- H0: The distribution of 'side' is the same whether 'golddiffat15' is missing or not
- H1: The distribution of 'side' is different when 'golddiffat15' is missing vs not missing
- TVD = 0, p-value = 1, we fail to reject the null.

## Hypothesis Testing

- H0: Side does not affect the result. Blue  and Red teams have the same win rate, and any observed difference is due to chance.
- H1: Side affects the result. Blue and Red teams have different win rates.
- Test statistic: TVD between the result distributions of Blue and Red teams, which equals |Blue win rate - Red win rate|.
- Significance level: 0.05
  
I use permutation test shuffled side columns 1000 times. I computed the TVD between Blue and Red win rates for each time. The p-value is the proportion of shuffled TVDs that are greater than or equal to the observed TVD.
The observed TVD is 0.0496 and the p-value is about 0, so we reject the null hypothesis. The data suggest side is associated with the result of a game, with Blue side teams winning more often. This does not prove side causes winning.

## Framing a Prediction Problem
I want to predict whether a team wins results using data at 15 minutes into the game. This is a binary classification problem.
I use accuracy as the metric, because every game has one winner and one loser, so wins and losses are balanced.
I only use information known at 15 minutes: side, gold difference, XP difference, kills, first dragon and first herald.

## Baseline Model
My baseline model is a logistic regression with two features:

- `side` (nominal): one-hot encoded with OneHotEncoder(drop='first')
- `golddiffat15` (quantitative)

The baseline has a test accuracy of 0.749 and an F1-score of 0.748. 

## Final Model
I add the following features:

- Kill difference at 15 minutes (`killsat15 − opp_killsat15`), created with a FunctionTransformer: the kill lead shows who is winning fights better than raw kill counts.
- `firstdragon` and `firstherald`: objectives that give a lasting advantage.
-  Number of early objectives (`firstdragon + firstherald`), created with a FunctionTransformer: taking more early objectives gives a team a bigger advantage.
- I also add `xpdiffat15`, the XP lead at 15 minutes.

I use a RandomForestClassifier. I tune `max_depth`, `min_samples_split` and `criterion` with GridSearchCV (5-fold). The best values are max_depth = 8, min_samples_split = 200 and criterion = entropy.

| Model | Test accuracy | Test F1-score |
|---|---|---|
| Baseline | 0.749 | 0.748 |
| Final | 0.752 | 0.751 |

## Fairness Analysis
I check if my final model works for Blue and Red teams.

- Group X: Blue side
- Group Y: Red side
- H0: The model is fair
- H1: The model is unfair
- Test statistic: precision Red - precision Blue
- Significance level: 0.05

Blue precision is 0.784 and Red precision is 0.742. After shuffled side 500 times, the p-value is around 0.004, we reject the null.
