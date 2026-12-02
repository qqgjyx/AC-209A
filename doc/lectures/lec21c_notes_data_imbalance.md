# Imbalanced classes
## Motivation

Training a Random Forest (or any machine learning model) on an imbalanced dataset can introduce unique challenges to the learning problem. For example, if we use a biased dataset to train a model, the resulting model will also be biased. Unfortunately, data imbalance is quite common in the real world. In such cases, how can we effectively evaluate the model's performance?

When evaluating the model's classification accuracy, the most commonly used metric is Accuracy. In brief, Accuracy summarizes the model's performance by calculating the number of correct predictions divided by the total number of predictions.

$$ \text{Accuracy} = \frac{\text{Number of correct predictions}}{\text{Total number of predictions}} $$

## Limitation of Accuracy score: COVID-19 test example
[figure]

Let's say we have a binary classification problem where we need to predict whether a person has a COVID or not. In our dataset, we have 1,000 samples, out of which only 10 samples belong to the positive class (people with COVID) and the remaining 990 samples belong to the negative class (people without COVID).

Now, let's assume we build a binary classification model. It correctly classifies 990 out of 990 negative samples, but it only correctly identifies 1 out of 10 positive samples. In short,

True Positives (TP): 1

False Positives (FP): 0

True Negatives (TN): 990

False Negatives (FN): 9

In this case, the Accuracy score would be 991/1000 = 0.991, which might seem impressive at first glance. However, this high Accuracy score is misleading because the model failed to correctly identify the majority of positive cases.

Then, how do we deal with this problem?

## Better Metrics in data imbalance
### Recall

In this scenario, Recall (also known as Sensitivity or True Positive Rate) is a good indicator. Recall measures the model's ability to identify all positive cases correctly. Given the imbalanced nature of the dataset with only 10 positive cases, a low Recall score would highlight the model's deficiency in accurately detecting the positive instances (COVID cases).

$$ \text{Recall} = \frac{\text{True Positives}}{\text{True Positives + False Negatives}} $$

In our example above, the Recall would be 1/(1+9) = 0.1. This metric provides better insight since we are more interested how much our model classifies positive cases correctly.

### Precision

Precision measures the model's ability to avoid false positives. Ideally, we want our model to maximize the portion of true positive cases out of all instances predicted as positive.

$$ \text{Precision} = \frac{\text{True Positives}}{\text{True Positives + False Positives}} $$

Likewise, in our example, the Precision would be 1/(1+0) = 1. Since there is no false positive case, the Precision score is 1.

### F1-score: Harmonic mean of Precision and Recall

Both Recall and Precision are insightful metrics, especially in the presence of data imbalance. But how do we consider both simultaneously? The F1-score combines Precision and Recall by taking their harmonic mean
 (opens in new tab)
. The harmonic mean is a useful metric when an average rate is desired.

$$ F1 = \frac{2 Recall * Precision}{Recall + Precision} $$

It gives equal weight to Precision and Recall, providing a balanced assessment of the model's performance by effectively considering both false positives and false negatives.

### ROC curve

An ROC curve (Receiver Operating Characteristic curve) refers to a graph that shows the performance of a classification model at all classification threshold. Then, what does it mean by classification threshold?

Suppose we have a binary classification model that determines whether a subject is COVID positive or not (negative). This classification model will provide the predicted probability of positive test result every time it's applied to a subject.

Here is a hypothetical data example:

| Subject (input) | Predicted Probability | Ground truth | | :--- | :----: | ---: | | Subject 1 | 0.95 | Positive | | Subject 2 | 0.86 | Negative | | Subject 3 | 0.75 | Negative | | Subject 4 | 0.88 | Positive | | Subject 5 | 0.89 | Negative | | Subject 6 | 0.80 | Negative |

The classification model will assign an estimated label based on a given threshold. If the predicted probability exceeds the threshold, the model will classify the subject as COVID positive.

Drawing an ROC curve requires two metrics:

$$ \text{True Positive Rate (TPR)} = \frac{\text{True Positives}}{\text{True Positives + False Negatives}} $$

$$ \text{False Positive Rate (FPR)} = \frac{\text{False Positives}}{\text{False Positives + True Negatives}} $$

Let's consider two different threshold as below.

Threshold: 0.85

Predicted results 

Positive: Subject 1 (TP), Subject 2 (FP), Subject 4 (TP), Subject 5 (FP)

Negative : Subject 3 (TN), Subject 6 (TN)

True Positive Rate: 2/(2+0) = 1 (2 true positive out of 2 actual positive)

False Positive Rate: 2/(2+2) = 0.5 (2 false positive out of 4 actual negative)

Threshold: 0.70

Predicted results 

Positive: Subject 1 (TP), Subject 2 (FP), Subject 3 (FP), Subject 4 (TP), Subject 5 (FP), Subject 6 (FP)

Negative : None

True Positive Rate: 2/(2+0) = 1 (2 true positive out of 2 actual positive)

False Positive Rate: 4/(4+0) = 1 (4 false positive out of 4 actual negative)

The graph below represents the ROC curve with various threshold settings. Intuitively, it makes sense that both the TPR and FPR increase as the threshold decreases. In other words, if our model classifies everything as true, the number of false positive cases will also increase.

[figure]

The diagonal line in the ROC curve represents the performance of a random classifier. Regardless of the threshold used, the true positive rate (TPR) and false positive rate (FPR) will remain the same. In other words, the random classifier provides no useful discrimination between the classes.

The goal of a good classifier is to achieve performance metrics that are better than random guessing. Therefore, we strive to position our classifier as far away from the diagonal line as possible. By doing so, we can maximize the TPR (capturing more true positives) while minimizing the FPR (limiting false positives).

### Area under the ROC Curve (AUC)

The ROC curve allows us to find the classification threshold that gives the best False Positive Rate (FPR) and True Positive Rate (TPR) trade-off.

We summarize the ROC by computing the Area under the ROC Curve (AUC). For the perfect classifier the AUC is 1, the random classifier has AUC of 0.5. 

[figure]

## Dealing with Imbalanced classes
### Undersampling

We reduce the number of samples in majority class to match the number of samples in minority class.

This can be done in two ways:

Random Sampling: Randomly sample from majority class with or without replacement.

Near Miss: Select data points by using simple heuristics like finding samples from which the average distance to some data points of minority class is smallest. Read more about it here
 (opens in new tab)
.

[figure]

### Oversampling

We fight imbalanced data by generating new samples for minority class.

[figure]

This can be done in two ways:

Random Sampling: Randomly sample from minority class with replacement.

SMOTE: SMOTE is an improved alternative for oversampling. SMOTE works by finding points that are closer in feature space. Drawing a line between these points and generating new data points along this line. Read more about it here
 (opens in new tab)
.

[figure]

### Class weighting

A simple way to address the class imbalance is to provide a weight for each class which places more emphasis on the minority classes.

In sklearn we can provide the class weight as a dictionary or use class_weight = balanced

Then it automatically adjust weights inversely proportional to class frequencies in the input data as:

$N$ is the total number of samples

$N_{k}$ is the number of samples in class K

$K$ is the total number of classes.

$$ W_k = \frac{N}{K * N_K} $$
