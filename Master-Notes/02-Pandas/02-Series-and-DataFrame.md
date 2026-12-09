# 02 — Series and DataFrame in Detail

## 1. Series: one labeled dimension

A Series is a one-dimensional collection of values with an index.

```python
import pandas as pd

marks = pd.Series([80, 90, 75], index=["Asha", "Ravi", "Maya"])
print(marks)
```

**Output:**

```text
Asha    80
Ravi    90
Maya    75
dtype: int64
```

Output:
```text
Asha    80
Ravi    90
Maya    75
dtype: int64
```

The left side contains index labels; the right side contains values.

## 2. Create Series in different ways

From a list:
```python
pd.Series([10, 20, 30])
```

**Output:**

```text
0    10
1    20
2    30
dtype: int64
```

From a dictionary (keys become index labels):
```python
pd.Series({"Math": 90, "Python": 85, "AI": 95})
```

**Output:**

```text
Math      90
Python    85
AI        95
dtype: int64
```

With a custom index:
```python
pd.Series([10, 20], index=["first", "second"])
```

**Output:**

```text
first     10
second    20
dtype: int64
```

## 3. DataFrame: a table of labeled columns

```python
students = pd.DataFrame({
    "Name": ["Asha", "Ravi", "Maya"],
    "Age": [19, 20, 19],
    "Marks": [80, 90, 75]
})
print(students)
```

**Output:**

```text
   Name  Age  Marks
0  Asha   19     80
1  Ravi   20     90
2  Maya   19     75
```

Each column has its own name and dtype. A DataFrame can contain numerical, text, Boolean, date and other data types in different columns.

## 4. Create a DataFrame from a list of dictionaries

```python
records = [
    {"Name": "Asha", "Marks": 80},
    {"Name": "Ravi", "Marks": 90},
    {"Name": "Maya", "Marks": 75}
]
df = pd.DataFrame(records)
print(df)
```

**Output:**

```text
   Name  Marks
0  Asha     80
1  Ravi     90
2  Maya     75
```

Each dictionary describes one row. If a key is absent in one record, Pandas fills that position with a missing value.

## 5. Understand index and columns

```python
print(df.index)
print(df.columns)
print(df.values)
```

**Output:**

```text
RangeIndex(start=0, stop=3, step=1)
Index(['Name', 'Marks'], dtype='str')
[['Asha' 80]
 ['Ravi' 90]
 ['Maya' 75]]
```

- `index`: row labels.
- `columns`: column labels.
- `values`: underlying values as an array-like representation.

For mixed dtypes, `df.to_numpy()` may produce an object array or a common dtype. Prefer selecting a specific numeric column if you need a clean numeric NumPy array.

## 6. Select a Series or DataFrame

```python
df["Marks"]       # Series
df[["Marks"]]     # DataFrame
df[["Name", "Marks"]]  # DataFrame with two columns
```

**Output:**

```text
0    80
1    90
2    75
Name: Marks, dtype: int64
   Marks
0     80
1     90
2     75
   Name  Marks
0  Asha     80
1  Ravi     90
2  Maya     75
```

The number of square brackets changes the output type:
- one column label in one bracket -> Series,
- a list of labels inside brackets -> DataFrame.

## 7. Set and reset an index

```python
df = df.set_index("Name")
print(df)
```

**Output:**

```text
      Marks
Name       
Asha     80
Ravi     90
Maya     75
```

The Name column becomes the row index. By default, it is removed from the ordinary columns.

Restore a default integer index:

```python
df = df.reset_index()
```

Use `drop=True` if you want to discard the old index instead of adding it as a column.

## 8. DataFrame shape and dimensions

```python
print(df.shape)  # (rows, columns)
print(df.ndim)   # 2
print(df.size)   # rows * columns
```

**Output:**

```text
(3, 2)
2
6
```

A DataFrame with 5 rows and 3 columns has shape `(5, 3)` and 15 total cells.

## 9. Data types

```python
print(df.dtypes)
```

**Output:**

```text
Name       str
Marks    int64
dtype: object
```

A DataFrame does not have one universal dtype. Each column can have its own dtype. Use `astype()` to convert a column when the conversion is valid.

## 10. Copying a DataFrame

```python
copy_df = df.copy()
```

A copy is useful when you want to experiment without modifying the original DataFrame. Pandas has different copy/view behaviors depending on the operation and version; use explicit copies when independent data is important.

## 11. Common mistakes

- Expecting `df["col"]` and `df[["col"]]` to have the same type.
- Assuming dictionary keys always become columns when the data is shaped differently.
- Forgetting that `set_index` returns a new DataFrame unless assigned or used with an in-place option.
- Treating `values` as guaranteed to preserve every original column dtype.
- Assuming an index must be unique.
