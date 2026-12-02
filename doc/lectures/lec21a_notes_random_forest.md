# Random Forest
## Motivation

Consider a dataset of geometric shapes with features of Color, Shape and Size. Let's say we want to use the ensemble learning method, Bagging (Bootstrap Aggregating).

[figure]

As a first step of Bagging, multiple subsets of dataset are created as below. We use replacement during the sampling process.

[figure]

Then, multiple decision trees are fitted from each bootstrapped datasets.

[figure]

We can notice that each decision tree looks similar. In particular, every root node has the same predictor, Color.

This is because, regardless of the bootstrapped dataset, each tree chooses the same predictor that provides the best split for the corresponding criterion at the top of the tree.

In summary, the ensembles of trees in bagging tend to be correlated.

Question: How do we de-correlate the trees?

## What is a Random Forest?

The Random Forest method is a modified form of bagging that creates ensembles of independent decision trees.

Consider a dataset that contains the following 5 predictors: Age, Sex, Max HR, Cholesterol, and Chest Pain

Let's take a look at the first node. Starting from a bootstrapped dataset $B_{1}$, instead of using all 5 predictors, a sub-set of all predictors are randomly selected, Age, Sex, Cholesterol.

Then the best predictor and threshold based on these 3 predictors is selected, Sex.

Following the same procedure above, the tree randomly chooses a subset of predictors for the rest of the nodes and finds the best predictor to split on and its threshold.

Repeat the same steps on each tree and finally aggregate the prediction results by taking the majority of the decisions from each tree.

[figure]
[figure]

### In summary:

Create bootstrapped datasets with all J predictors (same as in bagging).

Initialize a random forest with T decision trees.

For each tree, at each split, we randomly select a sub-set, j, of all the possible J predictors.

From amongst the j predictors, we select the optimal predictor and the optimal corresponding threshold for the split.

Repeat until the stopping criterium is met.

#### Algorithm: Random Forest in Pseudo-code
1: for 1 to T do
2:    Randomly sample dataset B_t with replacement from B
3:    Build decision tree on B_t
4:        Consider only j randomly selected predictors from J
5:        Select optimal predictor and threshold at each split
6: end for
7: Average all T trees
END

## Tuning Random Forests

Random forest models have multiple hyper-parameters to tune:

The number of predictors, to randomly select at each split.

The total number of trees in the ensemble.

The stopping criteria - maximum depth, minimum leaf node size, etc.

There are standard (default) values for each of the random forest hyper-parameters recommended by long-time practitioners, but because they are data and problem dependent, generally these parameters should be tuned through Out of Bag (OOB) (making them data and problem-dependent).

For the number of predictors to randomly select at each split, we normally start with (if N is the total number of predictors):

$\sqrt{N}$ for classification

𝑁/3 for regression

For the number of trees, we use OOB errors. With OOB, training and validation can be done in a single sequence and we cease training once the out-of-bag error stabilizes.

## Variable Importance for Random Forest
### 1. Mean Decrease in Impurity (MDI)

Decision trees make splits that maximize the decrease in impurity. By calculating the mean decrease in impurity for each feature across all trees, we arrive at the variable importance for a random forest model. Note that this approach works the same for bagging models.

[figure]

Consider the following decision tree:

[figure]

#### Step 1:

Calculate the mean decrease in impurity for each node n in the decision tree as:

[figure]

For example, the decrease in impurity for the first node:

[figure]

The impurity decrease for all nodes:

[figure]

Now, let us try to compute the importance of the feature Cholesterol. To do so we look at the impurity decrease for every node that involves Cholesterol :

[figure]

#### Step 2:

Calculate the importance of the feature by summing up the impurity decrease calculated in step 1 for each node in which that feature occurs.

$$ \begin{aligned} Feature \ Importance_{cholesterol} &= \sum_{n \in nodes \ split \ on \ cholesterol}Impurity \ Decrease_n \ &= 0.009 + 0.008 \ &= 0.017 \end{aligned}$$

#### Step 3:

