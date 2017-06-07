## Creating the model

We used the whole wikipedia dataset (57.5 GB, see [datasets](datasets)). The model creation and parameters are the same as described [here](lda-results-with-k=200-(mllib)), except that this time, _we used ml instead of mllib_. In summary:

_Parameters_:

- number of documents: 4'703'192
- vocabulary size: 20'000
- number of topics: k = 200
- maxIter = 50


It took __TODO__ to execute (against about _2h15_ with mllib).


## Results

#### The topics

---------------

_Note_: in a first run, we made a mistake and ran it with maximum 10 iterations. The results where really bad :(. Here is an extract of the topics found:

    0, new, also, school, use, first
    1, new, school, also, use, first
    2, new, also, use, school, first
    3, new, also, school, use, first
    4, new, also, use, school, first
    5, new, school, also, first, use
    6, new, also, use, school, first
    7, align, new, also, use, school
    8, new, also, use, school, first
    9, new, school, also, use, first
    10, new, use, also, school, first
    11, new, also, use, school, first
    12, new, also, use, school, first
    13, new, use, also, school, first
    14, new, also, school, use, first
    15, new, school, also, use, first
    16, new, school, also, use, first
    17, new, school, also, use, first
    18, new, school, also, use, first
    19, new, also, school, use, first
    20, new, also, school, use, first
    21, align, new, also, school, use
    22, new, also, use, school, first
    23, new, also...

As we can see, it is not that useful !

---------------------
