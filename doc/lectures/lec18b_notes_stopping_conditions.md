# Decision Trees - Part 1
## Part B: Stopping Conditions
### Introduction

On the previous page we defined an algorithm that will create a decision tree. That algorithm mentions a "stopping condition".

Question: If we don’t terminate the decision tree algorithm manually, what will the leaf nodes of the decision tree look like?

The tree will continue to grow until each leaf node contains exactly one training point and the model attains 100% training accuracy. As you might remember from our previous course, 100% accuracy is a bad thing! It almost certainly means that we have overfit our data.

[figure]

Question: How can we prevent this from happening?

Answer: Stop the tree from growing.

### Common Stopping Conditions

The most common stopping condition is to limit the maximum depth (max_depth) of the tree.

The diagram below displays a decision tree with depth of 3. Here each point is represented as a node, thus the tree is overfit.

[figure]

Three other common simple stopping conditions are:

Don’t split a region if all instances in the region belong to the same class.

The diagram below displays a tree where each of the end leaf nodes are clearly of the same class, therefore we can stop at this point in growing the tree further.

[figure]

Don’t split a region if the number of instances in any of the sub-regions will fall below pre-defined threshold (min_samples_leaf).

If we chose the min samples to be 4 then we cannot split the tree further because each leaf node is already at the minimum.

[figure]

Don’t split a region if the total number of leaves in the tree will exceed a pre-defined threshold (max_leaf_nodes).

In the diagram below we see a tree that has a total of 3 leaf nodes because that is the maximum specified. If we chose a larger amount then we could probably give another split as well.

[figure]

Sklearn grows trees in order-level fashion unless max_leaf_nodes is specified. When max_leaf_nodes is specified, it is grown in a best-first fashion.

### Order-level and Best-first

To illustrate the difference between order-level and best-first, we’ll consider the following decision tree that predicts if a person has heart disease based on age, sex, BP and cholesterol:

[figure]

Sklearn determines the best split based on impurity decrease, with the greatest amount of decrease being the best choice. The resulting tree will be the same when fully grown - only the order in which it is built is different.

Here we see a series of images showing the growth of the best first tree. Each time we calculate the impurity decrease for the threshold to determine when to stop. For the first diagram we see that the impurity decrease is minimal.

[figure]

In our second split, the impurity decrease is slightly larger as compared to the split from before. We want to split where the decrease is greater; therefore, we choose the second split.

("We" don't really make the split, sklearn does it for us, but this is the method sklearn uses.)

[figure]

Once we have chosen the appropriate split, we can now delibrate the next split given the remaining nodes to compare. In the diagram below we see the next nodes we will compare the splits for.

[figure]

#### 

The following is a comparison between depth-first or best-first growth. The image on the left shows a stopping condition for the depth. The right image has a constraint on the number of leaf nodes, which is a order-level stopping condition.

[figure]

A more restrictive stopping condition is: Compute the gain in purity of splitting a region R into $R_1$ and $R_2$:

$$Gain(R) = \Delta(R) - m(R) - \frac{N_1}{N} M(R_1) - \frac{N_2}{N} M(R_2)$$

(Note: m is the classification error / Gini index / Entropy)

Don’t split if the gain is less than some pre-defined threshold (min_impurity_decrease).

### Variance vs. Bias

Question: How do we decide what is the appropriate stopping condition?

[figure]

Complex trees are also harder to interpret and more computationally expensive to train. This gives us a bias-variance tradeoff, like you saw in our previous course.

High Bias: Trees of low depth are not a good fit for the training data - it’s unable to capture the nonlinear boundary separating the two classes.

Low Variance: Trees of low depth are robust to slight perturbations in the training data - the square carved out by the model is stable if you move the boundary points a bit.

Low Bias: With a high depth, we can obtain a model that correctly classifies all points on the boundary (by zig-zagging around each point).

High Variance: Trees of high depth are sensitive to perturbations in the training data, especially to changes in the boundary points.

In these images, we see that with a max depth of 4 we achieve the same classification ball, and with a depth of 100 it is slightly larger with an offshoot (signs of overfitting). However, both of these depths are very close to each other in performance, and so it is important to consider other factors like interpretability and computational efficiency.

[figure]
## How can we determine the appropriate hyper-parameters?

Cross-Validation is the key. As always we rely on CV to find the optimal set of hyper-parameters.
