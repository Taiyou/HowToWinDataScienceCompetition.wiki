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
# Advanced features I
# Advanced features II
# Ensembling