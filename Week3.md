# Metrics Optimization
Metrics is to measure the quality of algorithms.

- why there are so many
 - difference metrics for different problems
- why should be care about them in competitions
 - It is how the competitors are ranked!
Contents
1. loss versus metric
2. Review the most important metrics
- for classification and regression tasks
- discuss baseline solutions for their optimization
3. Optimization techniques for the metrics

### Motivation
Chosen metric determines optimal decision boundary.
### Take-away point
If your model is scored with some metric, you get best results by optimizatin
exactly that metric.
### Motivation2
explore metric based on data exploratory

# Regression metrics review 1
1. Regression
 - MSE, RMSE, R-squared
 - MASE,
 - MSPE, MAPE
2. Classification
## MSE: Mean Square Error
<a href="http://www.codecogs.com/eqnedit.php?latex=MSE&space;=&space;\frac{1}{N}&space;\sum_{i=1}^N&space;(y_i&space;-&space;\hat{y_i}))^2" target="_blank"><img src="http://latex.codecogs.com/gif.latex?MSE&space;=&space;\frac{1}{N}&space;\sum_{i=1}^N&space;(y_i&space;-&space;\hat{y_i}))^2" title="MSE = \frac{1}{N} \sum_{i=1}^N (y_i - \hat{y_i}))^2" /></a>
- Best Constant: target mean
## RMSE, root mean square error
<a href="http://www.codecogs.com/eqnedit.php?latex=RMSE&space;=&space;\sqrt{\frac{1}{N}&space;\sum_{i=1}^{N}&space;(y_i&space;-&space;\hat{y_i}})^2&space;=&space;\sqrt{MSE}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?RMSE&space;=&space;\sqrt{\frac{1}{N}&space;\sum_{i=1}^{N}&space;(y_i&space;-&space;\hat{y_i}})^2&space;=&space;\sqrt{MSE}" title="RMSE = \sqrt{\frac{1}{N} \sum_{i=1}^{N} (y_i - \hat{y_i}})^2 = \sqrt{MSE}" /></a>
## MAE: Mean Absolute Error
<a href="http://www.codecogs.com/eqnedit.php?latex=MAE&space;=&space;\frac{1}{N}&space;\sum_{i=1}^N&space;|y_i&space;-&space;\hat{y_i}|" target="_blank"><img src="http://latex.codecogs.com/gif.latex?MAE&space;=&space;\frac{1}{N}&space;\sum_{i=1}^N&space;|y_i&space;-&space;\hat{y_i}|" title="MAE = \frac{1}{N} \sum_{i=1}^N |y_i - \hat{y_i}|" /></a>
- Best Constant: target median

### MAE vs. MSE
- Do you have outliers in the data?
 - Use MAE
- Are you sure they are outliers?
 - Use MAE
- or they are just unexpected values we should still care about?
 - Use MSE

### Conclusion
- MSE, RMSE, R-squared
 1. They are the same from optimation perspective
- MAE
 2. robust to outliers

# Regression metrics review 2
## MSPE: Constant
- best constant, weighted target mean
<a href="http://www.codecogs.com/eqnedit.php?latex=MSPE&space;=&space;\frac{100&space;\%}{N}&space;\sum_{i=1}^{N}&space;(\frac{y_i&space;-&space;\alpha}{y_i})^2" target="_blank"><img src="http://latex.codecogs.com/gif.latex?MSPE&space;=&space;\frac{100&space;\%}{N}&space;\sum_{i=1}^{N}&space;(\frac{y_i&space;-&space;\alpha}{y_i})^2" title="MSPE = \frac{100 \%}{N} \sum_{i=1}^{N} (\frac{y_i - \alpha}{y_i})^2" /></a>

## MSPE: constant
- best constant, weighted target median
<a href="http://www.codecogs.com/eqnedit.php?latex=MSPE&space;=&space;\frac{100&space;\%}{N}&space;\sum_{i=1}^{N}&space;|\frac{y_i&space;-&space;\alpha}{y_i}|" target="_blank"><img src="http://latex.codecogs.com/gif.latex?MSPE&space;=&space;\frac{100&space;\%}{N}&space;\sum_{i=1}^{N}&space;|\frac{y_i&space;-&space;\alpha}{y_i}|" title="MSPE = \frac{100 \%}{N} \sum_{i=1}^{N} |\frac{y_i - \alpha}{y_i}|" /></a>

