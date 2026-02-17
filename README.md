**What is Feature Selection?**
Feature selection is the process of choosing the most relevant input variables that improve:
“Feature selection improves model accuracy, reduces overfitting,
 speeds up training, and makes models  easier to interpret by removing
 irrelevant and redundant features.”

**why feature selection?**
1.**Improves Model Performance**
    Example:
        Predicting sales using temperature, store_size, and random_id
random_id adds no value and hurts accuracy
2.**Reduces Overfitting**
3.**Faster Training & Prediction**:Fewer features = less computation
4.**Improves Model Interpretability**
    Example:
        Explaining loan rejection using 5 key factors instead of 50 features.
5.**Removes Redundant Information**
    Example:
        total_spent, monthly_spent, yearly_spent → redundancy
6.**Handles the Curse of Dimensionality**
    Feature selection improves distance calculations

**Feature selection techniques:**
1.**Filter method--Correlation based selection**
    using-->chi-square and ANOVA
    Remove highly correlated features (redundancy reduction).
2.**Wrapper method-Recursive Feature Elimination**
    Uses a model to decide which features matter.Best for strong feature-target relationship
3.E**mbedded Method – LASSO (L1 Regularization)**
    Automatically removes unimportant features.Best for high dimensional data
4.**Tree based feature importance**(best for non-linear data)
    Example:Random forest classifier

**Chi-Square and ANOVA(Analysis over the Variance)** are filter-based feature selection techniques
because they use statistical tests independent of machine-learning models.”

Technique                   Used For
Chi-Square (χ²)         Categorical feature vs categorical target
ANOVA (F-test)          Numerical feature vs categorical target

**Chi-square uses KBinsDiscretizer object**, which is used to convert
continuous numerical features into discrete bins (categories).

kbins = KBinsDiscretizer(n_bins=5, encode='ordinal', strategy='uniform')
encode='ordinal'-->Encodes bins as integer labels and Output is numeric (required for Chi-Square)

**Why This Is Used with Chi-Square?**
Chi-Square requires categorical, non-negative values
Continuous features must be discretized
KBinsDiscretizer makes numeric features suitable

