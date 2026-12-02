# Bagging
## The Geometry of Data - Recap from previous lecture

Simple data can be split easily with basic models such as Logistic Regression.

[figure]

Complicated decision boundaries, however, cannot be explained with such simple models. An example of this can be seen in the following 2 plots.

[figure]
[figure]

In the first plot, we can see that the dry and agricultural data points are present in an XOR fashion such that no single straight line can split the classes to form an acceptable decision boundary. The second plot shows a higher concentration of dry land at the center of the latitude vs longitude plot, while the agricultural lands are spread-out all around it. Thus, we require a models, such as decision trees, that are capable of learning complex functions mapping the input data to the output such as class labels.

To learn a regression decision tree model, we take a greedy approach that consits of the following steps:

Start with a node containing all the data

If stopping condition is not met: 

Choose the 'optimal' predictor and threshold and divide the data in the node into two sets

For each new node, repeat step 2

[figure]

For a classification decision tree model, all the above steps remain the same. The difference is in the splitting condition. The purity of the regions is a good indicator the performance of the model. Entropy that aims to minimizes the cross-entropy (greedy) and Gini Index are used as a splitting criteria in this case. This is depicted by the following image.

[figure]

## Splitting Criteria - Recap from previous lecture

For classification, each region in the model is labeled by the most numerous class of points. In technical terms, we use the plurality of points within the region to choose the region's label. Entropy and Gini Index is used for classification models as the splitting criteria.

Entropy is defined as:

$$H(S) = \frac{1}{n} \sum_{i=1}^C - p_i log(p_i)$$

where $p_i$ is the proportion of class $i$ observations in the node under question and $C$ represents the total number of classes.

Similarly, the Gini Index is given by:

$$H(S) = \frac{1}{n} \sum_{i=1}^C p_i(1 - p_i)$$

For regression, we predict with the average of the output values for the training points contained in the region. MSE is generally opted as the choice for splitting criteria for regression tree models.

MSE stands for mean squared error:

$$MSE = \frac{1}{n} \sum_i^n (y_i-\hat{y}_i)^2$$

The variable $n$ in the MSE calculation is the number of observations, $y_i$ is the true value of the data, and $\hat{y}_i$ is the predicted value.

## Stopping Condition - Recap from previous lecture

The most common stopping condition used for both classification and regression trees is to limit the maximum depth of the tree.

An example of a decision tree of depth 1 is as below.

[figure]

Adding an additional depth to the previous tree, results in the following decision tree of depth 2.

[figure]

On increasing the depth of the decision tree to 3, we get the following tree.

[figure]

Other common simple stopping conditions

Don't split a region if all instances in the region belong to the same class. This results in each leaf nodes with data points beloning to the same class. These nodes are called pure leaf nodes

[figure]

Don't split a region if the number of instances in any of the sub-regions will fall below pre-defined threshold. For example, in the tree below where we set the minimum number of instances to 4 ( min_samples_leaf = 4)

[figure]

Don't split a region if the total number of leaves in the tree will exceed pre-defined threshold. For example, in the following tree, the maximum leaf node is set to 3. (max_leaf_nodes = 3)

[figure]

Sklearn grows trees in depth-first fashion unless max_leaf_nodes is specified. When max_leaf_nodes is specified, it is grown in a best_first fashion

### Depth-first

Consider the following decision tree that predicts if a person has heart disease based on age, sex, BP, cholestrol

[figure]

### Best-first growth

Sklearn determines the best split based on impurity decrease. The resulting tree will be the same when fully grown, just the order in which it is built is different. Thus, for the same example as depth-first we get the following tree.

[figure]
[figure]
[figure]

A more restrictive stopping condition is to compute the gain purity, information, or reduction in entropy of splitting a region $R$ into $R_1$ and $R_2$;

$$ Gain(R) = \delta(R) = m(R) - \frac{N_1}{N}m(R_1) - \frac{N_2}{N}m(R_2) $$

Here, $m(R)$ represents Classification error, Gini index, or Entropy.

It is important to note that no split is made if the gain is less than some pre-defined threshold (min_impurity_decrease)

## Overfitting

When a tree is too shallow, it cannot divide the input data into enough regions. This results in a decision boundary which does not envelop the data points well. Thus, the model underfits.

