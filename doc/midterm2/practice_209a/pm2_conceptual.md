20 points total
Question 1
1 point

A logistic regression model was used to predict whether $Y=1$ based on two predictors, $X_1$, $X_2$. The scatterplot is shown below with the classification boundary, using the standard $p=0.5$ threshold, is shown in solid black. 

[IMG 1]

Which of the following classification boundaries would result if instead a $p=0.7$ threshold was used? 

[IMG 2]
[IMG 3]
[IMG 4]
[IMG 5]
Question 2
1 point

There are two categories of random variables. Discrete and Uniform.

True
False
Question 3
1 point

You update a Beta prior with Monday's data to get a posterior, then update that posterior with Tuesday's data. A colleague pools both days and updates the original prior once. Assuming the observations are independent given the parameter, how do the two final posteriors compare?

They are identical, because the combined likelihood is the product of the two days' likelihoods either way.

They differ, because updating twice applies the prior's influence twice.

They are identical only if the two days' observations are exchangeable, which pooling assumes and sequential updating does not.

Question 4
1 point

A colleague fits Bayesian linear regression with Gaussian errors and a prior so wide it is essentially flat over every plausible coefficient value. They report that the posterior MODE matches the least-squares estimate to three decimal places. What does this tell you?

Nothing is wrong — with a flat prior the posterior is proportional to the likelihood, so its mode coincides with the least-squares estimate.

The model is overfitting, because a flat prior applies no regularisation and least squares is unregularised.

The sample must be very large, because only then do the two approaches agree.

Question 5
1 point

In a dataset, every applicant with income above 80000 repaid their loan and every applicant below it defaulted. Maximum likelihood logistic regression fails to converge: the coefficient on income increases without bound. A Bayesian fit uses a Normal prior with standard deviation 2.5 on that coefficient. What does its posterior look like?

It has a finite maximum at a large coefficient value, because the prior decays fast enough that the product with the likelihood does have one.

It also increases without bound, because the prior applies to the intercept rather than to the slopes.

It concentrates at zero, because the prior is centred there and the likelihood has no finite maximum to move it.

Question 6
1 point

Suppose you are training a decision tree to perform classification on a dataset with two continuous numerical predictors $x_1$ and $x_2$ that are known to linearly depend on each other, but in a way that differs for classes A and B.

For class A, $x_1$ is uniformly distributed between 0 and 1, and $x_2=x_1$ for every training example of class A.

For class B, $x_1$ is uniformly distributed between 0.5 and 1.5, and $x_2=2 x_1$ for every training example of class B.

When training a classification tree, what is the best decision boundary of the first split?

 $x_1=0.5$

 $x_1=0.75$

 $x_2=0.75$

 $x_2=1$

Question 7
1 point

A regression decision tree partitions the predictor space as shown in the figure below. The numbers inside the boxes indicate the mean prediction $Y$ within each region. We have two predictors $X_1$ and $X_2$, 

[IMG 6]

If we were to draw the corresponding tree it would look like this figure (TRUE is to the right) :

[IMG 7]

What is the splitting rule for each of the splits (A to D)?

A: $X_1>2$ , B: $X_2>1$ , C: $X_1>0$ , D: $X_2>0$ 

A: $X_2>1$ , B: $X_2>1$ , C: $X_1>0$ , D: $X_2>0$ 

A: $X_1>1$ , B: $X_2>1$ , C: $X_1>0$ , D: $X_2>0$ 

A: $X_1>0$ , B: $X_2>1$ , C: $X_1>0$ , D: $X_2>0$ 

Question 8
1 point

What is the main utility of Out-of-Bag (OOB) error in ensemble learning?

Enabling training on a larger dataset compared to traditional cross-validation

Assessing model performance without requiring a separate validation set

Mitigating overfitting in models with high variance

Facilitating performance comparison between different models on the same dataset

Question 9
1 point

Which of the following ARE true about Mean Decrease in Impurity and Permutation Importance?

Note: Multiple answers can be correct.

Mean Decrease in Impurity tends to be biased towards features with higher cardinality.

Permutation Importance assess how much the model accuracy decreases when the split nodes in fitted trees are randomly shuffled.

Permutation Importance provides a model-agnostic measure of feature importance, i.e., it can be used with any model that produces predictions, not just random forests.

Mean Decrease in Impurity is always preferred over Permutation Importance because it reflects the actual contribution of each feature to the final prediction.

Question 10
1 point

You are using logistic regression to predict the presence of heart disease (AHD = 1) from the maximum heart rate achieved on a stress test (MaxHR). The fitted model with a single predictor is:

$\log\left(\frac{P\left(\text{AHD}=1\right|\text{MaxHR})}{1 - P\left(\text{AHD}=1\right|\text{MaxHR})}\right) = 6.0 - 0.04 \times \text{MaxHR}$

Let Patient A have MaxHR = 150 and Patient B have MaxHR = 170. Which statement best describes their estimated odds of having heart disease?

Patient A and Patient B have the same estimated odds of heart disease.

Patient A’s estimated odds of heart disease are lower than Patient B’s by a factor of $e^{-0.8}$.

Patient A’s estimated odds of heart disease are higher than Patient B’s by a factor of $e^{0.8}$.

We cannot compare the odds without computing their exact probabilities.

Question 11
1 point

