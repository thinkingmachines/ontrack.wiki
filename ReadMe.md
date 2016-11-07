## OnTrack

Given a piece of text and a database of possible matches, OnTrack uses word vectorization and cosine matching to find the closest match despite different formatting conventions.

This repo contains a collection of text cleaner scripts and matcher classes.

## Code Example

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
#### All together
This example will find records matching "Rehabilitation/Reconstruction/Removal of Gravel on Bulacan, Road. North km+1993-km+384" in the database **path-to-file.csv**. 
```python
dfA = ['Rehabilitation/Reconstruction/Removal of Gravel on Bulacan, Road. North km+1993-km+384']
dfB = 'path-to-file.csv'
matches = find_closest(dfA, dfB)
```

## Motivation

OnTrack tackles the problem of huge numbers of unmatched, messy records across government data silos by automating the matching process. In half an hour, the current version of OnTrack is able to accurately shortlist 85% of the records manually matched in 15 work-months.

Read more about our pilot test [here](http://stories.thinkingmachin.es/ontrackph/).


## Installation

pip install git+https://github.com/thinkingmachines/ontrack

## Contributors

Stephanie Sy  
Ray Dino  
Jose Araneta  
Gilian Uy
Contact us at <hello@thinkingmachines>.

## License

Copyright (c) 2016 Thinking Machines
All rights reserved.

Redistribution and use in source and binary forms are permitted
provided that the above copyright notice and this paragraph are
duplicated in all such forms and that any documentation,
advertising materials, and other materials related to such
distribution and use acknowledge that the software was developed
by Thinking Machines. The name of the
Thinking Machines may not be used to endorse or promote products derived
from this software without specific prior written permission.
THIS SOFTWARE IS PROVIDED ``AS IS'' AND WITHOUT ANY EXPRESS OR
IMPLIED WARRANTIES, INCLUDING, WITHOUT LIMITATION, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE.

## DATA
    __author__ = 'S. Sy, R. Dino, J. Araneta'  
    __date__ = 'Sat Jan 30 09:55:40 2016'  
    __license__ = 'BSD'  
    __version__ = '0.99'  
    absolute_import = _Feature((2, 5, 0, 'alpha', 1), (3, 0, 0, 'alpha', 0...