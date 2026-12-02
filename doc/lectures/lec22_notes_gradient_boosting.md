# CS1090A Lecture 22 — Boosting

Start with a small decision tree. Check where its predictions miss the observed values, then train another small tree to predict those misses. Add part of the new tree’s prediction and repeat. This lecture develops that idea through an exam analogy, a worked regression example, and a review of gradient descent.

## Table of Contents

Part A. The idea behind boosting

Two ways to build an ensemble of trees

The exam analogy

Part B. Gradient boosting with squared-error loss

A weighted sum of weak learners

First fit and first residuals

First correction

Second correction

Training, learning rate, and early stopping

Predicting a new point

Part C. From residual updates to gradient descent

What one correction does to a residual

Why use an iterative solver

How gradient descent chooses a step

The connection to gradient boosting

## Part A. The idea behind boosting
### Two ways to build an ensemble of trees

Tree ensembles are a common choice for tabular data.

[figure]

The lecture points to Kaggle competitions as an example and shows a 2016 interview with Kaggle founder Anthony Goldbloom.

[figure]

Goldbloom describes random forests as a frequent winner and XGBoost as a newer contender for structured data.

[figure]

The instructor also mentions data augmentation for neural networks and leaves it for CS1090B.

To see how bias and variance differ, think of each dot as a prediction for the same input from a model trained on a different sample.

[figure]

In the left target, the predictions cluster away from the center, showing high bias and low variance. In the right target, they spread around the center, showing lower bias and higher variance. A tree with few leaves can underfit because it has too few splits to capture the pattern. Letting the tree grow helps it fit the training data more closely.

[figure]

As a tree grows, its bias tends to fall, but its splits can become more sensitive to the particular training sample, raising variance. The lecture writes the expected squared prediction error as

$$\mathbb{E}\big[(y-\hat y)^2\big] = \mathrm{Bias}^2 + \mathrm{Variance} + \sigma^2.$$

Here $\sigma^2$ represents irreducible noise. The plot shows how the two terms that depend on the model change with complexity.

[figure]

The total error can be lowest at an intermediate level of complexity. Pruning limits the complexity of an individual tree.

Bagging trains trees on separate bootstrap samples, obtained by sampling the training data with replacement. It combines the predictions by averaging for regression or voting for classification. If different trees fit different noise patterns, combining their predictions can cancel some of that variation. A systematic error that the trees share can persist in the average. Think of using the average course evaluation to decide whether to take a class. The opinions of many students can give a more stable picture than the most enthusiastic or most dissatisfied reviews alone.

[figure]

Random forests also sample candidate predictors at each split. A fresh subset can be chosen at the next split. This makes the trees less similar, so averaging can reduce variance further. The gain depends on how correlated the trees still are. On the error plot, the leftward arrow starts with deep, high-variance trees. Prediction can be slow when the model has to traverse many deep trees for each new point.

[figure]

Boosting offers a second route to strong tabular predictions. It starts with a simple, high-bias predictor and adds small trees in sequence. Each addition tackles errors left by the current ensemble. Together, the trees can capture patterns that one tree misses. The rightward arrow shows how adding learners can address underfitting while the individual trees stay small. The chart’s zero-bias label shows an idealized limit. The actual reduction depends on the model and data.

[figure]

The lecture credits Robert Schapire and Yoav Freund’s 1996 AdaBoost work as an early implementation of boosting. Several weak learners, each with a limited ability to make good predictions, can form a stronger rule when they are chosen and combined well. XGBoost and LightGBM are two libraries for training boosted trees.

[figure]
### The exam analogy

Imagine a fictional exam on boosting where an A-range grade is required to pass.

[figure]

One imagined shortcut is to travel back to 1996, offer Schapire and Freund stock tips from the future, learn boosting from them, and return to take the test. The study strategy that illustrates boosting starts with papers from previous years.

[figure]
#### Test a first rule

Ask another student for a simple rule and try it on past exams. The first rule is “Never pick option D.” It works 60% of the time in this example. Mark the questions it gets wrong.

