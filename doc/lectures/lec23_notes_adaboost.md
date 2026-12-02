# AdaBoost
## Introduction to AdaBoost

There are two main ideas in AdaBoost:

AdaBoost is a method for iteratively building a complex model T by combining several weak learners to produce a strong model. In AdaBoost, the weak learner used is known as a stump, i.e., 1 node with 2 leaves.

[figure]

Each new stump added to the ensemble model T learns from the mistakes of the previous stump. This is done by assigning observations that the current model incorrectly classifies with higher weight.

Consider the following dataset, with 2 predictors $x_1$ and $x_2$, where all data points are classified into either Class 1 $y_n = 1$ (represented by orange circles) or Class 2 $y_n = -1$ (represented by blue triangles)

[figure]

## AdaBoost algorithm

Step 1: Fit a stump $S(0)$ on the dataset.

​ This will divide the data points into 2 based on the choice of split.

[figure]
[figure]

Step 2: Assume we initialize each data point to have equal weight of $\frac{1}{N}$. Then calculate the total error in the stump using:

$$\epsilon^{(0)} = \sum_{n=1}^N w_n^{(0)} \mathcal{I} (y_n \neq S^{(0)} (x_n))$$

[figure]

Splitting the data points using $x_1 > 4.6$ results in a total error of, $\text{Error}(\epsilon) = \frac{1}{8} + \frac{1}{8} = \frac{2}{8}$

Step 3: Now that we have the first weak learner, we will assign the stump a scaling factor, $\lambda^{(0)}$, that indicates how much it contributes to the entire ensemble.

We assign $\lambda$ to each successive stump as it offers some flexibility, and we can give more importance to stumps that perform better. Let this model’s scaling factor $\lambda$ be 0.25.

[figure]

Step 4: Construct the ensemble model $T^{(0)}$ using:

$$ \begin{equation} T^{(i)} \leftarrow \begin{cases} \lambda^{(i)} S^{(i)} & \text{i=0} \\ T^{(i-1)} + \lambda^{(i)}S^{(i)} & \text{i=1, 2, ...}. \end{cases} \end{equation} $$

[figure]

Step 5: Adjust the weights assigned to each data point to ensure the next stump focuses on the points misclassified by the ensemble using the following equation:

