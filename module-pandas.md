## Data structures

### Series

### DataFrame
Pandas `DataFrame` is two-dimensional size-mutable data structure with labeled axes (rows and columns).  Pandas DataFrame consists of three principal components, the data, rows, and columns.
![DataFrame structure](https://github.com/anhul/devnotatnyk/blob/master/python/wiki_images/finallpandas%5B1%5D.png)


#### Creating DataFrame
**Create DataFrame from dictionary**
```python
import pandas as pd

# initialise dict with lists.
data = {'Name': ['Tom', 'Nick', 'Bob', 'Jack'],
        'Age': [20, 21, 19, 18]}
# Create DataFrame
df = pd.DataFrame(data)
# Print the output.
print(df)
```
```
   Name  Age
0   Tom   20
1  Nick   21
2   Bob   19
3  Jack   18
```
#### DataFrame manipulation
Input data frame
```python
print(df)

   Name  Age
0   Tom   20
1  Nick   21
2   Bob   19
3  Jack   18
```
Replace all values of the column with the same one.
```python
df.loc[:,"Name"] = "Sam"
```
```
  Name  Age
0  Sam   20
1  Sam   21
2  Sam   19
3  Sam   18

```
Replace column values with the mappings from dictionary. In case value not covered by dictionary, it will be replaced by `NaN`.
```python
dic = {"Tom":"Tommy", "Jack":"Jackie"}
df["Name"] = df["Name"].map(dic)
```
```
     Name  Age
0   Tommy   20
1     NaN   21
2     NaN   19
3  Jackie   18
```
```python
dic = {"Tom":"Tommy", "Nick":"Nickie", "Bob":"Bobby", "Jack":"Jackie"}
df["Name"] = df["Name"].map(dic)
```
```     Name  Age
0   Tommy   20
1  Nickie   21
2   Bobby   19
3  Jackie   18
```
Workaround to avoid NaN
```python
dic = {"Tom":"Tommy", "Jack":"Jackie"}
df["Name"] = df["Name"].map(dic).fillna(df["Name"])
```
```
     Name  Age
0   Tommy   20
1    Nick   21
2     Bob   19
3  Jackie   18
```
Replacement using `replace()` function.
```python
dic = {"Tom":"Tommy", "Jack":"Jackie"}
df["Name"] = df.replace({"Name": dic})
```
```
     Name  Age
0   Tommy   20
1    Nick   21
2     Bob   19
3  Jackie   18
```
Direct replacement avoiding creation of Series object.
```python
dic = {"Tom":"Tommy", "Jack":"Jackie"}
df.replace({"Name": dic}, inplace=True)
```
```
     Name  Age
0   Tommy   20
1    Nick   21
2     Bob   19
3  Jackie   18
```

## References
1. [Pandas DataFrame(geeksforgeeks.org)](https://www.geeksforgeeks.org/python-pandas-dataframe/)
2. [Pandas Tutorials(w3resource.com)](https://www.w3resource.com/pandas/index.php)