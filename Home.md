# OnTrack

![OnTrackPH](http://ontrackph.com/static/v2.0/imgs/ontrackph-templogo.png)
## What is OnTrack for?
OnTrack is part of an effort to improve accountability and record-keeping across different departments of the Philippine government. It largely automates the process of matching records between two databases, while remaining versatile with respect to different formatting conventions.

## How does it do this?
Given a piece of text and a database of possible matches, it uses word vectorization and cosine matching to shortlist the best possible matches.

![What does OnTrack do?](http://stories.thinkingmachin.es/static/imgs/ontrack/comparison.gif)

## What problems does it address?
#### 1. Data is spread over multiple databases with no clear interlinking keys.
Department A, which tracks each project according to a unique Project ID, is done with the initial phase and hands over a project to Department B. Dept B files the project according to their own system, with a Reference ID identifier. There is no common ID that can be used to track the project. 

#### 2. Messy, inconsistently formatted names and descriptions. 
Names and project descriptions are not encoded consistently across databases, even if the information provided is accurate. This makes the analyst’s first tool, Control-F, almost useless for finding the right matches. For example, “Barangay Legaspi”, “Bgy. Legaspi”, and “Bgy. Legaspi North” might all refer to the same location. 

#### 3. Big datasets. 
In the pilot test, the search space database is 53.68GB large and contains roughly 16 million records in total. The database to match has 64,547 rows and 18 columns. Manually matching records took five people three months; OnTrack took thirty minutes to produce a fairly (85%) accurate shortlist.

Read more about our pilot test [here](http://stories.thinkingmachin.es/ontrackph/).

## Why use OnTrack?
With the FOI bill and the increasing reliance on technology, a massive amount of data is expected to emerge over the next few years. A speedy, automated record-matching system is required to catch up with decades of data and effortlessly keep up with the data produced daily.

## How to use OnTrack?
If you know what you're doing, the [README](https://github.com/thinkingmachines/ontrack/wiki/README)'s the place for you. If you need a bit more guidance, head over to [installatation](https://github.com/thinkingmachines/ontrack/wiki/Installation) then [Sample usage](https://github.com/thinkingmachines/ontrack/wiki/Module:-IO).