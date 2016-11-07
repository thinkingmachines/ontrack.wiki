# Input-Output

`io.py` was created to be the only file you have to interact with. 

The inputs will be:   
**dbA**: the query, database of terms you are _looking for_  
**dbB**: the searchspace, database you are _looking in_ for the terms of dbA

The output will be a pandas database and a saved csv file of matches.

## Sample usage

#### 1. Load the query database (dbA) and search space database (dbB).
```python
dfA = read('path_to_dbA.csv')
dfB = read('path_to_dbB.csv')
```

Alternatively, dbA can also be a list of queries.

```python
dfA = ['Query1', 'Query2', 'Query3']
```

#### 2. Find matches.

```python
a = find_exact(dfA, dfB) #uses string searcher
b = find_closest(dfA, dfB) #uses cosine matcher
``` 
## Functions
### `read`
> read(path, keep_columns='', encoding='latin-1')  
>  
> **Parameters:**  
> path: file path to a csv  
> keep_columns: the columns that would either be used in the search or output,   
> &ensp; &ensp; drop unnecessary columns to minimize output file size  
> &ensp; &ensp; `keep_columns=['RefID', 'Proj_Name', 'Date', 'Description']`  
> encoding: the encoding of the input csv file  
>   
> **Output**
> A Pandas DataFrame

### `find_exact` (uses [String Searcher](https://github.com/thinkingmachines/ontrack/wiki/Module:-String-Searcher))
> find_exact(dbA, dbB, colA='', colB='', regex=False, cleaner=clean_text, fname='exact search')  
>  
> **Parameters:**  
> dbA: query database or list of strings  
> dbB: search space database  
> colA: list of columns to subset dbA  
> &ensp; &ensp; `colA=['RefID']`  
> colB: list of columns to subset dbB  
> &ensp; &ensp; `colA=['RefID']`  
> regex: True | False , whether to use the queries as regex terms  
> cleaner: the text cleaner to for the input databases; set to `None` if cleaning is not desired  
> fname: the name of the output csv file  
>  
> **Output**  
> A Pandas DataFrame and a csv of dbA and its matches in dbB

### `find_closest` (uses [Cosine Matcher](https://github.com/thinkingmachines/ontrack/wiki/Module:-Cosine-Matcher))
> find_closest(dbA, dbB, colA='', colB='', n=5, cleaner=clean_text, fname='closest match')  
>  
> **Parameters:**  
> dbA: query database or list of strings  
> dbB: search space database  
> colA: list of columns to subset dbA  
> &ensp; &ensp; `colA=['RefID']`  
> colB: list of columns to subset dbB  
> &ensp; &ensp; `colA=['RefID']`  
> n: the number of matches, at maximum, to return per row in dbA 
> cleaner: the text cleaner to for the input databases; set to `None` if cleaning is not desired  
> fname: the name of the output csv file  
>  
> **Output**  
> A Pandas DataFrame and a csv of dbA and its matches in dbB 

### `clean_subset`
> clean_subset(db, cols='', cleaner=clean_text)  
>  
> **Parameters:**  
> db: the Pandas DataFrame to subset  
> cols: list of columns to subset db  
> &ensp; &ensp; `cols=['RefID', 'Name', 'Department', 'Year']`  
> cleaner: the text cleaner to for the input databases; set to `None` if cleaning is not desired  
>  
> **Output**  
> Pandas DataFrame
