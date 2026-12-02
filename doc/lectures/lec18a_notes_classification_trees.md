# Decision Trees Part 1
## Part A - Classification using tress
### Motivation

We mentioned before that Logistic regression for building classification boundaries works best when:

The classes are well-separated in the feature space

The classification boundary has a nice geometry

The decision boundary is defined where the probability of being in class 1 and class 0 are equal, i.e.:

$$P(Y = 1) = 1 - P(Y = 1)$$

$$\rightarrow P(Y = 1) = 0.5$$

Which is equivalent to when the log-odds is zero. Also the log-odds are defined as:

$$\log\left[ \frac{P(Y=1)}{1-P(Y=1)} \right]= X\beta$$

and therefore:

$$X\beta = 0$$

This equation defines a hyperplane. Note: the equation can be generalized using higher order polynomial terms to specify a non-linear boundary hyperplane.

Question: Can you guess the equation that defines the decision boundary below?

[figure]

$$\boxed{Latitude = 0.8 Longitude + 0.1}\ \text{or} \ \boxed{ -0.8 Longitude + Latitude - 0.1}$$

Think about how we would define the decision boundaries for the following figures.

[figure]

In the first figure, we see that we can make a circular bounding box whereas in the second figure it is likely that we can make two square bounding boxes. However, as the shapes get more complicated, this task becomes less clear-cut and more complex.

Notice that in all the datasets the classes are still well-separated in the feature space, but the decision boundaries cannot easily be described by a single equation.

While logistic regression models with linear boundaries are intuitive to interpret by examining the impact of each predictor on the log-odds of a positive classification, it is less straightforward to interpret nonlinear decision boundaries in context.

### Motivation: Wishlist

It would be desirable to build models that:

Allow for complex decision boundaries.

Are also easy to interpret.

### Interpretable Models

People in every walk of life have long been using interpretable models for differentiating between classes of objects and phenomena:

[figure]

It turns out that the simple flow charts in our examples can be formulated as mathematical models for classification and these models have the properties we desire. They:

Have sufficiently complex decision boundaries, and

Are interpretable by humans

In addition, the decision boundaries are locally linear. Each component of the decision boundary is simple to describe mathematically.

### Example: Lemons and Oranges

The diagram below describes the elements of a simple flow chart. Nodes are where decisions are made. The root node is the top such node, internal nodes are all subsequent nodes, and a leaf node is a node that we do not further split.

[figure]

### Geometry of Flow Charts

Every flow chart tree corresponds to a partition of the feature space by axis aligned lines or (hyper) planes. Conversely, every such partition can be written as a flow chart tree.

[figure]

In these flow chart trees it becomes more evident that we can shape decision boundaries with simple rules in order to classify the set of points correctly.

[figure]
### Prediction

Now, when given a point: we can use the data values and follow the flow chart to the correct model predicted classification outcome.

[figure]

### Splitting Criteria
#### Which gives a better split?

Question: Should it be split along $x_1$ or $x_2$? Where should we split?

[figure]

While there is no ‘correct’ way to define an optimal split, there are some common sensical guidelines for every splitting criterion:

The regions in the feature space should grow progressively purer with the number of splits. That is, we should see that each region ‘specializes’ towards a single class.

The fitness metric of a split should take a differentiable form (making optimization possible).

We shouldn’t end up with empty regions. Every region should containing at least one training point.

### Classification Error
[figure]

Consider the following figure for examining classification error.

Consider region $R_2$.

Classification error $= \frac{error}{total}$

$$=\frac{\text{Number of minority data points}}{\text{total number of data points}}$$

$$=\frac{\text{number of blue}}{\text{total number of data points}}$$

$$= 1 - \frac{\text{number of majority data points}}{\text{total number of data points}}$$

Additional when considering the region $R_2$.

$$= 1 - \frac{\text{number of majority data points}}{\text{total number of data points}}$$

$$= 1 - \psi(\delta | R_2)$$

$$= 1 - max_k(\psi(k| R_r))$$

