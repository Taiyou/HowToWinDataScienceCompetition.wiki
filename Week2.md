
## Exploring 
1. What is anonymized data?
2. What we can do?

In some cases,  companies do not want analyzer to specify the features of data. 
In that case, you can anonymize features. eg. words.
- guessting types
- helpful functions
- df.dtypes
- df.info()
- x.value_counts()
- x.isnull()
Conclusion
1. try to decode the features
2. Guess the feature types

## Visualization overview
 - explore individual features
  1. histograms trying with different size of bins.
  2. take different visualization to prove things
 - feature statistics
  1. df.describe()
  2. x.mean()
  3. x.var()
 - other tools:
  1. x.value_counts()
  2. x.isnull()

 - explore feature relations
  1. scatter plots
  - exploring individual features: pairs, pd.scatter_matrix(pd)
  2. correlation matrices
  - df.corr(), plt.matshow()
  - feature groups, df.mean().plot(style='.')

## Dataset clearning
1. Dataset clearning
- constant features
- Duplicated features
2. other things to check
- duplicated rows
- check if dataset is shuffled

## validation
- stratificaiton (層化)

## Data splitting strategies
- in generated features
- in a way the model will rely on that features
- in some kind of target leak

## splitting data into train and validation
1. random, rowwise
2. timewise
 - moving window
3. by id
 - no users overlap in between train and test users.
4. combined

## validation stage
causes of different scores and optimal parameters
1. too little data
2. too diverse and inconsistent data
we should do extensive validation
1. average scores from different Kfold splits
2. tune model on one split, evaluate score on the other
## submission stage
We can observe that:
- LB score is consistently higher/lower that validation score
- LB score is not correlated with validation score at all
check the causes
0. we may already have quite different scores in Kfold.
1. toot little data in public leaderboard
2. train and test data are from different distributions
There are two solutions by training procedure and interaction with leaderboard (leaderboard probing).
## LB shuffle
- randomness
financial data is highly stochastic.
- little amount of data
eg. TAB FOOD Investments.
- different public/private distributions
## Conclusion 
If you have big dispersion of scores on validation stage,
we should do extensive validation
- average scores from different KFOLD splits
- tune model

If submission's score do not match local validation score, we should
- check if we have too little data in public LD
- check if we overfitted
- check if we chose correct split strategy
- check if train/test have different distributions.