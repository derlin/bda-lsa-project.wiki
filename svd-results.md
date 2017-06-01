## Creating the model

We used the whole wikipedia dataset (57.5 GB, see [datasets](datasets)). 

_Parameters_:

 - number of documents: `4'703'192`
 - vocabulary size: `20'000`
 - number of topics: `k = 1'000`

_Execution, creating the model_:

We ran the class `bda.lsa.svd.RunSVD` on the daplab, using spark 2.0.0. Here is the complete command:

    spark-submit \
      --class bda.lsa.svd.RunSVD \
      --master yarn --deploy-mode client 
      --num-executors 10 \
      --executor-memory 15g \
      --driver-memory 20G  
      bda-lsa-project.jar 1000

It took __3h08__ to execute. The results were saved in HDFS (`/shared/wikipedia/docIds/svd-model`).

_Interactive queries_:

The model was then loaded on a spark-shell for interactive queries. Once again, we took advantage of the daplab and used the same parameters as above (number of executors, etc.).

## Some results

#### Setup

As a reminder, here is how to load an svd model in the spark-shell, assuming the jar is available and the `config.properties` is correct:

```
val data = bda.lsa.getData(spark)
val model = bda.lsa.svd.RunSVD.loadModel(spark)
val q = new bda.lsa.svd.SVDQueryEngine(model, data)
```
#### The topics

First, we had a look at the topics using `q.describeTopicsWithWords(5)`. The result is available in [`others/topics-1000-svd.csv`](../blob/master/other/topics-1000-svd.csv).

Some topics make absolute sense:

```
2, game, season, album, team, win
3, war, force, use, army, government
8, city, station, street, park, church
10, album, band, bar, song, party
15, gsm, operational, lte, unknown, telecom
19, regiment, court, battalion, brigade, division
20, bgcolor, style, rowspan, right, center
```

While others do not at first sight:

```
11, mathbf, film, station, party, frac
13, race, car, clt, bri, rch
22, usa, ale, brewing, left, commend
50, airport, party, island, jewish, king
997, kelly, snake, ira, hat, teen
998, shelley, bosnia, risk, kannada, cycle
999, khmer, association, academy, kashmir, section
```
