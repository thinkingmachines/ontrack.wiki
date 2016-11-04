OnTrack uses the [scikit-learn version](http://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html) of [TF-IDF](https://en.wikipedia.org/wiki/Tf-idf) in conjunction with [cosine matching](https://en.wikipedia.org/wiki/Cosine_similarity). 


## (Semi) Technical Nutshell

In OnTrack's algorithm, a piece of text is chopped into words, with each word becoming a unique dimension. If there are M-unique words, the search space will be mapped as vectors in an M-dimensional space, with terms that appear often given less weight.

Your query then gets transformed into a vector in that search space and cosine matching gets the cosine between your query vector and the search space vectors and selects the vectors that it is most parallel(or similar) to.

## Usage

Its usage is highly similar to the string searcher.
Preliminary commands:
```python
from cosine_matcher import CosineMatcher  
deptA_records = CosineMatcher()
```
Set the filepath of department A's database and select the columns which contain vital information. If using multiple columns, write them as _['Col1', 'Col2', 'Col3']_.
```python
deptA_records.train('path-to-file.csv', train_on='column_name')
```
It's now ready for your searches! Remember to use [clean_text](https://github.com/thinkingmachines/ontrack/wiki/Text-cleaners) on your query if the search space database has been cleaned!
###Single string search
```python
matches = deptA_records.check_matches(clean_query)
```

#### check_matches(query, n_best = 5)
By default, check_matches gives you the top five matches. You can change this number by setting the parameter n_best to the desired number.
```python
matches = deptA_records.check_matches(clean_query, 10)
```