## RMSELE: root mean square logarithmic error
<a href="http://www.codecogs.com/eqnedit.php?latex=RMSLE&space;=&space;\sqrt{&space;\frac{1}{N}&space;\sum_{i=1}^N&space;(log(y_i&space;&plus;&space;1)&space;-&space;log(\alpha&space;&plus;&space;1))^2&space;}" target="_blank"><img src="http://latex.codecogs.com/gif.latex?RMSLE&space;=&space;\sqrt{&space;\frac{1}{N}&space;\sum_{i=1}^N&space;(log(y_i&space;&plus;&space;1)&space;-&space;log(\alpha&space;&plus;&space;1))^2&space;}" title="RMSLE = \sqrt{ \frac{1}{N} \sum_{i=1}^N (log(y_i + 1) - log(\alpha + 1))^2 }" /></a>
- Best constant, in log space is a mean target value
- We need to exponentiate it to get an answer.

## Conclusion
- RMSPE, weighted version of MSE
- MAPE, weighted version of MAE
- MSLE, MSE in log space

# Classification metrics
- Accuracy
- Logarithmic loss
- Area under ROC curve
- (Quadratic weighted) Kappa

## Accuracy score
- How frequently our class prediction is correct
- Best constant, predict the mot frequent class.

## Logarithmic loss
- Binary
<a href="http://www.codecogs.com/eqnedit.php?latex=LogLoss&space;=&space;-&space;\frac{1}{N}&space;\sum_{i=1}^N&space;y_i&space;log(\hat{y_i}&space;&plus;&space;(1-y_i)log(1-y_i)&space;)" target="_blank"><img src="http://latex.codecogs.com/gif.latex?LogLoss&space;=&space;-&space;\frac{1}{N}&space;\sum_{i=1}^N&space;y_i&space;log(\hat{y_i}&space;&plus;&space;(1-y_i)log(1-y_i)&space;)" title="LogLoss = - \frac{1}{N} \sum_{i=1}^N y_i log(\hat{y_i} + (1-y_i)log(1-y_i) )" /></a>

## Area under curve
- only for binary tasks
- Depends only on order 

## Cohen's Kappa motivation
## Weighted error

# General approaches for metrics optimization
## Loss and metric
- Target metric is what we want to optimize
- Optimization loss is what model optimize
## Approaches for taget metric optimization
- just run the right model!
 - MSE, Logloss
- Preprocess train and optimize another metric
 - MSPE, MAPE, RMSLE, ...
- Optimize another metric, postprocess predictions
 - accuracy, Kappa
- Write custom loss function
 - any, if you can

## Early stopping
 - Optimize metric M1, monitor metric M2

# Regression metrics optimization
## How do you optimize MESE?
- tree-based, XGBoost, LightGBM
- linear model, Vowpal Wabbit
- Neural nets,

## How do you MSPE and MAPE?
- Use weights for samples
- And use MSE
- not every library accepts sample weights
 1. XGBoost, LightGBMaccept
 2. Neural nets
- Resample the trainset
 1. df.sample(weights=sample_weights)
 2. and use any model that optimizes MSE
 3. Usually need t resample many time and average
## Classificaiton metrics optimization 1
- logloss
- accuracy
- AUC
### How do we optimize Logloss
- tree-based
1. XGBoost, LightGBM
- Linear models
1. sklearn.<>Regression
2. sklearn.SGDRegressor
3. Vowpal Wabbit
- Neural nets
1. PyTorch
2. Keras
3. TF
### Probability calibration
- Platt scaling
1. Just fit logistic regression to your prediction
- Isotonic regression
1. Just fit isotonic regression to your predictions
- Stacking
1. just fit XGboost or neural net to your predictions
### Accuracy
- threshold 0.5 might not be optomal

