# 03 — Reading and Inspecting Data

## 1. Why loading data is a skill

In practical data science, data usually comes from a CSV, Excel workbook, database or another system—not from a Python dictionary you typed manually. Reading a file correctly is the first step in analysis.

Start with:

```python
import pandas as pd

# A small sample dataset, saved in different file formats to practise reading
students = pd.DataFrame({
    "Name": ["Asha", "Ravi", "Maya", "John", "Meera", "Kiran"],
    "Department": ["CSE", "ECE", "CSE", "ME", "ECE", "CSE"],
    "Marks": [85, 72, 91, 66, 78, 88],
    "Attendance": [92, 80, 95, 70, 85, 90],
})
students.to_csv("students.csv", index=False)
students.to_csv("students.tsv", sep="\t", index=False)
students.to_csv("students_semicolon.csv", sep=";", index=False)
students.to_excel("students.xlsx", sheet_name="Sheet1", index=False)
```

## 2. Read a CSV file

```python
df = pd.read_csv("students.csv")
print(df.head())
```

**Output:**

```text
    Name Department  Marks  Attendance
0   Asha        CSE     85          92
1   Ravi        ECE     72          80
2   Maya        CSE     91          95
3   John         ME     66          70
4  Meera        ECE     78          85
```

Pandas reads the file and creates a DataFrame. The path may be relative to the current working directory or an absolute path.

Common parameters:
- `filepath_or_buffer`: file path or supported file-like object.
- `sep`: delimiter, default comma.
- `header`: row used as column names.
- `names`: custom column names.
- `index_col`: column to use as row index.
- `usecols`: columns to read.
- `dtype`: requested column types.
- `na_values`: extra strings to interpret as missing values.
- `parse_dates`: columns to parse as dates.

## 3. Read a file with a different separator

A tab-separated file:

```python
df = pd.read_csv("students.tsv", sep="\t")
```

A semicolon-separated file:

```python
df = pd.read_csv("students_semicolon.csv", sep=";")
```

If the separator is wrong, the entire row may appear in one column. Always inspect `df.head()` and `df.columns` after loading.

## 4. Read selected columns

```python
df = pd.read_csv("students.csv", usecols=["Name", "Marks"])
```

This can reduce memory use and make processing faster when a large file contains many irrelevant columns.

## 5. Read Excel files

```python
df = pd.read_excel("students.xlsx", sheet_name="Sheet1")
```

You may need an Excel engine package installed, depending on the file type and environment. To inspect available sheets, use `pd.ExcelFile(path).sheet_names`.

## 6. Inspect the first and last rows

```python
df.head()       # first 5 rows by default
df.head(3)      # first 3 rows
df.tail()       # last 5 rows
df.sample(3, random_state=42)    # 3 random rows (random_state makes it repeatable)
```

**Output:**

```text
    Name Department  Marks  Attendance
0   Asha        CSE     85          92
1   Ravi        ECE     72          80
2   Maya        CSE     91          95
3   John         ME     66          70
4  Meera        ECE     78          85
   Name Department  Marks  Attendance
0  Asha        CSE     85          92
1  Ravi        ECE     72          80
2  Maya        CSE     91          95
    Name Department  Marks  Attendance
1   Ravi        ECE     72          80
2   Maya        CSE     91          95
3   John         ME     66          70
4  Meera        ECE     78          85
5  Kiran        CSE     88          90
    Name Department  Marks  Attendance
0   Asha        CSE     85          92
1   Ravi        ECE     72          80
5  Kiran        CSE     88          90
```

A random sample can reveal issues that are not visible at the top of a file.

## 7. Understand the structure

```python
df.shape
df.columns
df.index
df.dtypes
df.info()
```

**Output:**

```text
(6, 4)
Index(['Name', 'Department', 'Marks', 'Attendance'], dtype='str')
RangeIndex(start=0, stop=6, step=1)
Name            str
Department      str
Marks         int64
Attendance    int64
dtype: object
<class 'pandas.DataFrame'>
RangeIndex: 6 entries, 0 to 5
Data columns (total 4 columns):
 #   Column      Non-Null Count  Dtype
---  ------      --------------  -----
 0   Name        6 non-null      str  
 1   Department  6 non-null      str  
 2   Marks       6 non-null      int64
 3   Attendance  6 non-null      int64
dtypes: int64(2), str(2)
memory usage: 324.0 bytes
```

Interpretation:
- `shape`: rows and columns.
- `columns`: column names.
- `index`: row labels.
- `dtypes`: data type per column.
- `info()`: non-null counts, dtypes and memory estimate.

## 8. Summary statistics

```python
df.describe()
df.describe(include="all")
```

**Output:**

```text
           Marks  Attendance
count   6.000000    6.000000
mean   80.000000   85.333333
std     9.736529    9.201449
min    66.000000   70.000000
25%    73.500000   81.250000
50%    81.500000   87.500000
75%    87.250000   91.500000
max    91.000000   95.000000
        Name Department      Marks  Attendance
count      6          6   6.000000    6.000000
unique     6          3        NaN         NaN
top     Asha        CSE        NaN         NaN
freq       1          3        NaN         NaN
mean     NaN        NaN  80.000000   85.333333
std      NaN        NaN   9.736529    9.201449
min      NaN        NaN  66.000000   70.000000
25%      NaN        NaN  73.500000   81.250000
50%      NaN        NaN  81.500000   87.500000
75%      NaN        NaN  87.250000   91.500000
max      NaN        NaN  91.000000   95.000000
```

By default, `describe()` summarizes numeric columns. `include="all"` requests summaries for other types too, though the statistics differ by dtype.

For numeric columns, common values include count, mean, standard deviation, minimum, quartiles and maximum.

## 9. Check missing values and duplicates

```python
df.isna().sum()
df.duplicated().sum()
```

**Output:**

```text
Name          0
Department    0
Marks         0
Attendance    0
dtype: int64
np.int64(0)
```

These are diagnostic steps, not automatic cleaning. A duplicate row may be valid in some datasets; missing values may have a meaningful reason.

## 10. Check unique values

```python
df["Department"].unique()
df["Department"].nunique()
df["Department"].value_counts()
```

**Output:**

```text
<StringArray>
['CSE', 'ECE', 'ME']
Length: 3, dtype: str
3
Department
CSE    3
ECE    2
ME     1
Name: count, dtype: int64
```

- `unique()`: distinct values.
- `nunique()`: count of distinct non-missing values by default.
- `value_counts()`: frequency of each value.

This is useful for checking spelling inconsistencies such as "CSE", "cse" and "Computer Science".

## 11. Common mistakes

- Using the wrong file path or working directory.
- Forgetting the separator.
- Assuming the first row is always a header.
- Assuming dates are automatically parsed exactly as needed.
- Starting analysis without checking dtypes, missing values and duplicate rows.

## 12. A reliable loading checklist

1. Load a small preview or the full file.
2. Inspect the first and last rows.
3. Check shape and column names.
4. Check data types.
5. Check missing values and duplicates.
6. Inspect category values and summary statistics.
7. Only then begin cleaning and analysis.
