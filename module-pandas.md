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
## References
1.[Pandas DataFrame(geeksforgeeks.org)](https://www.geeksforgeeks.org/python-pandas-dataframe/)