Normalize this value between 0 and 1 by dividing by the sum of all feature importance values. This ensures the sum of all feature importance in a decision tree adds up to 1.

$$ Norm \ Feature \ Importance_{cholesterol} = \frac{Feature \ Importance_{cholesterol}}{\sum_{j \in all \ features}Feature \ Importance_{j}}$$

#### Step 4:

Up to step 3, we only consider the feature importance at a single tree level. To calculate the feature importance at the Random Forest or Bagging level, we average the normalized feature importance of the given predictor over all the trees.

$$ Norm \ RF/Bagging \ Feature \ Importance_{cholesterol} = \frac{\sum_{t \in all \ features}Norm \ Feature \ Importance_t}{Total \ number \ of \ trees} $$

Finally, the overall feature importance would be:

### 2. Permutation Importance

Suppose we have a trained model which heavily relies on a certain predictor. If the values in this predictor are randomly shuffled and provided into the model to make a new prediction, the prediction error will increase. On the contrary, if the impact of the feature on the model prediction is not significant, the prediction error will remain unchanged.

This is basic intuition for Permutation importance.

Consider the following dataset:

[figure]

#### Step 1:

Record the validation/OOB accuracy of the RF model: Accuracy = 0.88

#### Step 2:

Randomly permute the data for the column j (in this case Weight).

Record the validation/OOB accuracy of the RF model on the modified dataset: Permuted Accuracy = 0.87

[figure]

#### Step 3:

Repeat the previous step K number of times and average all the accuracies.

Assume we permute the feature 3 times, we get:

[figure]

#### Step 4:

Calculate the difference between average permuted and unpermuted accuracy to get the importance of the feature in the random forest: Difference = 0.88 - 0.85 = 0.03

### Summary: Permutation Importance

For each feature j in the dataset:

Step 1: Record the validation/OOB accuracy of the RF model.

Step 2: For each repetition k in 1...K: Randomly permute the data for column j. Record the validation/OOB accuracy $s_{k,j}$ of the RF model on the modified dataset.

Step 3: Compute the average of all the permuted datasets' accuracies.

$$s_{j} = \frac{1}{K} \sum_{k=1}^{K} s_{k,j}$$

Step 4: Calculate the difference between average permuted and unpermuted accuracy to get the importance of the feature in the random forest.

$$RF \ Feature Importance_j = s - s_j$$

## MDI vs Permutation Importance
[figure]

Features like ChestPain, OldPeak, Thal are ranked most important in the MDI importance plot but they are ranked low in the permutation importance plot.

The biggest advantage of the MDI is a speed of computation. All needed values are computed during the Random Forest training.

The drawback of the MDI is its tendency to prefer (select as important) numerical features and categorical features with high cardinality (i.e. high number of unique values). This is because Random forest tends to select predictors that can lead to a one-to-one relationship with the target variable. For example a random number is selected as an important feature in the example below though obviously it should not be.

Therefore, Permutation importance might be preferred if the dataset contains features with high cardinality in order to avoid bias.

## Variable Importance for Random Forest vs Bagging
[figure]

Variable importance for Random Forest is smoother than that for bagging due to randomness introduced by selecting a subset of predictors to choose from.

## Final Thoughts on Random Forests
### Question 1:

What if the number of predictors is large, but the number of relevant predictors is small? Can random forests perform better or poorly?

### Answer:

In each split, the chances of selecting a relevant predictor will be low and hence most trees in the ensemble will be weak models.

[figure]

### Question 2:

If we increase the number of trees in the ensemble, does it also increase the risk of overfitting?

### Answer:
[figure]

Increasing the number of trees in the ensemble generally does not increase the risk of overfitting. By decomposing the generalization error in terms of bias and variance, we see that increasing the number of trees produces a model that is at least as robust as a single tree.

### Question 3:

Can Random Forest Classifier (and bagging) return probabilities?

### Answer:

Technically, the fraction of votes for a certain class out of all classes is not equivalent to the probability in a mathematical definition. However, the predicted class probabilities of an input sample can be computed as the mean predicted class probabilities of the trees in the forest.
