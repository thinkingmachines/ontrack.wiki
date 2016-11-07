The string searcher allows you to find exact or [regex](https://github.com/thinkingmachines/ontrack/wiki/String-searcher#regex) matches. This is recommended to be used when looking for dfA's reference IDs somewhere in the description column of dfB.

## Usage
String searcher is in progress. The exact search `es_find` function is used in `find_exact` in [io.py](https://github.com/thinkingmachines/ontrack/wiki/Module:-IO). 

**Sample use**
Import the search space database and select the columns which contain vital information. If using multiple columns, write them as _['Col1', 'Col2', 'Col3']_.

```python
from io import read, clean_subset
db = read('path-to-file.csv')
db = clean_subset(db, _['Col1', 'Col2', 'Col3']_)
```

It's now ready for your searches! Remember to use [clean_text](https://github.com/thinkingmachines/ontrack/wiki/Text-cleaners) on your query since the search space database has been cleaned!
###Single string search
```python
from text_cleaners import clean_text

query = 'Improvement of Thinking Machines Data Science 2016'
clean_query = clean_text(query)
matches = es_find(db, clean_query, regex=False)
```

## Regex
Regex, short for _regular expressions_, is a set of codes to represent patterns in text. This enables you to target information like phone numbers (09 followed by seven other numbers), email-addresses (alphanumeric @ alphanumeric .com), and or other things particular to your dataset.

### Examples
1. 09- cellphone numbers 
\b(09\d{9})\b
2. email addresses
\b([A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,})
3. distances in km
```regex
(\b\d{1,}\s*km\b)
```

Click [here](http://www.rexegg.com/regex-quickstart.html) for a cheat sheet of regex patterns, then head over to [regex101](https://regex101.com/#python) to test out your patterns.

To get those who added their email addresses in column 'Contact Info':
```python
matches = deptA.find('\b([A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,})', on='Contact Info', regex=True)
```