Suppose you trained a decision tree to classify individuals with and without a disease based on their gene expression profile, which has 25,000 quantitative features representing the expression of each gene. To prevent overfitting, you use a stopping condition of max_depth=5 when training your decision tree on data from 1000 individuals with the disease and 1000 individuals without the disease.

Now, your classification tree is ready to be used in practice, but clinics are asking you if you really need to know the expression of all 25,000 genes in order to classify patients. 

What is the maximum number of genes that your tree uses to classify patients?

5

31

2,000

25,000

Question 12
1 point

What type of learners do we want in gradient boosting and why?

Random forests, because they help reduce the variance introduced by boosting.

Fully grown decision trees so the model can fit the residuals perfectly at each step if the learning rate was equal to 1.0, and smaller learning rates let us gradually reduce bias. 

Weak learners, such as shallow decision trees, to avoid overfitting the residual.

Logistic regression models, because they can quickly eliminate all bias in the residuals in a few steps.

Question 13
1 point

Which of the following is an example of sampling from posterior predictive distribution?

Resample the observed dataset with replacement and compute the statistic of interest for each resample.

Use the posterior mean of the parameters and draw future outcomes only from the likelihood.

Draw parameter values from the posterior distribution, and for each draw generate new data from the model’s likelihood.

Draw parameter values from the prior distribution and simulate data before observing any samples.

Question 14
1 point

In AdaBoost, why are the sample weights updated after each weak learner is trained?

To make all training points contribute equally to the next stump

To reduce the influence of noisy observations in future iterations

To force the next stump to focus more on the points that were misclassified

To determine how much the current stump will count in the final ensemble

Question 15
1 point
Suppose we train a gradient boosting model on a single predictor x.

We obtain three weak learners (stumps), each with its own piecewise-constant prediction rule:

Tree $S^{(0)}$ (first stump):

 Split at $x\geq 6.3$ 

If $x < 6.3$ : predict 4.2

If $x \geq 6.3$ : predict 2.4

Tree  $S^{(1)}$  (second stump):

 Split at $x\geq 4.3$ 

If $x <4.3$ : predict 0.4

If $x\geq 4.3$  : predict –0.2

Tree  $S^{(2)}$  (third stump):

 Split at $x\geq 2.1$ 

If $x<2.1$ : predict 0.01

If $x\geq2.1$ : predict 0.1

Assume the learning rate is  $\eta= 0.1$.

For the test input $x=5$, what is the final gradient boosting prediction?

Hint: In this implementation, we scale all stumps with the learning rate, including $S^{(0)}$. 

Question 16
1 point

You are using logistic regression to predict whether an email is spam (1) or not spam (0). The model uses a single predictor $X$, and the estimated coefficients are: $\beta_0 =1$, $\beta_1 =−0.5$. For a new email with $X=1$, which of the following is true?

The email is equally likely to be spam or not.

The email is more likely to be spam.

The email is less likely to be spam.

We do not have enough information to tell.

Question 17
1 point

You train a regression tree with no depth limit and min_samples_leaf=1. On the training set, the error decreases with each split, but the validation error begins increasing after the tree reaches a certain depth. Which underlying mechanism best explains why regression trees exhibit this pattern?

Later splits optimize for reducing bias, so increasing depth raises variance and reduces overall accuracy

Trees attempt to maximize feature reuse, so deeper levels include redundant splits that increase error

Splits near the bottom focus on very small subsets of data, causing predictions to depend heavily on random fluctuations

The leaf prediction formula (mean of samples) becomes biased for deep nodes

Question 18
1 point

Which of the following sets of hyperparameter changes would most likely decrease the chance of overfitting in a Random Forest model?

Increase the number of estimators

Increase the maximum number of features

Increase the maximum number of leaf nodes 

Decrease tree depth 

Increase the minimum samples required to split 

Increase the minimum samples required in a leaf 

Decrease the number of estimators

Decrease the minimum impurity decrease

Increase bootstrap sample size

Increase maximum tree depth 

Decrease the minimum samples per leaf 

Increase the number of features used per split 

Question 19
1 point

Why is a bagging ensemble of decision trees less interpretable than a single tree?

The prediction comes from many trees, so no single split path explains it

Bagging does not train all trees on the full dataset

Bagging forces trees to reuse the same key features in each split

Bagging hides the contribution of each feature during training

Question 20
1 point

A decision tree selects a surrogate split for a feature that sometimes has missing values.

Feature A has a strong correlation with the original splitter, but its split sends many observations to different branches.

Feature B has weaker correlation but its split closely matches the original partition.

Why does the tree choose feature B as the surrogate?

Surrogate splits rank features by how closely they mimic the original split

Decision trees always prefer features with fewer categories

Correlation cannot be used when missingness is high

The split on feature A was not optimized during training

-----IMAGES-----
1 https://static.us.edusercontent.com/files/KTLYQe0qlr5mVpb4idmprBvK
2 https://static.us.edusercontent.com/files/TuTCoaXcibEvFfxt2mQ5lbc9
3 https://static.us.edusercontent.com/files/M9cqqcmFDuEozQc9G0py38zX
4 https://static.us.edusercontent.com/files/hXBYzveA7cT9kwfhfcLc7Zu9
5 https://static.us.edusercontent.com/files/RgfgXqTgR4YcXOR122tAu3qp
6 https://static.us.edusercontent.com/files/k5z4bqHyi6xtfrCsOEt7bI2d
7 https://static.us.edusercontent.com/files/QrmbSWPWxpgP9U4vXjobv7p5