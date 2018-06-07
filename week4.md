# hyper parameter) tuning
- Tree-based models
- Neurla nets
- linear models
- but not factorization machine
### How do we tune hyperparameters
1. Select the most influential paramaters
- there are tons of parameters and we cant tune all of them
- XGboost
2. Understand, how exactly they influence the training
3. Tune them!
- manually 
- automatically, hyperopt
### Hypeparameter optimization software
- hyperopt
- scikit-optimize
- spearmnint
- Gyopt
1. you have to select search range
### color-coding
1. underfitting, bad
2. good fit and generalization, good
3. overfitting, bad

### Color-coding legend
- increasing it impedes fitting
- increase it to reduce overfitting
- decrease to allow model fit easier
- Increasing it leads to a better fit on train set
- increase it, if model underfits,

## Hyperparameter tuning II
- tree-based models
- GBDT, XGboost, LightGBM, CeratBoost
- RandomForest, Extratress, scikit-learn
- others

### GBDT
XGBoost: max_depth (from 7), subsample, min_child_weight, lambda, alpha, eta, num_round, seed
LightGBM: max_depth/num_leaves (from 7), bagging_fraction
colsample_bytree, colsample_bylevel, min_data_in_leaf, lambda_l1, lambdal2, learning_rate, num_iterations, seed
- caution: too high or small learning_rate might have a problem.

### RandomForest/ExtraTrees
- XGBoost and RandomForest create leaves
- N_estimators, the higher the better
- max_depth
- min_sample_leaf
Others:
- criterionate
- n_jobs

