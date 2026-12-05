# Who Really Carries? ADC vs Mid Lane in League of Legends

**John Zheng**

## Introduction

The dataset I chose contains 150,228 rows of professional League of Legends match statistics from 2022, collected by Oracle's Elixir.

My research question is: **Are ADCs or mid laners more frequently their team's highest damage dealer in professional League of Legends?**

Both ADCs and mid laners are expected to be primary damage dealers for their teams. This analysis explores which role fulfills that responsibility more frequently, providing insight into the damage contributions of each position in professional play.

For this project, a carry is defined as the player who deals the most damage to enemy champions on their team.

The relevant columns in the dataset are:

| Column | Description |
|---|---|
| gameid | Unique identifier for each game |
| side | Blue or Red side |
| teamname | Name of the team |
| position | Position played by the player |
| champion | Champion selected by the player |
| damagetochampions | Total damage dealt to enemy champions |
| gamelength | Length of the game in seconds |
| xpdiffat25 | Experience difference at 25 minutes |
| result | Whether the team won or lost |

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

The original dataset contains both individual player statistics and team statistics. Since my research question focuses on individual player performance, I filtered the dataset to include only the five player positions: top, jungle, mid, bot, and support.

I converted the result and playoffs columns to Boolean values and the date column to datetime format.

I removed player rows with missing damage values because damage is necessary to determine each team's highest damage dealer.

I grouped players by gameid and side to identify the player who dealt the most damage on each team. I then created a Boolean column called is_carry to indicate whether a player was their team's highest damage dealer. In the case of a tie, the first player appearing in the dataset was selected.

After cleaning, the player dataset contains 125,180 rows.

The first five rows of the cleaned DataFrame with the relevant player statistics

| position | champion | damagetochampions | is_carry |
|---|---|---:|---|
| top | Renekton | 15768 | True |
| jng | Xin Zhao | 11765 | False |
| mid | LeBlanc | 14258 | False |
| bot | Samira | 11106 | False |
| sup | Leona | 3663 | False |

### Univariate Analysis

The histogram below shows the distribution of damage dealt to enemy champions across individual player performances.

<iframe
  src="assets/damage_distribution.html"
  width="100%"
  height="500"
  frameborder="0"
></iframe>

The distribution is right-skewed, with most players dealing less than 25,000 damage to enemy champions. A small proportion of players deal significantly higher amounts of damage, creating a long right tail.

### Bivariate Analysis

The bar chart below compares the carry rates of all five positions.

<iframe
  src="assets/carry_rate.html"
  width="100%"
  height="500"
  frameborder="0"
></iframe>

ADCs have the highest carry rate at 38.18%, followed by mid laners at 34.46%. This suggests that ADCs are more frequently their team's highest damage dealer, although further hypothesis testing is needed to determine if this difference is statistically significant.

### Interesting Aggregates

The table below compares the average damage, median damage, and carry rate of each position.

| Position | Average Damage | Median Damage | Carry Rate |
|---|---:|---:|---:|
| bot | 18,069.58 | 16,397 | 38.18% |
| jng | 10,230.04 | 9,225 | 4.02% |
| mid | 17,481.34 | 16,020 | 34.46% |
| sup | 5,408.31 | 4,741 | 0.38% |
| top | 15,540.16 | 14,364 | 22.96% |

ADCs have a higher average damage, median damage, and carry rate than mid laners. These results show that ADCs tend to deal more damage than mid laners and are their team's highest damage dealer more frequently than any other position.

## Assessment of Missingness

### NMAR Analysis

I do not believe there are any columns in the dataset that are clearly NMAR. Missing values in this dataset are more likely to be caused by game conditions or differences in data collection methods. For example, statistics recorded at 25 minutes cannot be collected if a game ends before then.

Additional information about how different leagues collect and record match statistics could help explain other missing values and determine whether their missingness mechanisms are MAR.

### Missingness Dependency

I chose to investigate the missingness of xpdiffat25, which represents the experience difference between opposing players at 25 minutes and has approximately 20% missing values.

#### Dependency on Game Length

**Null Hypothesis:** The missingness of xpdiffat25 does not depend on game length.

**Alternative Hypothesis:** The missingness of xpdiffat25 depends on game length.

**Test Statistic:** Absolute difference in mean game length between rows with missing and non-missing values.

**Significance Level:** 0.05

**Observed Statistic:** 217.68 seconds

**P-value:** 0.0

<iframe
  src="assets/missingness.html"
  width="100%"
  height="500"
  frameborder="0"
></iframe>

Since none of the simulated test statistics were as extreme as the observed statistic, I reject the null hypothesis. There is significant evidence that the missingness of xpdiffat25 depends on game length. This makes sense because games that end before 25 minutes cannot have their statistics recorded at the 25-minute mark.

#### Dependency on Position

**Null Hypothesis:** The missingness of xpdiffat25 does not depend on player position.

**Alternative Hypothesis:** The missingness of xpdiffat25 depends on player position.

**Test Statistic:** Total Variation Distance (TVD) between the position distributions of rows with missing and non-missing values.

**Significance Level:** 0.05

**Observed Statistic:** 0.0