When the tree is too deep it cuts the input space into too many regions and fit to the noise of the data so it overfits.

[figure]

A plot showing the change in decision boundary complexity with increase in tree depth is shown in the following figure.

[figure]

Similarly, a plot of depth vs accuracy score (for classification) shows that as the depth of the tree increases, the gap between the train and test scores increases. 

[figure]

The following are techniques to avoid overfitting:

Pruning the tree

Limiting the maximum depth of the tree using cross-validation 

[figure]

### Limitations of Decision Tree Models

Decision tree models are highly interpretable and fast to train, using our greedy learning algorithms. However, the capture a complex decision boundary (or approximate a complex function) we need to use a large tree (since each time we can only do axis-aligned splits).

Large trees have high variance and are prone to overfitting. For these reasons, in practice, decision tree models often underperform when compared with other classification or regression methods.

## Motivation for Bagging

Decision tree models often underperform when compared with other classification or regression methods in situations of complex boundaries and variance. An example of this can be seen in the plots below where regardless of increase in tree depth, the decision boundary and score is limited. 

[figure]
[figure]

Thus, we need a better model that overcomes the limitations of decision trees. Hence, we introduce Bagging models.

Bagging is based on 2 important concepts:

Ensemble Learning

Bootstrapping

### Ensemble Learning

Ensemble learning is a machine learning technique that combines several base models in order to produce one optimal predictive model.

For classification, we return plurality of the models.

For regression, we return the averge of the output of the model.

A real world example of ensemble learning is shown in the figure below. Doctors are trained on varying samples of MRI in their respective Med school. In the hospital they are currently working at, they are shown an MRI that none have seen before. Each one of them makes a decision on the presence of brain tumor. The final decision is an aggregation of all their votes.

[figure]

#### Advantages

Accuracy of a group of models gives a better accuracy as compared to the individual models

Using a single model causes overfitting

It helps reduce bias and variance

#### Types of Ensemble methods

Bagging

Boosting

Stacking

Blending

### Bootstrapping
#### Motivation

In practice, we do not have different or unlimited datasets to train various models. However, we want multiple models trained on different datasets. Thus, bootstrapping is employed.

Bootstrapping is the process of sampling with replacement from a dataset and performing calculations on such multiple bootstrapped datasets to get an overall aggregate inference.

Consider an example of a dataset consisting of the MRI scans of 5 patients, namely scan A, scan B, scan C, scan D and scan E. Thus, the following can be different versions of the bootstrapped data:

scan A, scan C, scan A, scan E, scan B

scan E, scan B, scan A, scan C, scan C

scan D, scan B, scan A, scan E, scan A

It is important to note that the bootstrapped dataset consists of the same amount of data as the original dataset which are randomly sampled with replacement.

## Bootstrap Aggregating

Bagging is short for Bootstrap Aggregating

[figure]

Bootstrapping : This involves generating multiple samples of training data, via bootstrapping. Then, a deeper decision tree is trained on each sample of data.

Aggregate : For a given input, the final output is the averaged outputs of all the models for that input.

### Advantages of Bagging

Bagging has the following advantages:

High expressiveness - by using deeper trees each model is able to approximate complex functions and decision boundaries.

Low variance - averaging the prediction of all the models reduces the variance in the final prediction, assuming that we choose a sufficiently large number of trees.

### Bagging types

For each bootstrap, we build a decision tree. The result is a combination (majority) of the predictions from all trees for classification tasks. While for regression, we take the average of all individual predictions of the trees or estimators. An example of regression bagging is shown in the following plot.

[figure]

### Drawbacks of Bagging

If the trees are too shallow it can still underfit

If the trees are too large, there is a high chance of overfitting

An averaged model is no longer easily interpretable - i.e. one can no longer trace the 'logic' of an output through a series of decisions based on predictor values

## Decision Tree vs Bagging
[figure]
[figure]

In the graph above we see that the more depth we add to Decision Trees, the quickly the model overfits.

However, for Bagging, we see that there is still some form of better model performance maintained after increase of depth of trees although eventually it does lead to no improvement of performance after a certain point as well. This can be solved using cross-validation.
