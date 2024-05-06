# Rename columns
```python
df = pd.DataFrame({"A": [1, 2, 3], "B": [4, 5, 6]})
df.rename(columns={"A": "a", "B": "c"})
```
# Merge
```python
df1 = pd.DataFrame({'lkey': ['foo', 'bar', 'baz', 'foo'],
                    'value': [1, 2, 3, 5]})
df2 = pd.DataFrame({'rkey': ['foo', 'bar', 'baz', 'foo'],
                    'value': [5, 6, 7, 8]})
df1.merge(df2, left_on='lkey', right_on='rkey')
```
# Number of rows
```python
import pandas as pd

data = {
  "name": ["John", "Jane", "Jade"],
  "age": [2, 10, 3]
}

df = pd.DataFrame(data)
df

num_of_rows = len(df)
```
# Assign column based on condition
```python
df.loc[df.A == 1, 'X'] = 99
```
# Filter not null
```python
data_df[data_df.c.notnull()] 
data_df[~data_df.c.isnull()]
```
# Sort
```python
df.sort_values(by=['col1', 'col2'])
```
# Concat
```python
xplat_toplines = pd.concat([xplat_toplines, xplat_result])
```
# List columns
```python
df.columns
```