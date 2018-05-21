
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

## Data leakages
### Leaks in time series
- split should be done on time.
- Even when split by time, features may contain information about future.

## Unexpected information
- Meta data
- Information in IDs
- Row order

## Leaderboard probing
- types of LB probing
- categories tightly connected with 'id' are vulnerable to LB probing
 - company of use rin RedHat competition
 - Year, Month, Week in WestNile Competition

## Leaderboard probing
<img src="http://latex.codecogs.com/gif.latex?-L*N&space;=&space;\sum_{i=1}^N&space;(y_i&space;\ln&space;C&space;&plus;&space;(1-y_i)\ln(1-C)))&space;\\&space;-L*N&space;=&space;N_1&space;\ln&space;C&space;&plus;&space;(N-N_1)&space;\ln(1-C))&space;\\&space;\frac{N_1}{N}&space;=&space;\frac{-L-\ln(1-C))}{\ln&space;C&space;-&space;\ln(1-C))}" /> 

### Peculiar examples
- Predict whether the content in an HTML file is sponsored or not
- Data leak in archive dates. But is it all?
 - Data Collection
 - Date proxies

### Expedia
- Predict hotel group a user is going to book
- Data leak in distance feature
- Reverse engineering true coordinates

### Flavours of physics
- Machine learning problem for something that has never been observed
- Signal event were simulated
- Special statistical tests in order to punish the model that exploit simulation flaws
- However, one could by-pass the tests, fully exploit simulation flaws and get a perfect score on the leaderboard.

### Pairwise tasks
- Data leakage in item frequencies
- Similarities from connectivity matrix

### Endcard

## Expedia Kaggle Competition
### Data leakage
- destination_distance - user_city pair is a leak to true hotel location.
A lot of matches between train and tests.
- How to improve on that?
- Features based on counts on corteges of such nature
- try to find the true coordinates.

### It was very important to get good approximation of destination_distance.
- spherical distance.

## EDA examples
1. Numerical competition EDA
### Problem setting
- Perfectly balanced binary classification
- Anonymized 21 features
- Data changes every week
### Data leakage 
- Allegedly time series ()
- Target variable depends on changes between each point (think of returns)
- Approximate reconstruction of true order via nearest neighbourhood analysis
- Top 10 via logistic regression on 21 original features + 21 features from nearest neighbor
### Hardcore EDA
1. every week data points change
2. most of the rules were migrated.
## Data leakages
### Basic data leaks
- How bad it is?
- Whats the public opinion about it?
- To exploit or not to exploit
1. In a real world, no. but in competitions exploit them!
### Leaks in time series
1. split should be done on time
- In real life we don't have information from future
- In competitions first thing to look: train/public/private
2. Even when split by time, features may contain information about future.
- User history in CTR tasks
- Weather
### Unexpected information
- Meta data
- Information in IDs
- Row order
### Leaderboard probing and examples of rare data leaks
- Types of LB probing
- Categories tightly connected with 'id' are vulnerable to LB probing
 - company of user in RedHat competition
 - Year, Month, Week in WestNile Competition
### Truly Native
- Predict whether the content in an HTML file is sponsored or not
- Data leak in archive dates. But is it all?
 - Data collection
### Expedia
 - Predict hotel group a user is going to book
 - Data leak in distance feature
 - Reverse engineering true coordinates
### Flavours of physics
 - Machine learning problem for something that has be never been observed
 - Signal events were simulated
### Pairwise tasks
- Data leakage in item frequencies
- Similarities from connectivity matrix
## Quiz, Data leakages
### Q1. Suppose that you have a credit scoring task, where you have to create a ML model that approximates expert evaluation of an individual's creditworthiness. Which of the following can potentially be a data leakage? Select all that apply.
1. Among the features you have a company_id, an identifier of a company where this person works. It turns out that this feature is very important and adding it to the model significantly improves your score.
2. An ID of a data point (row) in the train set correlates with target variable.
3. First half of the data points in the train set has a score of 0, while the second half has scores > 0.
### Answer
2 and 3.
### Q2. What is the most foolproof way to set up a time series competition?
1. Split train, public and private parts of data by time. Remove time variable from test set, keep the features.
2. Make a time based split for train/test and a random split for public/private.
3. Split train, public and private parts of data by time. Remove all features except IDs (e.g. timestamp) from test set so that participants will generate all the features based on past and join them themselves.
### Answer
### Q3. Suppose that you have a binary classification task being evaluated by logloss metric. You know that there are 10000 rows in public chunk of test set and that constant 0.3 prediction gives the public score of 1.01. Mean of target variable in train is 0.44. What is the mean of target variable in public part of test data (up to 4 decimal places)?
### Answer:

### Q4. Suppose that you are solving image classification task.
### Answer: check the id of picture
3