# Practice Midterm 2, Coding Practice (Ed lesson 181328, slide 1114343)

Captured 2026-12-01 from a fresh practice attempt. Indentation restored by hand; options are listed in the order Ed showed them. No answers were submitted.

## Question 1 (1 point)

```python
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier
from sklearn.metrics import accuracy_score
import numpy as np

np.random.seed(42)

X_train, X_val, y_train, y_val = train_test_split(
    X, y, test_size=0.3, shuffle=True)

depths = [1, 2, 4, 6, 8]                                   # Line A
acc_list = []                                              # Line B

for d in depths:                                           # Line C
    clf = DecisionTreeClassifier(max_depth=d, random_state=0)  # Line D
    clf.fit(X_train, y_train)                              # Line E
    preds = clf.predict(X_val)                             # Line F
    acc_list.append(accuracy_score(y_val, preds))          # Line G

best_depth = depths[np.argmax(acc_list)]                   # Line H
```

Assume X and y have already been defined earlier in the script. Your task is to identify what the code below is doing.

- Performing k-fold cross-validation to find the depth that maximizes training accuracy.
- Randomly searching over tree depths and selecting the best one.
- Training several decision trees with different max_depth values and choosing the one with the highest validation accuracy.
- Fitting a single decision tree but evaluating it multiple times to reduce variance.

## Question 2 (1 point)

```python
from sklearn.ensemble import RandomForestClassifier

depths = [2, 4, 6, 8]    # Line A
models = []              # Line B

for d in depths:         # Line C
    clf = RandomForestClassifier(max_depth=d, n_estimators=50)
    clf.fit(X_train, y_train)
    models.append(clf)
```

What is Line C doing?

- Randomly selecting a tree depth
- Looping over the candidate max_depth values to train multiple models
- Performing bagging inside each Random Forest
- Computing the out-of-bag predictions

## Question 3 (1 point)

```python
alphas = np.linspace(0.0, 1.0, 6)   # Line A
val_scores = []                     # Line B

for a in alphas:                    # Line C
    model = LogisticRegression(C=1.0, penalty='l2', solver='lbfgs')
    model.fit(X_train, y_train)
    preds = model.predict_proba(X_val)[:,1] ** a
    val_scores.append(preds.mean())
```

What is Line C doing?

- Computing gradients for logistic regression
- Looping over different values of the regularization hyperparameter
- Performing k-fold cross-validation
- Looping over different exponent values to modify predicted probabilities

## Question 4 (1 point)

```python
from sklearn.linear_model import LogisticRegression

model = LogisticRegression(penalty="l2", solver="liblinear")
model.fit(X_train, y_train)

probs = model.predict_proba(X_train, y_train)
```

When run, Python produces: `TypeError: predict_proba() takes 2 positional arguments but 3 were given`. What is the cause of this error?

- Logistic regression cannot compute probabilities with the liblinear solver.
- predict_proba only takes X as input; y_train should not be passed.
- The model must be refit before calling predict_proba.
- LogisticRegression requires standardization before predicting probabilities.

## Question 5 (1 point)

```python
import numpy as np
from sklearn.metrics import mean_squared_error

y_true = np.array([3, 5, 7])
y_pred = np.array([[3, 5, 7]])

mse = mean_squared_error(y_true, y_pred)
```

When run, Python produces: `ValueError: Found input variables with inconsistent numbers of samples: [3, 1]`

- y_pred contains integers instead of floats
- mean_squared_error cannot compare NumPy arrays
- y_pred has shape (1, 3) but y_true has shape (3,), causing mismatched sample counts
- The arrays must be reshaped to (-1, 1) before computing MSE

## Question 6 (1 point, drag to reorder)

Task: Train/validation split, fit decision tree, compute validation accuracy. Some lines are distractors.

```
from sklearn.model_selection import train_test_split
acc = accuracy_score(y_val, preds)
tree.fit(X_train, y_train)
from sklearn.metrics import accuracy_score
X_train, X_val, y_train, y_val = train_test_split(X, y, test_size=0.2)
tree = DecisionTreeClassifier(max_depth=4)
train_test_split = DecisionTreeClassifier()
from sklearn.tree import DecisionTreeClassifier
preds = tree.predict(X_train)
preds = tree.predict(X_val)
```

## Question 7 (1 point, drag to reorder)

Rearrange the code blocks so they reconstruct a single AdaBoost iteration: compute the weak learner's weighted error, calculate its learning rate (scaling factor) $\lambda$, and update the normalized sample weights. Some lines are distractors and should not be used.

```
lam = np.log(err)
lam = 0.5 * np.log((1 - err) / err)
w = np.exp(preds != y)
err = np.mean(preds == y)
err = np.sum(w * (preds != y))
lam = err
w = w * np.exp(-lam * y * preds)
w = w / np.max(w)
w = np.ones_like(w)
err = np.sum(preds * y)
w = w + lam
w = w / np.sum(w)
```

## Question 8 (free response, compare with the provided solution)

The code below implements one Metropolis step using the unnormalized posterior density $\pi(x)$ and a symmetric proposal distribution, $q(x_\text{prop}|x_\text{curr})$.

Assume we have three helper functions:

- `target(x)` returns the (unnormalized) target density $\pi(x)$
- `q(x_prop, x_curr)` returns the density $q(x_\text{prop} \mid x_\text{curr})$
- `q_sample(x_curr)` returns a sample from $q(x_\text{prop} \mid x_\text{curr})$

```python
import numpy as np

def metropolis_step(x_curr):
    # propose a new point
    x_prop = q_sample(x_curr)

    # Metropolis acceptance ratio (symmetric proposal)
    ratio = target(x_prop) / target(x_curr)

    alpha = min(1.0, ratio)

    if np.random.rand() < alpha:
        return x_prop
    else:
        return x_curr
```

Now assume that both `q_sample(x_curr)` and `q(x_prop, x_curr)` have been modified to use a new proposal distribution which is asymmetric. Modify the code above so that it correctly implements a Metropolis-Hastings step which accommodates the new asymmetric proposal distribution.

Hint: the acceptance probability for the Metropolis-Hastings algorithm is

$a = \min\bigg\{1, \frac{\pi(x_\text{prop})q(x_{\text{curr}}|x_\text{prop})}{\pi(x_\text{curr})q(x_{\text{prop}}|x_\text{curr})}\bigg\}$

## Question 9 (1 point)

```python
clf = DecisionTreeClassifier(max_depth=None)
clf.fit(X_train, y_train)
clf.max_depth = 1
preds = clf.predict(X_test)
```

What happens when max_depth is changed after fitting?

- The tree is automatically pruned to depth 1, and predictions use only the root node's split.
- A ValueError is raised because hyperparameters cannot be modified after fitting.
- The tree uses depth 1 for predictions but retains the full structure in memory for potential refitting.
- Changing hyperparameters after training does nothing; the tree structure is already built.