[figure]
#### Target questions the first rule missed

Give a teaching fellow the questions the first rule missed. The fellow suggests thinking about depth when a question involves decision trees. The second rule helps with some of the missed questions. Mark the mistakes that remain.

[figure]
#### Try a rule for the remaining mistakes

Take the remaining mistakes to the professor. The professor suggests cross-validation.

[figure]

Try the third rule on the questions that are still wrong. In the example, it gets another question right.

[figure]
#### Weight the rules and take the test

Use the three rules together. Give more weight to rules that have worked better on the practice questions.

Rule

	

Accuracy shown in the slides

Never pick option D

	

60%

Think about depth for tree questions

	

64%

Use cross-validation

	

70%

[figure]

In the example, the weighted rules earn 90% on the new exam. That is an A−, which counts as a pass in the story.

[figure]

In boosting, each new learner works on errors left by the learners so far. The final prediction combines the learners’ outputs using their weights.

## Part B. Gradient boosting with squared-error loss
### A weighted sum of weak learners

Kearns and Valiant’s weak learnability question asks whether weak learners can be combined into a strong learner. The lecturer’s example is a jar of jelly beans. Individuals can give rough estimates, and a combined estimate can draw on more information than any one guess.

[figure]

Let $H$ be the set of candidate learners, $T_h(x)$ the prediction of learner $h$, and $\lambda_h$ its weight. The ensemble prediction is

$$T(x) = \sum_{h\in H}\lambda_h T_h(x).$$

Each term contributes the learner’s prediction multiplied by its weight. In this lecture the learners are decision trees. Build one tree at a time. At each step, fit the new tree to the negative gradient of the loss. For squared-error regression, the current residuals are proportional to that negative gradient and serve as the new tree’s training targets.

### First fit and first residuals

The example predicts a continuous $y$ from one feature $x$. Each tree is a stump, a tree with one split. Its prediction in each of its two leaves is the mean of the training targets that reach that leaf. There is visible structure within the groups that a single flat prediction in each leaf misses.

Choose the first split at $x=6.8$. The initial fit $F_0$ is the tree $T^{(0)}$. The mean observed $y$ is about $0.20$ on the left and $7.49$ on the right.

$$T^{(0)}(x)=
\begin{cases}
0.20, & x\leq 6.8,\\
7.49, & x>6.8.
\end{cases}$$

[figure]

For observation $i$, compute $r_i^{(0)}=y_i-T^{(0)}(x_i)$. On the left, subtract $0.20$ from each observed target. On the right, subtract $7.49$. A point above the predicted level has a positive residual. A point below it has a negative residual. The next fit uses these signed differences as its targets.

[figure]
### First correction

Fit a second stump $T^{(1)}$ to the pairs $(x_i,r_i^{(0)})$. Its split is at $x=3.5$. It predicts a mean residual of about $1.62$ at or below the split and $-1.27$ above the split.

[figure]

Add a fraction of this prediction to the initial fit. The demonstration fixes the learning rate at $\lambda=0.5$, so the new fit is $F_1(x)=T^{(0)}(x)+0.5T^{(1)}(x)$. The lecturer uses whack-a-mole to explain the smaller update. A stump shares one correction across a whole leaf. A full correction can improve some points in that leaf and make others worse. Taking a fraction makes the revision more gradual.

[figure]

The two splits create three regions. The table shows the arithmetic with the rounded leaf values from the slides. The plots use the underlying values before rounding.

Region

	

Initial prediction

	

Half the residual tree prediction

	

Updated prediction

$x\leq3.5$

	

$0.20$

	

$0.5(1.62)$

	

$1.01$

$3.5 < x\leq6.8$

	

$0.20$

	

$0.5(-1.27)$

	

about $-0.44$

$x>6.8$

	

$7.49$

	

$0.5(-1.27)$

	

about $6.86$

Recompute the residuals $r_i^{(1)}=y_i-F_1(x_i)$. The errors now measure the distance to the updated prediction line, so they reflect the effect of both trees.

[figure]
### Second correction

