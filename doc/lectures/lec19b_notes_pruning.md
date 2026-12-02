# Decision Trees: Pruning
## An Alternative to Using Stopping Conditions

When constructing decision trees, one common approach to prevent overfitting is to specify stopping conditions, such as a maximum tree depth or a minimum number of points in a region. However, pre-specifying these conditions can lead to potential issues. Stopping too early may result in an underfit model, while stopping too late can lead to an overly complex and overfit model.

To address this challenge, we can explore alternative strategies. One approach is to consider multiple stopping criteria and cross-validate to determine the best combination. By evaluating the performance of the tree using different stopping conditions, we can identify the configuration that yields the optimal balance between simplicity and accuracy.

Another alternative is to adopt a pruning technique, which involves selectively removing branches or subtrees from an already grown decision tree. Instead of explicitly stopping the tree's growth, pruning allows us to simplify an existing complex tree.

## Example: Master's Applications

Before delving into the pruning technique, let's consider an example scenario to better understand its practical application. Please note that the following representation is purely fictional and serves for pedagogical purposes only—it does not accurately reflect the actual admission committee process.

[figure]

In the given example, we have a decision tree for assessing master's applications. Each node represents a question or criterion used for evaluating applicants, such as GPA, letters of recommendation, and GRE scores. The tree's structure guides the decision-making process, ultimately leading to an admission decision.

However, this tree appears quite complex, potentially indicating overfitting. Instead of halting the tree's growth prematurely, we can employ pruning techniques to obtain a simpler, yet effective, decision tree.

## Pruning Techniques

Pruning refers to the process of selectively reducing the size of a decision tree by removing branches or subtrees. Among various pruning methods, one commonly used approach is cost complexity pruning.

The cost complexity pruning process involves assigning a cost to each node in the tree based on its complexity and accuracy. The cost is defined as follows:

[figure]

In this formula, $Error(T)$ represents the error measure of the tree $T$, $|T|$ denotes the number of leaf nodes in $T$, and $\alpha$ is a hyperparameter that balances the trade-off between tree complexity and accuracy.

The pruning process can be visualized as follows:

[figure]

Initially, we start with a full-grown decision tree, represented as $T_0$. From there, we iteratively evaluate different pruning options to create a sequence of pruned trees $T_1, T_2, \ldots, T_L$, where $T_L$ is the tree consisting of only the root node. This process follows a bottom-up approach, considering subtrees and their corresponding cost complexity scores.

To determine the optimal tree, we need to find the best value for the hyperparameter $\alpha$. This is typically achieved through cross-validation, where we assess the performance of each pruned tree using a validation set. The choice of $\alpha$ corresponds to the pruned tree that maximizes the difference in cost complexity scores compared to the full tree.

The pruning algorithm can be summarized as follows:

Start with a full tree $T_0$, where each leaf node is pure.

Replace a subtree in $T_0$ with a leaf node to obtain a pruned tree $T_1$. The selection of the subtree aims to minimize the expression:

$$\frac{Error(T_0) - Error(T_1)}{\alpha \left(|T_0| - |T_1|\right)}$$

Iterate this pruning process to obtain a sequence of pruned trees $T_0, T_1, \ldots, T_L$, where $T_L$ consists of only the root node. This process follows a bottom-up approach, considering subtrees at each iteration.

Select the optimal tree $T_i$ using cross-validation.

It's worth noting that the pruning process implicitly optimizes the cost complexity score defined earlier at each step, even though we don't explicitly compute it.

## Evaluating Pruning Options

Let's consider an example where we have a full tree $T_0$:

[figure]

To prune this tree, we have several possible options. We can prune individual branches or subtrees, resulting in different pruned trees denoted as $T^\star$:

[figure]

For each potential pruning, we obtain a set of pruned trees:

[figure]

Now, the question arises: How do we determine the best pruned tree?

The selection process involves maximizing the difference in the cost complexity scores between the full tree and each pruned tree. We want to find the pruned tree that maximizes $C(T) - C(T^\star)$, where:

[figure]

In other words, we aim to maximize $C(T) - C(T^\star)$ by comparing the error measure $E(T)$ and $E(T^\star)$, as well as the tree sizes $|T|$ and $|T^\star|$. Our goal is to maximize $C(T) - C(T^\star)$ such that:

$argmax[C(T) - C(T^\star)]$

$argmax [E(T) - E(T^\star) + \alpha|T| - \alpha |T^\star|]$

$argmax [\frac{E(T) - E(T^\star)}{\alpha|T^\star| - \alpha|T|} - 1]$

$argmax[ \frac{E(T) - E(T^\star)}{\alpha|T^\star| - \alpha|T|}]$

$argmin [ \frac{E(T) - E(T^\star)}{\alpha|T| - \alpha|T^\star|}]$

This iterative procedure of selecting the optimal pruned tree from a given pruned tree is repeated until we obtain the final pruned tree $T^{(L)}$. Therefore, we can instead, at each step, minimize:

$$\frac{E(T) - E(T^\star)}{\alpha \left(|T| - |T^\star|\right)}$$

This iterative pruning process considers multiple levels of pruning, leading to a sequence of pruned trees $T^{(1)}, T^{(2)}, \ldots, T^{(L)}$.

Finally, we select the optimal tree $T^{(i)}$ using cross-validation. This tree represents the pruned version that achieves the best performance on the validation set.

## Choosing the Optimal Hyperparameter

Now, you might wonder, how do we determine the optimal hyperparameter $\alpha$?

To find the best $\alpha$, we follow these steps:

Fix a specific value for $\alpha$.

Find the best tree, $T^\star$, for the given $\alpha$ by evaluating the cost complexity score $C(T)$.

Use cross-validation to determine the best $\alpha$ by assessing the error measure on the validation set.

This iterative process allows us to identify the hyperparameter $\alpha$ that yields the most suitable pruned tree.

By employing pruning techniques and optimizing the cost complexity score, we can effectively simplify decision trees and mitigate overfitting, resulting in more interpretable and generalized models.
