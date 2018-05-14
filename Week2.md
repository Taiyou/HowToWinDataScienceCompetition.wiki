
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