Where $\psi(k| R_r)$ is the proportion of training points in $R_2$ that are labeled class k.

[figure]

In general: Assume we have P predictors and K classes. Suppose we select the p-th predictor and split a region along the threshold $t_p \in \mathbb{R}$.

We can assess the quality of this split by measuring the classification error made by each newly created region by calculating:

$$\text{Error}(R_r | p, t_p) = 1 - max_k (\psi(k | R_r))$$

where $\psi(k | R_r)$ is the proportion of training points in $R_r$ that are labeled class $k$.

[figure]

[figure]

We need to take the weighted average over both regions so the number of points in each region is taken into consideration:

$$min_{p, t_p}\left[ \frac{N_1}{N} Error(R_1 | p, t_p) + \frac{N_2}{N} Error(R_2 | p, t_p)\right]$$

Where $N_r$ is the number of training points inside of the region $R_r$.

### Gini Index

Assume we have P predictors and K classes. Suppose we select the pth predictor and split a rgion along the threshold $t_p \in \mathbb{R}$.

We can assess the quality of this split by measuring the Gini Index made by each newly created region by calculating:

$$Gini(R_r | p, t_p) = 1 - \sum_k \psi(k | R_r)^2$$

Question: What is the effect of squaring the proportions of each class? What is the effect of summing the squared proportions of classes within each region?

[figure]

In the image above, we see that we have a certain number of each type of point in the specified regions based on our deliminator. We can then use these point talles to determine the index values.

[figure]

We can now try to find the predictor p and the threshold $t_p$ minimizes the weighted average Gini Index over the two regions:

$$min_{p, t_p}\left[ \frac{N_1}{N} Gini(R_1 | p, t_p) + \frac{N_2}{N} Gini(R_2 | p, t_p)\right]$$

Where $N_r$ is the number of training points inside of region $R_r$.

### Information Theory

The last metric for evaluating the quality of a split is motivated by metrics of uncertainty in information theory.

Question: In the below plot, which region is ‘purer’?

[figure]

While both regions are impure, $R_1$ is clearly sending a stronger ‘signal’ for class 2 than $R_2$.

One way to quantify the strength of a signal in a particular region is to analyze the distribution of classes within the region. We compute the entropy of this distribution.

For a random variable with a discrete distribution, the entropy is computed by:

$$H(x) = - \sum_{x \in X} \psi(x)\log_2 \psi(x)$$

[figure]

### Entropy

Assume we have P predictors and K classes. Suppose we select the 𝑝th predictor and split a region along the threshold $t_p \in \mathbb{R}$.

We can assess the quality of this split by measuring the entropy of the class distribution in each newly created region by calculating:

$$Entropy(R_r | p, t_p) = - \sum_k \psi(k | R_r) \log_2 \psi(k | R_r) $$

Note: We are actually computing the conditional entropy of the distribution of training points amongst the $K$ classes given that the point is in region r.

[figure]
[figure]

We can now try to find the predictor p and the threshold $t_p$ minimizes the weighted average entropy over the two regions:

$$min_{p, t_p}\left[ \frac{N_1}{N} Entropy(R_1 | p, t_p) + \frac{N_2}{N} Entropy(R_2 | p, t_p)\right]$$

Where $N_r$ is the number of training points inside of region $R_r$.

### Comparison of Criteria
[figure]

Learning the ‘optimal’ decision tree for any given set of data is NP complete
 (opens in new tab)
 (intractable) for numerous simple definitions of ‘optimal’. Instead, we will use a greedy algorithm that works as follows:

Start with an empty decision tree (undivided feature space)

Choose the ‘optimal’ predictor on which to split, and choose the ‘optimal’ threshold value for splitting.

Recurse on each new node until stopping condition is met.

For the case of classification, predict each region to have a class label based on the largest class of the training points in that region (Bayes’ classifier).

This is not guaranteed to give us the best decision tree (for any particular definition of "best"), but it is very likely to give us a good one.
