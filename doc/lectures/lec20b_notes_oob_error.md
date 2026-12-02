# OOB

**Out-of-bag error**/**Out-of-bag estimate** is a method of determining the prediction error that allows the trees to be fit and validated whilst being trained. It's called out-of-bag because you use the points that were *not* included in an aggregated bootstrap training set (the "bag"). Out-of-bag is usually abbreviated as OOB.

![Example of Out-of-bag data](img/bagging_oob_md_img1.png)

## Uses of OOB

- Measuring the generalizability of a model
- Replacing the need for a separate measurement of performance for a validation set

## Steps

<ol>
	<li>For a given dataset, create multiple bootstrapped versions of the data.</li>

	<li>Fit a decision tree on each of the boostrapped data versions. This would lead to having $B$ trees that did not see point ${X_i, y_i}$</li>

	<li>Compute the point-wise prediction for point ${X_i, y_i}$ from the $B$ trees
	  	<ul> 
	  		<li>For classification:
	    	$$\hat{y}_{i,pw} = \text{majority}(\hat{y}_i)$$</li>

		  <li>For regression:
		    $$\hat{y}_{i,pw} = \frac{1}{B} \sum_{j \in B} \hat{y}_{i,j} $$</li>
		</ul>
	</li>
	
	<li>Given the prediction, compute the point-wise out-of-bag error
		<ul> 
		  <li>For classification;
		    $$ e_i = \mathbb{I} ( \hat{y}_{i,pw} \neq y_i )$$</li>
		
		  <li>For regression;
		    $$ e_i = {( y_i - \hat{y}_{i,pw} )}^2 $$</li>
		</ul>
	</li>

	<li>Average the point-wise out-of-bag error over the full training set

  		<ul> 
		  <li>For classification;
    			$$ \text{Error}_{OOB} = \frac{1}{N} \sum_i^N e_i = \frac{1}{N} ( \hat{y}_{i,pw} \neq y_i )   $$</li>

		  <li>For regression;
		    $$ \text{Error}_{OOB} = \frac{1}{N} \sum_i^N e_i = \frac{1}{N} {( \hat{y}_i - \hat{y}_{i, pw} )}^2   $$</li>
		</ul>
	</li>
</ol>

    
![Steps for OOB error computation - Create bootstrapped version of original. Fit decision trees on one bootstrap. Keep track of data points from original train data that is not seen by the model](img/bagging_oob_md_img2.png)

![Steps for OOB error computation - Find all models that have not seen a datapoint during training and get the predictions from those model for that point to compute OOB. Repeat for all datapoints in original training data](img/bagging_oob_md_img3.png)



### Why use OOB error?

- While using the cross-validation technique, every validation set has already been seen or used in training by a few decision trees. This results in a leakage of data, and therefore more variance. OOB Error prevents leakage and gives a better model with low variance.

- Computation cost for OOB error is lower as compared to cross-validation for bagging.

![Depth of tree vs validation error plot. Green line shows OOB error for bagging while blue line shows test error for the bagging model](img/bagging_oob_md_img4.png)



## Bagging drawbacks

One of the major drawbacks of bagging (and other **ensemble methods** that we will study) is that the averaged model is not easily interpretable.


#### Improving Bagging

- In practice, the ensembles of trees in Bagging tend to be **highly correlated.**
- Suppose we have an **extremely strong predictor**, $x_j$, in the training set amongst **moderate predictors**. Then the greedy learning algorithm ensures that most of the models in the ensemble will choose to split on $x_j$ in early iterations.
- However, we assumed that each tree in the ensemble is **independently and identically distributed**, with the expected output of the averaged model the same as the expected output of any one of the trees.

**[CF: I'm not sure what the implication of that last bullet point is.] 
[VR: Pavlos this is for the slides, please could you help with it]**