Fit a third stump $T^{(2)}$ to the recomputed residuals. It splits at $x=3.1$ and predicts about $0.91$ on the left and $-0.58$ on the right. Add half of this prediction to $F_1(x)$ to obtain $F_2(x)$.

[figure]

The new split adds another level to the staircase. Using the higher-precision values in the slide’s arithmetic, the final steps are about $1.46$, $0.71$, $-0.73$, and $6.56$ from left to right. These are the values of the sum across the intervals defined by $3.1$, $3.5$, and $6.8$.

[figure]

The staircase shows the sum of the three predictions. The ensemble stores the stumps separately, with weight $1$ for the initial tree and $0.5$ for each correction.

[figure]
### Training, learning rate, and early stopping

For squared-error boosting, the general procedure is as follows.

Choose an initial predictor $F_0$. The demonstration used a stump. The mean of the training values of $y$ is another common starting prediction.

Compute the residual $r_i=y_i-F_0(x_i)$ for each training observation.

Fit a regression tree $h$ to the current pairs $(x_i,r_i)$. Each leaf predicts the mean residual of the training observations in that leaf.

Update the predictor for every input using $F(x)\leftarrow F(x)+\lambda h(x)$.

Recompute the residuals using the updated predictor. Repeat the fit, update, and residual calculation for the chosen number of trees.

The trees are trained sequentially because each new set of targets depends on the existing ensemble. Random forest trees can be trained independently. In the gradient boosting example, the initial tree is fit directly to the observed targets and the same $\lambda$ scales the later corrections. Implementations can handle initialization differently. AdaBoost sets each learner’s weight from its performance in that round.

Each correction aims to reduce training loss. An overly large update can raise it. Even as training loss falls, the ensemble can eventually fit noise in the training residuals. Deep correction trees can reach that stage quickly. In a random forest, averaging more trees typically stabilizes the predictions.

To choose when to stop, track the error on validation data or use cross-validation. Training error can keep falling while validation error starts rising. Use the stage with the best validation performance as the stopping point. A smaller learning rate makes smaller changes and usually needs more trees. It takes longer both to correct underfitting and to reach the point where further fitting can hurt validation performance. A larger learning rate changes predictions more quickly, which saves iterations but can make corrections too aggressive. In the example, $0.5$ illustrates the mechanism. The lecture leaves the general choice of $\lambda$ and convergence as questions for the mathematical treatment.

### Predicting a new point

Send the new $x$ through each stump and add the weighted leaf predictions. For $x=4$, the first tree gives $0.20$ because $4\leq 6.8$. The two correction trees give $-1.27$ and $-0.58$ because $4$ exceeds both of their splits.

$$F_2(4)=T^{(0)}(4)+0.5T^{(1)}(4)+0.5T^{(2)}(4)
\approx 0.20+0.5(-1.27)+0.5(-0.58)\approx -0.73.$$

## Part C. From residual updates to gradient descent
### What one correction does to a residual

Consider one training observation $(x_i,y_i)$. The first tree predicts $T^{(0)}(x_i)$, so $r_i^{(0)}=y_i-T^{(0)}(x_i)$. The next tree is trained to predict $r_i^{(0)}$. A fitted stump has one value per leaf, so its prediction $T^{(1)}(x_i)$ only approximates that particular residual.

$$\begin{aligned}
F_1(x_i) &= T^{(0)}(x_i)+\lambda T^{(1)}(x_i),\\
r_i^{(1)} &= y_i-F_1(x_i)\\
&= y_i-T^{(0)}(x_i)-\lambda T^{(1)}(x_i)\\
&=r_i^{(0)}-\lambda T^{(1)}(x_i).
\end{aligned}$$

The same update applies at each round. The correction can have either sign, and an individual residual can move farther from zero even when the overall fit improves. When does the update reduce training mean squared error? The lecture defers the proof and turns to gradient descent to reason about the step size and convergence.

### Why use an iterative solver

An objective or loss function gives a number to minimize. When the objective is differentiable, taking the partial derivatives and setting them to zero identifies candidate stationary points. For a differentiable convex objective, a stationary point is a global minimum. The lecture uses a bowl-shaped loss for intuition.

