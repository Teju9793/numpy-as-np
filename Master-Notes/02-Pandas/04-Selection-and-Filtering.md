# 04 — Selecting and Filtering Data in Pandas

## 1. Start with a small DataFrame

```python
import pandas as pd

df = pd.DataFrame({
    "Name": ["Asha", "Ravi", "Maya", "John"],
    "Department": ["CSE", "ECE", "CSE", "ISE"],
    "Marks": [85, 72, 91, 65]
}, index=["S1", "S2", "S3", "S4"])
```

## 2. Select columns

```python
df["Name"]                  # one Series
df[["Name", "Marks"]]       # DataFrame with two columns
```

**Output:**

```text
S1    Asha
S2    Ravi
S3    Maya
S4    John
Name: Name, dtype: str
    Name  Marks
S1  Asha     85
S2  Ravi     72
S3  Maya     91
S4  John     65
```

Use double brackets when you want to preserve a DataFrame result.

## 3. loc — label-based selection

`loc` selects by row and column labels:

```python
print(df.loc["S1"])
print(df.loc["S1", "Marks"])   # 85
print(df.loc["S1":"S3", ["Name", "Marks"]])
```

**Output:**

```text
Name          Asha
Department     CSE
Marks           85
Name: S1, dtype: object
85
    Name  Marks
S1  Asha     85
S2  Ravi     72
S3  Maya     91
```

Important: label slices with `loc` include the ending label when it exists. This differs from ordinary Python slicing.

## 4. iloc — position-based selection

`iloc` selects by integer position:

```python
print(df.iloc[0])       # first row
print(df.iloc[0, 2])    # first row, third column
print(df.iloc[0:2, 0:2])
```

**Output:**

```text
Name          Asha
Department     CSE
Marks           85
Name: S1, dtype: object
85
    Name Department
S1  Asha        CSE
S2  Ravi        ECE
```

Ordinary positional slicing excludes the stop position, like Python lists.

## 5. loc versus iloc

| | loc | iloc |
|---|---|---|
| Selects by | Labels | Integer positions |
| Row example | `loc["S1"]` | `iloc[0]` |
| Column example | `loc[:, "Marks"]` | `iloc[:, 2]` |
| Slice stop | Included for label slices | Excluded |

Memory trick: **loc = label**, **iloc = integer location**.

## 6. Filter rows using one condition

```python
print(df[df["Marks"] >= 80])
```

**Output:**

```text
    Name Department  Marks
S1  Asha        CSE     85
S3  Maya        CSE     91
```

The expression `df["Marks"] >= 80` creates a Boolean Series. Passing it to the DataFrame selects rows where the condition is True.

## 7. Combine multiple conditions

Use `&` for AND and `|` for OR. Put each comparison in parentheses.

```python
high_cse = df[(df["Department"] == "CSE") & (df["Marks"] >= 80)]
print(high_cse)
```

**Output:**

```text
    Name Department  Marks
S1  Asha        CSE     85
S3  Maya        CSE     91
```

Do not use Python's `and` and `or` between Pandas Series.

## 8. Use isin for a list of categories

```python
selected = df[df["Department"].isin(["CSE", "ISE"])]
```

This is clearer than writing several OR conditions when you want to match one of many values.

## 9. Use between for ranges

```python
middle_scores = df[df["Marks"].between(70, 90)]
```

By default, both boundaries are included. You can control inclusivity with the `inclusive` parameter.

## 10. Query method

```python
result = df.query("Marks >= 80 and Department == 'CSE'")
```

`query()` can make some filters easier to read. For dynamic or untrusted input, be careful about expression construction; ordinary Boolean indexing is often clearer and safer.

## 11. Select rows with missing values

```python
df[df["Marks"].isna()]
df[df["Marks"].notna()]
```

**Output:**

```text
Empty DataFrame
Columns: [Name, Department, Marks]
Index: []
    Name Department  Marks
S1  Asha        CSE     85
S2  Ravi        ECE     72
S3  Maya        CSE     91
S4  John        ISE     65
```

Use `isna()` and `notna()` rather than comparing a value to NaN using equality.

## 12. Common mistakes

- Confusing labels with positions.
- Forgetting that `loc` label slices include the end label.
- Forgetting parentheses around each condition.
- Using `and` instead of `&`.
- Using `== np.nan` instead of `isna()`.
- Selecting one column when a two-dimensional DataFrame is required.
