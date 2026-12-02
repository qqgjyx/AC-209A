# Decision Trees in Regression
## Motivation

Decision trees, while often utilized for classification tasks, can also serve as a potent tool for regression - that is, predicting a quantitative outcome. To effectively understand how this application works, we must explore three fundamental questions:

What methods can we use to determine splitting criteria in a decision tree for regression?

What constitutes a fitting objective function?

How do we execute prediction in each leaf of the decision tree?

By addressing these inquiries, we can harness the full potential of decision trees in a regression setting.

## Splitting Criteria

To begin, let's contemplate how we determine the splitting criteria for a regression tree. To illustrate, consider the following regression tree diagram:

[figure]

The quality of a split in the regression tree can be assessed by calculating the mean squared error (MSE) of the predicted outcomes for each newly generated region. We do this by subtracting the average of the observed outcomes from each observation within the region and squaring the results, then taking the mean of these squared differences:

$$MSE(R_r) = \frac{1}{n}\sum_{i \in R_{wr}} (y_i - \bar{y}_{ R_r})^2$$

However, this raw MSE doesn't account for the size of each region. To correct this, we also compute a weighted average of the MSEs over both regions, so that the quantity of observations in each region is factored in:

$$\min_{p, t_p} \left[ \frac{N_1}{N}MSE(R_1) + \frac{N_2}{N}MSE(R_2)\right]$$

In this formula, $N$ represents the total number of observations, while $N_1$ and $N_2$ indicate the number of observations in each of the two regions respectively.

Here's a depiction of the decision tree with 3 split points for further clarification:

[figure]

## Stopping Conditions

The stopping conditions applicable to classification trees, such as maximum depth or minimum number of points in a region, remain valid in the case of regression trees.

Additionally, we can use a concept called accuracy gain, which is similar to purity gain used in classification, to decide whether to split a region $R$. We halt the growth of the tree when the gain drops below a predetermined threshold. This gain is computed as the reduction in MSE achieved by a split:

$$Gain(R) = \Delta (R) = MSE(R) - \frac{N_1}{N}MSE(R_1) - \frac{N_2}{N} MSE(R_2)$$

## Prediction with Regression Trees

In order to make a prediction for a continuous, quantitative outcome given a regression tree, we can follow these steps:

Navigate the decision tree, from the root to a leaf node, based on the attribute values of the data point $x_i$.

The prediction is the average of the observed outcomes $y$ in the leaf node, denoted as $\bar{y}_t$. These averages are computed from the training dataset.

## Handling Numerical and Categorical Attributes

Consider the following data for our discussion:

[figure]

An important question arises: How do we construct a decision tree with this data, which includes both numerical and categorical attributes?

[figure]

As we can see, the 'compare and branch' mechanism we used in

the classification tree works well for numerical attributes. However, with a categorical feature (with more than two possible values), comparisons like feature < threshold are meaningless.

One straightforward solution is to encode the values of a categorical feature as numerical values, treating this feature as if it were numerical. This process is known as ordinal encoding. For instance, if we encode Yellow=0, Red=1, and Purple=2, our decision tree could look like this:

[figure]

However, the specific numerical encoding of categories can affect the potential splits in the decision tree:

[figure]

The possible non-trivial splits on color are:

[figure]

On the other hand, if we adopt a different numerical encoding:

[figure]

We obtain different possible splits:

[figure]

This shows that depending on the ordinal encoding, the splits we optimize over can be different! Nonetheless, in practice, the impact of our choice of naive encoding of categorical variables is often negligible - models resulting from different choices of encoding will perform comparably.

What if your categorical data is not ordinal? In such cases, ordinal encoding could lead to nonsensical splits. The solution is one-hot encoding or dummy encoding. This technique, while computationally more demanding, is implemented in several computational libraries like R's randomForest, H20, XGBoost.

[figure]
[figure]

However, it's important to note that the scikit-learn implementation of decision trees does not handle categorical data natively. For the most current information, always consult the scikit-learn documentation
 (opens in new tab)
.