### AUC
- pairwise loss
- XGBoost, LightGBM
- Neural nets
## Quadratic weighted kappa
- optimize MSE and find right thresholds
- custom smooth loss for GBDT or neural nets
1. optimize MSE
2. find right thresholds

## Additional Reading Materials
### Classification
- [Evaluation Metrics for Classification Problems: Quick Examples + References](http://queirozf.com/entries/evaluation-metrics-for-classification-quick-examples-references)
- [Decision Trees: “Gini” vs. “Entropy” criteria](https://www.garysieling.com/blog/sklearn-gini-vs-entropy-criteria)
- [Understanding ROC curves
](http://www.navan.name/roc/)
### Ranking
- [Learning to Rank using Gradient Descent](https://icml.cc/2015/wp-content/uploads/2015/06/icml_ranking.pdf)
- [From RankNet to LambdaRank to
LambdaMART: An Overview](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/MSR-TR-2010-82.pdf)
- [Learning to Rank Overview](https://wellecks.wordpress.com/2015/01/15/learning-to-rank-overview/)
### Clustering
- [A comparison of Extrinsic Clustering Evaluation
Metrics based on Formal Constraints](http://nlp.uned.es/docs/amigo2007a.pdf)

# Mean Encoding
Mean encoding
- construct encoding
- correctly validate them
- extend them

## ways to use target variable
- likelihood = mean(target)
- weight of evidence = ln(goods/bads)*100
- count=goods=sum(target)
- diff=goods-bads

## regularization
1. CV loop inside training data
2. smoothing
3. adding random Noise
4. sortind and calculating expanding mean

### CV loop
- robust and intuitive
- usually decent results with 4-5 folds across different datasets
- need to be careful with extreme situations like LOO (leave-one-out)

### smoothoing
- alpha controls the amount of regurization
- only works together with some other regularization method.

### Noise
- Noise degrades the quality of encoding
- how much noise should we ad?
- usully used together with LOO
1. disadvantage: very unstable

### expanding mean
- Least amount of leakage
- no hyper parameters
- irregular encoding quality
- built - in in CatBoost

### Conclusion
- CV loop or expanding mean for practical tasks.

### Generalizations and extensions
- usiing target variable in different tasks. Regression, multiclass
- Domains with many-to-many relations
- Timeseries
- Encoding intercations and numerical features.

### Regression and multiclass
- more statistics for regression tasks. Percentiles, std, distribution bins.
- Introducint new information for one vs all classifiers in multi class tasks

### Many-toMany relations
- cross product of entities
- statistics from vectors

### Time series
- Time structure allows us to make a lot of complicated features.
- rolling statistics of target variable

### Interactions and numerical features
- analyzing fitted model
- binning numeric and selecting interactions

### correct validation reminder
- local experiments
1. estimate encoding on X_tr
2. map them to X_tr and X_val
3. Regularize on X_tr
4. Validate model on X_tr/X_val split
- submission
1. Estimate encodings on whole train data
2. Map them to Train and Test
3. Regularize on Train
4. fit to Train

#### Main advantages
- Compact transformation of categorical variables
- Powerful basis for feature engineering
#### Disadvantages:
- need careful validation, there a lot of ways to overfit
- Significant improvements only on specific datasets

## Quiz
1. What can be an indicator of usefulness of mean encodings?
### Answers
Categorical variables with lots of levels.
2. What is the purpose of regularization in case of mean encodings? Select all that apply.
What is the purpose of regularization in case of mean encodings? Select all that apply.
- Regularization allows to make feature space more sparse.
3. What is the correct way of validation when doing mean encodings?
- Fix cross-validation split, use that split to calculate mean encodings with CV-loop regularization, use the same split to validate the model. not correct
4. Suppose we have a data frame 'df' with categorical variable 'item_id' and target variable 'target'.
We create 2 different mean encodings:
- via df['item_id_encoded1'] = df.groupby('item_id')['target'].transform('mean')
- via OneHotEncoding item_id, fitting Linear Regression on one hot-encoded version of item_id and then calculating 'item_id_encoded2' as a prediction from this linear regression on the same data.