In ordinary least squares, the stationary-point equations can be solved algebraically. The course’s example is the closed-form expression $\hat\beta=(X^{\mathsf T}X)^{-1}X^{\mathsf T}y$ when the inverse exists. The logistic regression objective is convex too. Its stationary-point equations generally require a numerical solver. Convexity tells us about the objective’s shape. A closed-form solution depends on whether the equations can be solved explicitly. Gradient descent is one iterative way to search for a minimum.

### How gradient descent chooses a step

Picture being on a mountain in the dark, with a village downhill. You can test a step and use the local slope to tell which way lowers your elevation. In optimization, the horizontal position represents a weight $w$ and the vertical height represents the loss $L(w)$. You can evaluate the loss and its derivative at your current position even when you cannot see the whole surface.

#### 1. Choose a starting weight

Choose an initial weight $w^{(0)}$ and evaluate its loss $L(w^{(0)})$.

[figure]
#### 2. Compute the derivative

Compute the derivative at the starting weight. The tangent shows the slope there. In this example, the slope is negative, so the loss falls as you move to the right.

[figure]
#### 3. Take a downhill step

Move the weight in the direction opposite the derivative. A positive derivative sends you left. A negative derivative sends you right, as it does here.

[figure]
#### 4. Recompute the derivative

The new weight $w^{(1)}$ has lower loss in this example. Compute the derivative at $w^{(1)}$ to choose the direction of the next step.

[figure]
#### 5. Continue while the loss falls

Apply the same update from each new weight. In this example, two successive moves to the right lower the loss each time.

[figure]
#### 6. Stop when the loss stops improving

As the weights approach the bottom of the curve, the slope flattens. Stop when another update gives no meaningful improvement in the loss.

[figure]
#### Learning rate and update rule

For a fixed learning rate, a steeper slope gives a larger step and a flatter slope near a minimum gives a smaller step. The constant $\lambda$ in the update is the learning rate. The minus sign points the step in the direction that locally decreases the loss.

$$\begin{aligned}
w_{\mathrm{new}}&=w_{\mathrm{old}}+\text{step},\\
\text{step}&=-\lambda\,\frac{dL}{dw}(w_{\mathrm{old}}),\\
w^{(i+1)}&=w^{(i)}-\lambda\,\frac{dL}{dw}(w^{(i)}).
\end{aligned}$$

Here $i$ is the iteration number. A step that is too large can overshoot a minimum and increase the loss. For a smooth convex loss with a minimum, an appropriate learning rate lets gradient descent approach a global minimum. For several weights, use the gradient $\nabla L(w)$, the vector of partial derivatives. It points in the direction of steepest local increase. The update $w\leftarrow w-\lambda\nabla L(w)$ goes in the opposite direction.

[figure]

Gradient descent is a first-order method. Its step uses the slope at the current point. The discussion also names Newton and Gauss–Newton and mentions L-BFGS when considering methods that use or approximate curvature information. The Hessian collects the second derivatives. Computing it can be expensive, which motivates approximations.

### The connection to gradient boosting

The final teaching slide compares the two iterative procedures. Both start with a guess and repeatedly change it with a step scaled by a learning rate.

	

Gradient descent on model weights

	

Gradient boosting

Starting point

	

An initial set of weights $w^{(0)}$

	

An initial predictor $T^{(0)}$

Update

	

$w\leftarrow w-\lambda\nabla L(w)$

	

$F\leftarrow F+\lambda T^{(i)}$

When to stop

	

The objective stops improving

	

The residuals stop shrinking in the slide’s comparison. Use validation to choose the model for new data.

Linear and logistic regression have coefficients $\beta$, and a neural network with a fixed architecture has a vector of trainable weights $w$. The gradient tells us how to change those weights. The tree ensemble is nonparametric here. Its prediction function grows as the algorithm adds trees, each with learned splits and leaf values. What are the variables in this update, and what plays the role of the gradient? The lecture leaves those questions for the next class.
