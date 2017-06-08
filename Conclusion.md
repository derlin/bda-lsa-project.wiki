In the end, we learned a lot about different concepts involved in Latent Semantic Analysis.

# Preprocessing

- Use a pipeline and saving outputs on HDFS

- Beware : Do not lose mapping between documentIds and title

- Everything takes time !

# Results

## SVD

- SVD : Rather powerful and works quite well to do for example a recommendation system : using topDocsForDoc and such...

## LDA

- LDA : Useful to see topics and classify new documents, but more difficult to use in a recommendation system (because we always have to use topics)

- Amount of topics = 200 is quite interesting, 1000 is too much. Nb of iterations is super important. Default of 10 iterations is unusable.

- Perspective : Better QueryEngine. We used a simple algorithm. Could be improved by using the cosine similarity to recommend documents for example.

## Comparison
We don't have the same topics, but both seem adequate.

- SVD = ordered and consistent result
- SDA = random order because of clustering method

But both gave us interesting and fitting results.

# Perspectives

About Pre-processing : Even after lemmatization etc, we still find words like "new" that could be considered stopwords. Maybe change the vocab size (we took 20'000) but mabye a higher or smaller number could lead to more interesting results. Also, HashingTF may be useful : Performances could be improved.

Model **tuning** is super important for SDA. **alpha** and **beta** are important parameters, and also **k**. We could have tried more different values to see the impoact on the result but were still quite happy with the default values.

Implementation : Use **Pipeline**s. Easier to load and to work with.