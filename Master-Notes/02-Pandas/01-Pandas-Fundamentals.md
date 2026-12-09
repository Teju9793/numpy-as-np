# 01 — Pandas Fundamentals

## 1. Why do we need Pandas?

NumPy is excellent for numerical arrays. But real datasets often contain column names, dates, text, missing values and different types of information in the same table.

Imagine a student dataset:

| Name | Age | Marks | Department |
|---|---:|---:|---|
| Asha | 19 | 85 | CSE |
| Ravi | 20 | 72 | ECE |
| Maya | 19 | 91 | CSE |

You want to select only CSE students, calculate average marks, fill missing values and combine data from another table. Pandas is designed to make these data-analysis tasks convenient.

## 2. What is Pandas?

**Pandas** is a Python library for data manipulation and analysis. Its two main data structures are:
- **Series:** a one-dimensional labeled collection.
- **DataFrame:** a two-dimensional labeled table with rows and columns.

Import it using the common alias:

```python
import pandas as pd
```

The alias `pd` is a convention used in most Pandas examples.

## 3. Create a DataFrame

```python
import pandas as pd

data = {
    "Name": ["Asha", "Ravi", "Maya"],
    "Age": [19, 20, 19],
    "Marks": [85, 72, 91]
}

df = pd.DataFrame(data)
print(df)
```

**Output:**

```text
   Name  Age  Marks
0  Asha   19     85
1  Ravi   20     72
2  Maya   19     91
```

Output:
```text
   Name  Age  Marks
0  Asha   19     85
1  Ravi   20     72
2  Maya   19     91
```

Explanation:
- Dictionary keys become column names.
- Each list supplies the values for that column.
- Pandas creates a row index automatically: 0, 1, 2.

## 4. What is an index?

An index labels rows. By default, Pandas creates a RangeIndex starting at 0, but you can use meaningful labels.

```python
df = pd.DataFrame(
    {"Marks": [85, 72, 91]},
    index=["S01", "S02", "S03"]
)
print(df)
```

**Output:**

```text
     Marks
S01     85
S02     72
S03     91
```

An index is not necessarily a unique student ID unless you enforce that rule. It is a row label used for selection and alignment.

## 5. Series versus DataFrame

| Feature | Series | DataFrame |
|---|---|---|
| Dimensions | 1-D | 2-D |
| Concept | One labeled column | Labeled table |
| Labels | Index | Row index and column labels |
| Example | Marks column | Student table |

Selecting one column usually returns a Series:

```python
marks = df["Marks"]
print(type(marks))
```

**Output:**

```text
<class 'pandas.Series'>
```

Selecting it with double brackets returns a DataFrame:

```python
marks_table = df[["Marks"]]
print(type(marks_table))
```

**Output:**

```text
<class 'pandas.DataFrame'>
```

This small difference matters because downstream operations may expect a 1-D Series or a 2-D DataFrame.

## 6. Create a Series

```python
marks = pd.Series([85, 72, 91], index=["Asha", "Ravi", "Maya"], name="Marks")
print(marks)
```

**Output:**

```text
Asha    85
Ravi    72
Maya    91
Name: Marks, dtype: int64
```

A Series contains values plus an index. You can think of it as one labeled column.

## 7. Pandas and NumPy relationship

Pandas is built to work naturally with NumPy and the wider Python data ecosystem. Numeric columns can be converted to NumPy arrays:

```python
marks = df["Marks"].to_numpy()
print(marks)
```

**Output:**

```text
[85 72 91]
```

But do not assume every DataFrame is a single homogeneous NumPy matrix: different columns may have different data types.

## 8. A first inspection routine

```python
print(df.head())
print(df.shape)
print(df.columns)
print(df.index)
print(df.dtypes)
print(df.info())
print(df.describe())
```

**Output:**

```text
     Marks
S01     85
S02     72
S03     91
(3, 1)
Index(['Marks'], dtype='str')
Index(['S01', 'S02', 'S03'], dtype='str')
Marks    int64
dtype: object
<class 'pandas.DataFrame'>
Index: 3 entries, S01 to S03
Data columns (total 1 columns):
 #   Column  Non-Null Count  Dtype
---  ------  --------------  -----
 0   Marks   3 non-null      int64
dtypes: int64(1)
memory usage: 48.0+ bytes
None
           Marks
count   3.000000
mean   82.666667
std     9.712535
min    72.000000
25%    78.500000
50%    85.000000
75%    88.000000
max    91.000000
```

What each tells you:
- `head()`: first rows.
- `shape`: (number of rows, number of columns).
- `columns`: column labels.
- `index`: row labels.
- `dtypes`: data type of each column.
- `info()`: concise structure, non-null counts and memory information.
- `describe()`: summary statistics for applicable columns.

## 9. Why Pandas is important for ML

A common ML workflow is:
1. Load a CSV file into a DataFrame.
2. Inspect rows, columns and data types.
3. Handle missing values and duplicates.
4. Select useful features.
5. Convert categorical values into model-ready numbers.
6. Separate features and target.
7. Pass the prepared data to a machine-learning library.

Pandas helps with the data preparation before model training.

## 10. Common beginner mistakes

- Confusing a Series with a DataFrame.
- Assuming the index is always a unique ID.
- Forgetting that `df.shape` returns (rows, columns).
- Treating all columns as numeric.
- Using `print(df.info())`: `info()` prints its report and returns None, so this can display an extra None.