**P-value:** 1.0

Since the p-value is greater than 0.05, I fail to reject the null hypothesis. There is insufficient evidence that the missingness of xpdiffat25 depends on player position. This makes sense because all five positions participate in the same game for the same duration, so if a game ended before 25 minutes then the data would be missing for every player regardless of their role.

## Hypothesis Testing

I performed a permutation test to determine whether ADCs and mid laners differ significantly in how frequently they are their team's highest damage dealer.

**Null Hypothesis:** ADCs and mid laners are equally likely to be their team's highest damage dealer.

**Alternative Hypothesis:** ADCs and mid laners are not equally likely to be their team's highest damage dealer.

**Test Statistic:** Absolute difference in carry rates between ADCs and mid laners.

I chose this test statistic because it directly measures the difference in carry rates between the two positions. It lets me determine whether the observed difference is large enough to be statistically significant.

**Significance Level:** 0.05

**Observed Statistic:** 0.03719

**P-value:** 0.0

I performed 10,000 permutations by randomly swapping the ADC and mid lane carry labels within each team.

Since the p-value is less than 0.05, I reject the null hypothesis. There is statistically significant evidence that ADCs and mid laners differ in how frequently they are their team's highest damage dealer. ADCs had a carry rate of 38.18%, compared to 34.46% for mid laners, a difference of 3.72 percentage points.

## Framing a Prediction Problem

My prediction problem is to predict whether a team will win a professional League of Legends game before gameplay begins. This is a binary classification problem because a team can either win or lose.

The response variable is result, where 1 represents a win and 0 represents a loss. I chose this variable because it directly represents the outcome of a game.

I chose accuracy as my evaluation metric instead of precision or recall because the two outcome classes are approximately balanced, and correctly predicting wins and losses is equally important.

At the time of prediction, information such as side, league, playoff status, first-pick assignment, patch, and historical team performance is available before the game begins. I will not use information generated during or after the game being predicted, as that information would not be available while predicting.

## Baseline Model

For my baseline model, I used logistic regression with five features to predict whether a team would win a game.

| Feature | Data Type | Encoding |
|---|---|---|
| side | Nominal | One-hot encoding |
| league | Nominal | One-hot encoding |
| patch | Nominal | One-hot encoding |
| playoffs | Nominal (Binary) | Existing 0/1 encoding |
| firstPick | Nominal (Binary) | Existing 0/1 encoding |

My model uses five nominal features, zero ordinal features, and zero quantitative features. I used OneHotEncoder to encode side, league, and patch. The playoffs and firstPick columns were already represented as binary values, so no additional encoding was necessary.

I used a single sklearn Pipeline to perform feature transformations and train the logistic regression model. I split the dataset into 75% training data and 25% testing data.

**Baseline Model Accuracy:** 50.91%

I do not believe this is a good model because its accuracy is barely higher than random guessing. Although the selected features provide information about the conditions of a game, they do not provide much information about the strength or skill of the competing teams.

## Final Model

To improve my baseline model, I engineered two new quantitative features:

- **Team Historical Win Rate:** The team's win rate based on games played before the current match date.
- **Opponent Historical Win Rate:** The opposing team's win rate based on games played before the current match date.

I chose these features because a team's past performance provides information about how good it is. A team with a higher historical win rate may be more likely to win, while facing an opponent with a higher historical win rate may decrease its chances of winning.

When calculating historical win rates, I added 1 to the number of past wins and 2 to the number of past games. This gives teams with no recorded history an initial win rate of 50% and reduces the influence of small sample sizes, which is helpful for the early matches in the dataset.

I continued using logistic regression and used GridSearchCV with five-fold cross-validation to tune the regularization parameter C. I tested the values 0.01, 0.1, 1, 10, and 100. I chose to tune C because it controls the strength of regularization and can affect how well the model generalizes to unseen data.

**Best Hyperparameter:** C = 100

| Model | Testing Accuracy |
|---|---:|
| Baseline Model | 50.91% |
| Final Model | 61.08% |

The final model improved upon the baseline model by 10.17 percentage points using the same training and testing observations. This improvement suggests that the historical performance of both teams provided useful information for predicting game outcomes.

## Fairness Analysis

I performed a fairness analysis to determine whether my final model performs differently when predicting the outcomes of teams on the blue side and teams on the red side.

**Group X:** Teams on the blue side.

**Group Y:** Teams on the red side.

**Evaluation Metric:** Accuracy.

**Null Hypothesis:** The model's accuracy is the same for teams on the blue side and teams on the red side, and any observed difference is due to random chance.

**Alternative Hypothesis:** The model's accuracy differs between teams on the blue side and teams on the red side.

**Test Statistic:** Absolute difference in accuracy between the two groups.

**Significance Level:** 0.05

**Observed Statistic:** 0.00180

**P-value:** 0.912

I performed a permutation test with 1,000 permutations by randomly shuffling the side labels and recalculating the difference in accuracy between the two groups.

Since the p-value is greater than 0.05, I fail to reject the null hypothesis. There is insufficient evidence to conclude that the model performs differently for teams on the blue side and teams on the red side.

