by Ziyang Hao

## Introduction
I want to determine whether each team's side affects the final result of a game in different leagues, this research is important because it determines whether the competition is fair. There are total 150228 rows and 165 columns of data, I will use 'league', 'result', and 'side' column to support my hypothesis.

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

<iframe src="assets/blue-winrate-distribution.html" width="800" height="500" frameborder="0"></iframe>

The Blue side with win rate is above 0.5 in most leagues, which means Blue may have an advantage.

### Bivariate Analysis

<iframe src="assets/winrate-by-side.html" width="800" height="500" frameborder="0"></iframe>

The win rate of Blue side is around 0.525 and Red side is 0.475. To determine this gap could happened by chance is using Hypothesis testing.

<iframe src="assets/blue-winrate-by-league.html" width="800" height="500" frameborder="0"></iframe>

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
