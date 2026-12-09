# 06 — Handling Missing Values in Pandas

## 1. What is a missing value?

A missing value means that a field has no recorded value. It may occur because a person skipped a question, a sensor failed, a value was not collected or two datasets did not match during a join.

Pandas commonly represents missing data with `NaN`, `None` or `pd.NA`, depending on the dtype.

## 2. Create a DataFrame with missing values

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "Name": ["Asha", "Ravi", "Maya", "John"],
    "Age": [19, np.nan, 20, np.nan],
    "Marks": [85, 72, np.nan, 90]
})
```

## 3. Detect missing values

```python
df.isna()
df.isnull()          # alias of isna()
df.isna().sum()      # missing count per column
df.isna().sum().sum()  # total missing cells
```

**Output:**

```text
    Name    Age  Marks
0  False  False  False
1  False   True  False
2  False  False   True
3  False   True  False
    Name    Age  Marks
0  False  False  False
1  False   True  False
2  False  False   True
3  False   True  False
Name     0
Age      2
Marks    1
dtype: int64
np.int64(3)
```

To find rows with at least one missing value:

```python
df[df.isna().any(axis=1)]
```

**Output:**

```text
   Name   Age  Marks
1  Ravi   NaN   72.0
2  Maya  20.0    NaN
3  John   NaN   90.0
```

To find complete rows:

```python
df[df.notna().all(axis=1)]
```

**Output:**

```text
   Name   Age  Marks
0  Asha  19.0   85.0
```

## 4. Remove missing values with dropna

```python
df.dropna()
```

**Output:**

```text
   Name   Age  Marks
0  Asha  19.0   85.0
```

By default, rows containing at least one missing value are removed.

Useful options:
- `axis=0`: drop rows (default).
- `axis=1`: drop columns.
- `how="any"`: drop if any selected value is missing.
- `how="all"`: drop only if all selected values are missing.
- `subset=[...]`: check only specified columns.
- `thresh=n`: keep rows/columns with at least n non-missing values.

Example:

```python
df.dropna(subset=["Marks"])
```

**Output:**

```text
   Name   Age  Marks
0  Asha  19.0   85.0
1  Ravi   NaN   72.0
3  John   NaN   90.0
```

This removes rows only when Marks is missing.

## 5. Fill missing values with fillna

A simple constant fill:

```python
df["Age"].fillna(0)               # fill with a constant
```

**Output:**

```text
0    19.0
1     0.0
2    20.0
3     0.0
Name: Age, dtype: float64
```

But zero may be an incorrect age. Choose a fill value based on what the column means.

## 6. Mean, median and mode imputation

For a numerical column:

```python
df["Marks"].fillna(df["Marks"].median())   # fill with the median
```

**Output:**

```text
0    85.0
1    72.0
2    85.0
3    90.0
Name: Marks, dtype: float64
```

- **Mean:** useful for roughly symmetric numeric data without strong outliers.
- **Median:** often more robust when data is skewed or contains outliers.
- **Mode:** most frequent value; can be useful for categorical columns.

```python
dept = pd.DataFrame({"Department": ["CSE", "ECE", None, "CSE"]})
most_common = dept["Department"].mode()[0]
dept["Department"].fillna(most_common)       # categorical: fill with the mode
```

**Output:**

```text
0    CSE
1    ECE
2    CSE
3    CSE
Name: Department, dtype: str
```

Do not blindly fill every missing column with its mean. The choice depends on the meaning and distribution of the data.

## 7. Forward fill and backward fill

```python
temp = pd.DataFrame({"Temperature": [30, None, None, 33, None]})
temp["Forward fill"] = temp["Temperature"].ffill()    # copy last known value forward
temp["Backward fill"] = temp["Temperature"].bfill()   # copy next known value backward
temp
```

**Output:**

```text
   Temperature  Forward fill  Backward fill
0         30.0          30.0           30.0
1          NaN          30.0           33.0
2          NaN          30.0           33.0
3         33.0          33.0           33.0
4          NaN          33.0            NaN
```

- `ffill()`: use the previous valid value.
- `bfill()`: use the next valid value.

These can be useful for ordered time-series data, but they can be misleading if values change quickly or the order is not meaningful.

## 8. Interpolation

For numerical sequences where intermediate values are meaningful:

```python
reading = pd.DataFrame({"Reading": [10, None, 30, None, 50]})
reading["Interpolated"] = reading["Reading"].interpolate()   # straight line between known points
reading
```

**Output:**

```text
   Reading  Interpolated
0     10.0          10.0
1      NaN          20.0
2     30.0          30.0
3      NaN          40.0
4     50.0          50.0
```

Interpolation estimates missing values from neighboring observations. Choose the interpolation method based on the data and time spacing.

## 9. Missing-value indicators

Sometimes the fact that a value was missing contains information. Create an indicator before filling:

```python
df["Age_was_missing"] = df["Age"].isna()          # keep a flag: missingness can itself be a signal
df["Age"] = df["Age"].fillna(df["Age"].median())
df
```

**Output:**

```text
   Name   Age  Marks  Age_was_missing
0  Asha  19.0   85.0            False
1  Ravi  19.5   72.0             True
2  Maya  20.0    NaN            False
3  John  19.5   90.0             True
```

This lets a model or analysis distinguish original values from imputed values.

## 10. Avoid data leakage in ML

When preparing training and test data, calculate imputation values using the training set only. Then use the same learned values to fill both training and test data. Calculating the mean from the full dataset allows test information to influence training.

In scikit-learn projects, a preprocessing pipeline with an imputer is often a safer approach.

## 11. Common mistakes

- Treating zero or an empty string as automatically equivalent to missing.
- Dropping too many rows without checking how much data is lost.
- Using the mean for skewed data with strong outliers.
- Filling a time series without sorting by time.
- Calculating imputation statistics using test data.