## Hyperparameter tuning
### Neural networks
- kera,s lasagne
- TensorFlow
- PyTorch
1. number of neurons per layer (64 units
2. number of layers (1 or 2 layers
3. optimizers
- SGD + momentum
- Adam/Adadelta/Adagrad/, adaptive size
 - In practice lead to more overfittting
- Batch Size
 - huge batch size causes overfitting (32 or 64 would be good to start)
- learning_rate
 - not too high too low
- there is correlation between Batch size and learning rate
- Regularization
 - L2/L2 for weights
 - dropout/Dropconnect
 - static dropconnect
### Static dropconnect
- they drop out connections between input layer and hidden layer after learning phases
### Linear models
- Scikit-learn
- SVC/SVR
 - sklearn wraps liblinear and libSVM
 - compile yourself for multicore support
- LogisticRegression/LinearRegression regularizers
- SGDClassicier/SGDRegressor
- Vowpal Wabbit
- FTRL
- Regularization parameter
 1. start with very small value and increase it
 2. SVC starts to work slower as C increases
- Regularization type
- L1/L2/L1+L2 -- try each
### tips 
- don'ts spend too much time tuning hyperparameters
- be patient
- average everything
 1. over random seed
 2. or over small deviations from optimal parameters.

### Additional materials
- [Tuning the hyper-parameters of an estimator (sklearn)](http://scikit-learn.org/stable/modules/grid_search.html)
- [Optimizing hyperparams with hyperopt](http://fastml.com/optimizing-hyperparams-with-hyperopt/)
- [Complete Guide to Parameter Tuning in Gradient Boosting (GBM) in Python](https://www.analyticsvidhya.com/blog/2016/02/complete-guide-parameter-tuning-gradient-boosting-gbm-python/)

# Tip and tricks
## Practical guid
### Before you enter a competition
Define your goals. what you can get out of your participation?
1. to learn more about an interesting problem
2. to get acquainted with new software tools
3. to hunt for a medal
set a motivation to drive you to keep doing.
### After you enter ac competition: working with ideas
1. organize ideas in some structure
2. select the most important and promising ideas
3. try to understand the reasons why something does/doesnt work
### After you enter a competition: everything is a hyperparameter
sort all parameters by these principles:
1. importance
2. feasibility
3. understanding
Note: changing one parameter can affect the whole pipeline.
### Data loading
- Dobasic preprocessing and convert csv/txt files into hdf5/npy for much faster loading
- do not forget that by default data is stored in 64-bit arrays, most of the times you can safely downcast it to 32-bits
- large datasets can be processed in chunks.
### Performance evaluation
- extensive validation is not always needed
- start with fastest models- LightGBM, to start with.
### Fast and dirty always better
1. dont pay too much attention to code quality
2. keep things simple: save only important things
3. if you feel uncomfortable with given computational resources-rent a large server
### Initial Pipeline
1. Start with simple solution
2. Debug full pipeline
- from reading data to writing submission file
3. from simple to complex
- the lecturer prefer to start with Random Forest rather than Gradient Boosted Decision Trees.
### Best Practices from Software development
1. Use good variable names
2. keep your research reproducible
3. reuse code
### Read papers
1. This canget you ideas about ML-related things
- for example, how to optimize AUC
- way to get familiar with problem domain
 - especially useful for feature generation
### One more example pipeline
- read forums and examine kernels first
- start with EDA and a baseline
1. to make sure the data is loaded correctly
- to check if validation is stable
2. I add features in bulks
3. Hyperparameter optimization
4. very important to have reproducible results
5. long execution history leads to mistakes
6. you notebooks can become a total mess
7. one notebook per submission
8. before creating a submission restart the kernel
9. when validating, set it at the top of the notebook
10. to restrain models on the whole dataset and get predictions for test set just change
11. I use macros for a frequent code
12. I use a libarary with frequent operations implmented
- out-of-fold predictions
- aevraging
- I can specify a classifier by it's name.
## Competition pipeline 1
- understanding the problem
- exploratory analysis
- define cv strategy
- feature engineering
- modeling
- ensembling

### Understand boradly the problem
- type of problem, categorical or numerical
- How BIG the data, how much I need?
- Hardware needed (CPUs, GPUs, RAM, disk space)
- software needed
- What is the metric being tested on?
### do some EDA
- plot histograms of variables. check that feature looks similar between train and test.
- plot features versus the target variable and vs time.
- consider univariabate predictability metrics
- binning numerical features and correlation matrices
### Decide a cross validation strategy
- this step is critical. its success is a good indication for what is going to happen in the competition.
- people have one by just selecting the right way to validate
- is time important? split by time. Time-based validation
- different enttiies than the train. stratified validation.
- is it completely random. random validation (random K-fold)
- combination of all the above
- use test leader board to test.
### feature engineering
- depends on the dataset
- can be automated

### Modeling
- the type of proble define the feature engineering.
1. image classification' CNN
2. sound classification
3. text classification:
4. time series:
5. categorical features:
6. numerical features:
7. interactions:
8. recommenders:
### Ensembling
- all this time, predictions on internal validation and test are saved.
- differnt ways to combine from averaging to multilayer stacking
- small data requires simpler ensemble techniques
- helps to average a few low-correlated predictions with good scores.
- bigger data can utilize stacking
- stacking process repeates the modelling process
### Tips on collaboration
- it makes it more fun.
- you learn more
- you score better
- you gain in at least 2 ways.
1. first you can cover more ground.
2. every person seizes the problem from different angles leading to more thorough solutions.
- start collaborating after getting some experience (2-3 competitions) to understand the dynamics.
- start with people around your rank.
- look for people that are likely to do different things well or that specialize
### selection final submission
- normally select the best submission locally and best on leader board
- it is good monitor correlations. if correlations are too high and submissions exist with high scores but significantly lower correlation, they could be considered too.

### Final tips
- in these challenges you never. you may not win prize money, but you always gain interms of knowledge, experience, meeting/collaborating with talented people in the field, boost your CV.
- coffee is kind of a must when you do this.
- see it like a game... you have some tools, weapons. you can get a score and you try to beat the bad guys score.
- take abreak often to rest your mind, do some physical exercise as it is unhealthy sitting on chair many hours.
- the kaggle community may be the most kind, helpful community I have ever experienced in any social context.
- after the competition look for poeple sharing approaches.
- create a notebook with useful methods update it.

## Competition pipeline 2

# Advanced features I
# Advanced features II
# Ensembling