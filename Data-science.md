# Filling in missing data

It's commmon for real world data sets to be missing data. A wide variety of approaches for filling in these missing data are avaliable. Filling in missing data is important for models to learn from incomplete data sets


## Interpolation
- sklearn.imputeSimpleImputer can be used for imputation
- The goal is to figure out which method is best  measure of the central tendency of data
- Plots like box plots and distribution plots are useful for deciding which technique to use
- If there are a lot of outliers - the mean may be less useful (it's more sensitive to outliers, so filling data with the mean could further skew the data)
- Median a good option if the data is skewwed
- Mode, also a good option for filling data when the set is skewed. Can be used with numerical and categorial data
### Mean

### Median
### Mode
### Constant

## Matrix Factorization
### SVD

## Statistical models