$$w_n^{(1)} \leftarrow \frac{w_n^{(0)} e^{-\lambda y_ns^{(0)} (x_n) } }{z} = \frac{w_n^{(1')}}{z}$$

This causes to increase weights of misclassified samples and decrease the weights of correctly classified samples.

[figure]

From the previous equation, we have $w_n^{(i)}$ as the new weights which is computed from the old weights, $w_n^{(0)}$. $y_n$ is the groud truth which is either -1 or 1 while the prediction from the previous ensemble is represented by $T^{(0)} (x_n)$. The new weight is obtained post normalization by a factor $z$.

Thus, for our example we have;

$$ w^{(1)} \leftarrow \frac{w^{(1')}}{z} = \frac{ \frac{1.3}{8} }{ \frac{1.3}{8}*2 + \frac{0.7}{8} *6 } \approx \frac{1.5}{8} $$

$$ w^{(1)} \leftarrow \frac{w^{(1')}}{z} = \frac{ \frac{0.7}{8} }{ \frac{1.3}{8}*2 + \frac{0.7}{8} *6 } \approx \frac{0.8}{8} $$

[figure]

Step 6: Create another stump $S^{(1)}$ on the re-weighted data.

It is important to notice that the $S^{(1)}$ has correctly classified the data points that $T^{(0)}$ misclassified.

[figure]

Step 7: With the new weights, calculate the total error in the stump using:

$\epsilon^{(1)} = \sum_{n=1}^N w_n^{(1)} \mathcal{I} (y_n \neq S^{(1)} (x_n))$

[figure]

Splitting the data points using $x_2 > 8$ results in a total error of, $\text{Error}(\epsilon) = \frac{0.8}{8} + \frac{0.8}{8} + \frac{0.8}{8} = 0.3$

Step 8: Assign the stump a scale, $\lambda^{(1)}$, that indicates how much it contributes to the entire ensemble.

Let this model weight $\lambda^{(1)}$ be 0.20.

Step 9: Construct the ensemble model $T^{(1)}$ using:

$$ \begin{equation} T^{(i)} \leftarrow \begin{cases} \lambda^{(i)} S^{(i)} & \text{i=0} \\ T^{(i-1)} + \lambda^{(i)}S^{(i)} & \text{i=1, 2, ...}. \end{cases} \end{equation} $$

[figure]
[figure]

Repeating the same process again, we get:

[figure]
[figure]

### Summary - AdaBoost Algorithm

Step 1: Given training data ${ (x_1, y_1), ..., (x_N, y_N) }$, choose an initial distribution $w_n^{(0)} = \frac{1}{N}$, 
For 𝑖 = 0 . . . until stopping condition is met:

Step 2: Train a weak learner $S^{(i)}$ using weights $w_n^{(i)}$

Step 3: Calculate the total error of the weak learner using:

$$\epsilon^{(i)} = \sum_{n=1}^N w_n^{(i)} \mathcal{I} (y_n \neq S^{(i)} (x_n))$$

​Step 4: Calculate the importance of each model $\lambda^{(i)}$

​Step 5: Construct the ensemble model using:

$$ \begin{equation} T^{(i)} \leftarrow \begin{cases} \lambda^{(i)} S^{(i)} & \text{i=0} \\ T^{(i-1)} + \lambda^{(i)}S^{(i)} & \text{i=1, 2, ...}. \end{cases} \end{equation} $$

​Step 6: Adjust the weights assigned to each data point to ensure the next stump focuses on the points misclassified by the previous stump

$$ w_n^{(i)} \leftarrow \frac{w_n^{(0)} e^{-\lambda y_nT^{(0)} (x_n) } }{z} = \frac{w_n^{(1')}}{z}, \text{where} T^{(i)}(x) = sign [ T^{(i-1)}(x) + \lambda^{(i)}S^{(i)}(x) ] $$

Final Model:

$$ T^{(i)}(x) = \text{sign} \left[ \sum_{i=1}^T \lambda^{(i)} S^{(i)}x \right] $$

### Common questions on AdaBoost?

How do I create a stump?

In AdaBoost the stumps are created using simple decision tree with max_depth = 1

How to use the normalized weights to make stump?

Create a new dataset of same size of the original dataset with repetition based on the newly updated sample weight.

How do I calculate scaling factor $\lambda^{(i)}$ of each stump?

In gradient boosting for regression, we minimize the MSE loss. In AdaBoost, the function we choose is called exponential loss:

$$\text{Exp Loss} = \frac{1}{N} \sum_{n=1}^N e^{(-y_n \hat{y}_n)} \text{ where } y_n \in \{-1, 1\}$$

Exponential loss is differential with respect to $\hat{y}_n$ and it is an upper bound of error.

## Choosing the Learning Rate

Unlike in the case of gradient boosting for regression, we can analytically solve for the optimal learning rate for AdaBoost, by optimizing:

$$\underset{\lambda}{\operatorname{argmin}} \frac{1}{N} \sum_{n=1}^{N} e^{( -y_n(T + \lambda^{(i)} S^{(i)}(x_n) ) )}$$

In doing so, we get: 

$$ \lambda^{(i)} = \frac{1}{2} \ln \left( \frac{1 - \epsilon}{\epsilon} \right) \text{ where } $$

$$ \epsilon = \sum_{n=1}^N w_n^{(i)} \mathcal{I} (y_n \neq T^{(i)}(x_n)) ; w_n^{(i+1)} \leftarrow \frac{w_n^{(i)} e^{-\lambda^{(i)} } }{Z} $$

Thus, the algorithm as summarized above.

## Mathematical Formulation - AdaBoost
### Gradient Descent with Exponential Loss

The exponential loss of AdaBoost is given by;

$$\text{Exp Loss} = \frac{1}{N} \sum_{n=1}^N e^{(-y_n \hat{y}_n)}$$

Similar to what we did for gradient boosting, compute the gradient for the loss w.r.t the predictions:

$$ \nabla_{\hat{y}} \text{Exp Loss} = [ -y_1e^{(-y_1\hat{y}_1)}, ... , -y_ne^{(-y_n \hat{y}_n) } ] $$

Set $w_n = exp(-y_n\hat{y}_n)$

Notice that when $y_n = \hat{y_n}$, the weight $w_n$ is small; when $y_n \neq \hat{y_n}$, the weight is larger.

$$ \nabla_{\hat{y}} \text{Exp Loss} = [-y_1w_1, . . . , -y_nw_n ] $$

This way, we see that the gradient is just a re-weighting applied to the target values.

The update step in the gradient descent is; 
$$ \hat{y}_n \leftarrow \hat{y}_n + \lambda w_ny_n, n = 1,..., N $$

Just like in gradient boosting, we approximate the gradient, $\lambda w_ny_n$, with a simple model, $S^{(i)}$, that depends on $x_n$.

This means training $S^{(i)}$ on a re-weighted set of target values, $\{ (x_1, w_1y_1), . . . , (x_N, w_Ny_N) \}$

That is, gradient descent with exponential loss means iteratively training simple models that focuses on the points misclassified by the previous model.

## Comparison: Gradient Boosting and AdaBoost

In Gradient Boost we minimize the MSE given by; $\text{MSE} = \frac{1}{N} \sum_{n=1}^N (y_n - \hat{y_n})^2$, while in AdaBoost we minimize the exponential loss given by $\text{Exp Loss} = \frac{1}{N} \sum_{n=1}^N e^{(-y_n \hat{y_n})}$

Gradient Boost computes the gradient for the loss w.r.t predictions $\nabla_{\hat{y}} \text{MSE} = -2[r_1, . . ., r_n]$, whereas AdaBoost computes the gradient $\nabla_{\hat{y}} \text{Exp Loss} = [-y_1w_1, . . . , -y_nw_n ]$ by setting $w_n = exp(-y_n \hat{y}_n)$

The update step in Gadient Boost is given by $\hat{y_n} \leftarrow \hat{y_n} + \lambda \hat{r_n} n = 1, ..., N$. The update step in the case of AdaBoost is given by $\hat{y_n} \leftarrow \hat{y_n} + \lambda w_ny_n, n = 1, ..., N$

## Final thoughts on Boosting

There are few implementations on boosting:

XGBoost: An efficient Gradient Boosting Decision

LGBM: Light Gradient Boosted Machines. It is a library for training GBMs developed by Microsoft, and it competes with XGBoost

CatBoost: A new library for Gradient Boosting Decision Trees, offering appropriate handling of categorical features
