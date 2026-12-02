# Missing data
## Motiviation

Real-world datasets most often have missing values. To deal with missing data, we can impute as usual [ref]. However, there is another strategy for dealing with missing data for trees. The basic idea is that during training, we find alternative splits, which we call Surrogate splits, that can be used during prediction.

Imagine we have a dataset as shown below. We would like to train a model to predict whether a subject has a heart rate or not, given multiple input features from Weight to Arteries Blocked.

[figure]

## Surrogate splits
### Example 1: Chest Congested

As a first step, what we need to do is perform our usual tree analysis. Let's begin with the predictor Chest Congested and create a split.

[figure]

We will count the number of "YES" or "NO" instances in the response variable after each split. When Chest Congested is TRUE, we have 1 "YES" and 0 "NO" instances. Conversely, when Chest Congested is FALSE, we have 2 "YES" instances and 3 "NO" instances.

### Example 2: Good Blood Circulation

For the predictor Good Blood Circulation, we follow the same procedure. If Blood Circulation is TRUE (YES), we have only one "NO" instance. However, if it is FALSE (NO), we have a total of 5 examples, with 3 "YES" instances and 2 "NO" instances.

[figure]

### Example 3: Arteries Blocked

For the predictor Arteries Blocked, we follow the same procedure. If Arteries Blocked is TRUE (YES), we have two "YES" instances and no "NO" instances. However, if it is FALSE (NO), we have one "YES" instance and three "NO" instances.

[figure]

Let's compare the split distributions of Arteries Blocked with the other two predictors, Chest Congested and Good Blood Circulation.

Arteries Blocked

FALSE: [3 NOs, 1 YES]

TRUE: [0 NOs, 2 YES]

Chest Congested

FALSE: [3 NOs, 2 YES]

TRUE: [0 NOs, 1 YES]

The difference in the distribution of instances between FALSE and TRUE for Chest Congested is 2.

Good Blood Circulation

FALSE: [2 NOs, 3 YES]

TRUE: [1 NO, 0 YES]

The difference in the distribution of instances between FALSE and TRUE for Good Blood Circulation is 6.

Since Chest Congested exhibits the most similar split distribution to Arteries Blocked, we will take Chest Congested value in place of Arteries blocked missing value, thereby using Chest congested as a “Surrogate”!

[figure]

Note: The predictive measure of association is a metric that can be used to find surrogate splits. It indicates the similarity between decision rules that split observations by using probabilities. Read more about it here
 (opens in new tab)
.

Now, what about continuous variable? What do you think is the surrogate for Weight?

The logical guess would be Height!

[figure]

During training, for every optimal split, we create a rank list of surrogate splits. This ranking is based on the similarity between the split distributions of the optimal predictor and every other predictor.

### Some important points about Surrogate Splits

Surrogates can help us understand the primary splitter.

Surrogates performs better when there is multi-collinearity.

There is no guarantee that useful surrogates can be found!
