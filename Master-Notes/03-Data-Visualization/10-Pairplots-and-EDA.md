# 10 — Pair Plots and Exploratory Data Analysis (EDA)

## 1. What is EDA?

**Exploratory Data Analysis (EDA)** is the process of inspecting and visualizing data to understand its structure, quality, distributions and relationships.

EDA helps answer:
- What variables are present?
- Which values are missing?
- Are there duplicates or unusual observations?
- How are numerical variables distributed?
- How are variables related?
- Are there patterns across categories?

EDA is not a single plot. It is a structured investigation.

## 2. Start with structure and quality

```python
import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# Sample student dataset (random but repeatable)
rng = np.random.default_rng(42)
n = 60
df = pd.DataFrame({
    "Age": rng.integers(18, 24, n),
    "Department": rng.choice(["CSE", "ECE", "ME"], n),
    "StudyHours": rng.uniform(1, 8, n).round(1),
    "Attendance": rng.integers(60, 100, n).astype(float),
})
df["Marks"] = (30 + 7 * df["StudyHours"] + 0.2 * df["Attendance"] + rng.normal(0, 6, n)).clip(0, 100).round(0)
df.loc[[3, 17, 42], "Attendance"] = np.nan      # a few missing values on purpose
df.to_csv("data.csv", index=False)

# --- Step 1: first look at any new dataset ---
df = pd.read_csv("data.csv")
print(df.head())
print(df.shape)
df.info()
print(df.describe())
print(df.isna().sum())
print(df.duplicated().sum())
```

**Output:**

```text
   Age Department  StudyHours  Attendance  Marks
0   18         ME         5.7        65.0   89.0
1   22         ME         4.3        83.0   78.0
2   21        ECE         5.0        63.0   77.0
3   20         ME         6.4         NaN   86.0
4   20        ECE         5.4        85.0   75.0
(60, 5)
<class 'pandas.DataFrame'>
RangeIndex: 60 entries, 0 to 59
Data columns (total 5 columns):
 #   Column      Non-Null Count  Dtype  
---  ------      --------------  -----  
 0   Age         60 non-null     int64  
 1   Department  60 non-null     str    
 2   StudyHours  60 non-null     float64
 3   Attendance  57 non-null     float64
 4   Marks       60 non-null     float64
dtypes: float64(3), int64(1), str(1)
memory usage: 2.5 KB
             Age  StudyHours  Attendance       Marks
count  60.000000   60.000000   57.000000   60.000000
mean   20.666667    4.345000   77.614035   76.016667
std     1.663839    1.854123   10.975223   12.551577
min    18.000000    1.200000   60.000000   50.000000
25%    19.750000    2.900000   67.000000   66.750000
50%    21.000000    4.200000   78.000000   77.000000
75%    22.000000    5.900000   84.000000   87.000000
max    23.000000    7.800000   99.000000  100.000000
Age           0
Department    0
StudyHours    0
Attendance    3
Marks         0
dtype: int64
0
```

This reveals the size, dtypes, missing values, duplicates and summary statistics.

## 3. Univariate analysis

Univariate analysis studies one variable at a time.

For a numerical variable:
```python
sns.histplot(data=df, x="Age", kde=True)
plt.show()

sns.boxplot(data=df, x="Age")
plt.show()
```

![Output](./outputs/ch10-ex01.png)

![Output](./outputs/ch10-ex02.png)

For a categorical variable:
```python
sns.countplot(data=df, x="Department")
plt.xticks(rotation=45)
plt.show()
```

**Output:**

```text
([0, 1, 2], [Text(0, 0, 'ME'), Text(1, 0, 'ECE'), Text(2, 0, 'CSE')])
```

![Output](./outputs/ch10-ex03.png)

## 4. Bivariate analysis

Bivariate analysis examines two variables:
- numerical + numerical: scatter plot,
- categorical + numerical: box plot or violin plot,
- categorical + categorical: count plot or crosstab heatmap.

```python
sns.scatterplot(data=df, x="StudyHours", y="Marks")
plt.show()

sns.boxplot(data=df, x="Department", y="Marks")
plt.show()
```

![Output](./outputs/ch10-ex04.png)

![Output](./outputs/ch10-ex05.png)

## 5. Pair plot

A pair plot creates pairwise plots for several numerical columns. The diagonal usually shows each variable's distribution; off-diagonal cells show relationships between pairs.

```python
sns.pairplot(
    df,
    vars=["StudyHours", "Attendance", "Marks"],
    hue="Department"
)
plt.show()
```

![Output](./outputs/ch10-ex06.png)

- `vars`: choose numerical columns to compare.
- `hue`: color observations by a category.
- Pair plots can become expensive and cluttered when many columns or rows are included.

## 6. When pair plots are useful

They are useful for a first overview of a small number of numerical variables. Look for:
- positive or negative relationships,
- nonlinear patterns,
- clusters,
- unusual observations,
- different distributions across categories.

A pair plot is exploratory, not a substitute for detailed statistical analysis.

## 7. Missingness analysis

```python
missing_percent = df.isna().mean().mul(100).sort_values(ascending=False)
print(missing_percent)
```

**Output:**

```text
Attendance    5.0
Age           0.0
Department    0.0
StudyHours    0.0
Marks         0.0
dtype: float64
```

This calculates the percentage of missing values per column. A bar plot can make it easier to compare columns with high missingness.

## 8. EDA workflow

1. Understand the question and data source.
2. Inspect shape, columns and dtypes.
3. Check missing values and duplicates.
4. Study numerical distributions.
5. Study category frequencies.
6. Explore important relationships.
7. Investigate outliers and data-quality issues.
8. Record findings and assumptions.
9. Plan cleaning and feature engineering.

## 9. Avoid EDA traps

- Looking for patterns until you find a random coincidence.
- Treating an outlier as an error without checking.
- Using the target in a way that leaks information into preprocessing.
- Ignoring data collection context.
- Assuming a plot proves a causal relationship.
- Generating pair plots for dozens of columns without a focused question.
