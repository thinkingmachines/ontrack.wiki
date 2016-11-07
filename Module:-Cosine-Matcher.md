OnTrack uses the [scikit-learn version](http://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html) of [TF-IDF](https://en.wikipedia.org/wiki/Tf-idf) in conjunction with [cosine matching](https://en.wikipedia.org/wiki/Cosine_similarity). 


## (Semi) Technical Nutshell

In OnTrack's algorithm, a piece of text is chopped into words, with each word becoming a unique dimension. If there are M-unique words, the search space will be mapped as vectors in an M-dimensional space, with terms that appear often given less weight.

Your query then gets transformed into a vector in that search space and cosine matching gets the cosine between your query vector and the search space vectors and selects the vectors that it is most parallel(or similar) to.

## Usage
It's used in `find_closest` in [io.py](https://github.com/thinkingmachines/ontrack/wiki/Module:-IO).

If used by itself, its usage is highly similar to the string searcher.
Preliminary commands:
```python
from cosine_matcher import CosineMatcher  
dept_records = CosineMatcher()
```
Import department A's database and select the columns which contain vital information. If using multiple columns, write them as _['Col1', 'Col2', 'Col3']_.

```python
from io import read, clean_subset
db = read('path-to-file.csv')
db = clean_subset(db, _['Col1', 'Col2', 'Col3']_)
dept_records.set_corpus(db)
```

It's now ready for your searches! Remember to use [clean_text](https://github.com/thinkingmachines/ontrack/wiki/Text-cleaners) on your query since the search space database has been cleaned!
###Single string search
```python
from text_cleaners import clean_text

query = 'Improvement of Thinking Machines Data Science 2016'
clean_query = clean_text(query)
matches = deptA_records.find(clean_query)
```

#### find(query, n = 5)
By default, `find` gives you the top five matches. You can change this number by setting the parameter n_best to the desired number.
```python
matches = dept_records.find(clean_query, 10)
```