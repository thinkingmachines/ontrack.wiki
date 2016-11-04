The string searcher allows you to find exact or [regex](https://github.com/thinkingmachines/ontrack/wiki/String-searcher#regex) matches.

## Usage
Preliminary commands:
```python
from string_searcher import StringSearcher
deptA = StringSearcher()
```
Set the filepath of department A's database.
```python
deptA.set_corpus('path-to-file.csv')
```
It's now ready for your searches! Remember to use [clean_text](https://github.com/thinkingmachines/ontrack/wiki/Text-cleaners) on your query if the search space database has been cleaned!
###Single string search
Set the parameter 'on' to the csv column you want to search on. If using multiple columns, write them as _['Col1', 'Col2', 'Col3']_.
```python
print deptA.find('Query String', on='column_name')
```

# NOTE: HAVE TO MAKE EASY TO USE METHODS FOR MULTIPLE STRINGS AND DATABASES.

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