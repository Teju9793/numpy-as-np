# 11 — Advanced EDA Techniques

## 1. Why advanced EDA?

Basic charts show the first patterns. Advanced EDA helps investigate why patterns appear, whether they are stable and whether data quality is affecting conclusions.

## 2. Detect possible outliers with the IQR rule

The interquartile range is:

[
IQR=Q3-Q1
]

Common Tukey fences are:
[
Lower=Q1-1.5\times IQR
]
[
Upper=Q3+1.5\times IQR
]

First, a small student dataset that the examples in this chapter reuse (two extreme marks and some missing ages are added on purpose):

```python
import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# Sample student dataset used in this chapter
rng = np.random.default_rng(7)
n = 80
df = pd.DataFrame({
    "Department": rng.choice(["CSE", "ECE", "ME"], n),
    "Marks": rng.normal(65, 12, n).round(0).clip(0, 100),
})
df.loc[[5, 41], "Marks"] = [8, 99]                       # two extreme values to detect
df["Result"] = np.where(df["Marks"] >= 50, "Pass", "Fail")
df["Age"] = rng.choice([18, 19, 20, 21], n).astype(float)
df.loc[rng.choice(n, 8, replace=False), "Age"] = np.nan  # some missing ages
df.head()
```

**Output:**

```text
  Department  Marks Result   Age
0         ME   64.0   Pass  21.0
1        ECE   66.0   Pass  18.0
2         ME   66.0   Pass  21.0
3         ME   50.0   Pass  20.0
4        ECE   66.0   Pass  19.0
```

```python
Q1 = df["Marks"].quantile(0.25)
Q3 = df["Marks"].quantile(0.75)
IQR = Q3 - Q1

lower = Q1 - 1.5 * IQR
upper = Q3 + 1.5 * IQR

possible_outliers = df[
    (df["Marks"] < lower) | (df["Marks"] > upper)
]
print(f"Lower fence = {lower:.1f}, upper fence = {upper:.1f}")
possible_outliers
```

**Output:**

```text
Lower fence = 36.6, upper fence = 93.6
   Department  Marks Result   Age
5          ME    8.0   Fail  21.0
41        CSE   99.0   Pass  20.0
```

This identifies possible outliers, not guaranteed errors. Use domain knowledge to investigate them.

## 3. Compare distributions by category

```python
sns.boxenplot(data=df, x="Department", y="Marks")
plt.show()
```

![Output](./outputs/ch11-ex01.png)

A boxen plot can display more distribution detail for larger datasets. A box plot or violin plot may be easier for smaller samples.

## 4. Category relationships with crosstab

```python
table = pd.crosstab(df["Department"], df["Result"])
sns.heatmap(table, annot=True, fmt="d", cmap="Blues")
plt.show()
```

![Output](./outputs/ch11-ex02.png)

This displays counts for each department-result combination. Normalize counts when groups have very different sizes.

## 5. Missingness pattern

```python
missing = df.isna().astype(int)
sns.heatmap(missing, cbar=False)
plt.title("Missingness Pattern")
plt.show()
```

![Output](./outputs/ch11-ex03.png)

Rows and columns reveal where values are missing. A pattern may suggest that missingness is related to a collection process or subgroup. A heatmap alone cannot establish the reason.

## 6. Time-series exploration

For time-based data:
1. Convert the date column to datetime.
2. Sort chronologically.
3. Set the date as the index if useful.
4. Plot the series.
5. Examine trend, seasonality and unusual periods.

```python
# Daily sales for 45 days (rows shuffled on purpose, dates stored as text)
rng = np.random.default_rng(1)
df = pd.DataFrame({
    "Date": pd.date_range("2026-01-01", periods=45).astype(str),
    "Sales": (100 + 2 * np.arange(45) + rng.normal(0, 12, 45)).round(0),
}).sample(frac=1, random_state=1)

df["Date"] = pd.to_datetime(df["Date"])
df = df.sort_values("Date")

fig, ax = plt.subplots()
ax.plot(df["Date"], df["Sales"])
ax.set_xlabel("Date")
ax.set_ylabel("Sales")
plt.show()
```

![Output](./outputs/ch11-ex04.png)

## 7. Rolling averages

A rolling average smooths short-term variation:

```python
df["Rolling_7"] = df["Sales"].rolling(window=7, min_periods=1).mean()   # 7-day moving average

fig, ax = plt.subplots()
ax.plot(df["Date"], df["Sales"], alpha=0.4, label="Daily sales")
ax.plot(df["Date"], df["Rolling_7"], linewidth=2, label="7-day average")
ax.legend()
plt.xticks(rotation=30)
plt.show()
```

![Output](./outputs/ch11-ex05.png)

A rolling window of 7 uses the current observation and up to six preceding observations. For daily data, this can represent a 7-observation moving average; check whether missing dates affect the interpretation.

## 8. Pairwise relationships and nonlinear patterns

A scatter plot with a smooth trend can reveal nonlinear relationships. A correlation coefficient may be near zero even when a strong curved pattern exists.

```python
# A curved relationship: a straight line would miss it
x = np.linspace(0, 10, 80)
df = pd.DataFrame({"Feature": x, "Target": 10 * np.sin(x / 1.5) + np.random.default_rng(3).normal(0, 2, 80)})

sns.regplot(data=df, x="Feature", y="Target", lowess=True)
plt.show()
```

![Output](./outputs/ch11-ex06.png)

LOWESS is a locally weighted smoothing method. It is exploratory and should not be mistaken for a validated predictive model.

## 9. Segment analysis

Compare a key metric across meaningful groups, such as:
- customer age bands,
- geographic regions,
- product categories,
- student departments,
- months or seasons.

Check sample sizes for each segment. A large average difference based on only two observations may be unstable.

## 10. Common mistakes

- Treating statistical outlier rules as automatic deletion rules.
- Comparing raw counts across unequal group sizes.
- Smoothing a time series without considering ordering and missing dates.
- Interpreting missingness patterns as proof of a cause.
- Overfitting a story to random visual patterns.
