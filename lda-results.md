## Creating the model

We used the whole wikipedia dataset (57.5 GB, see [datasets](datasets)). 

_Parameters_:

 - number of documents: `4'703'192`
 - vocabulary size: `20'000`
 - number of topics: `k = 1'000`

For the `maxIterations` parameter, we first tried `1'000` and killed the process after 48 hours ! We then tried with both `20` and `50`. 

_Execution, creating the model_:

We ran the class `bda.lsa.lda.mllib.RunLDA` on the daplab, using spark 2.0.0. Here is the complete command:

    spark-submit \
      --class bda.lsa.lda.mllib.RunLDA \
      --master yarn --deploy-mode client 
      --num-executors 10 \
      --executor-memory 15g \
      --driver-memory 20G  
      bda-lsa-project.jar 1000 20 -1 -1 

With `maxIter = 20`, it took __2h14__ to execute. With `maxIter = 50`, it took __5h__. The results were saved in HDFS (`/shared/wikipedia/docIds/lda-model-XX`).

_Interactive queries_:

The model was then loaded on a spark-shell for interactive queries. Once again, we took advantage of the daplab and used the same parameters as above (number of executors, etc.).

## Spark-shell Setup

As a reminder, here is how to load an svd model in the spark-shell, assuming the jar is available and the `config.properties` is correct:

```
val data = bda.lsa.getData(spark)
val model = bda.lsa.lda.mllib.RunLDA.loadModel(spark)
val q = new bda.lsa.lda.mllib.LDAQueryEngine(model, data)
```

## Results with maxIter = 20

#### The topics

First, we had a look at the topics using `q.describeTopicsWithWords(5)`. The result is available in [`others/topics-1000-lda-maxIter20.csv`](../blob/master/other/topics-1000-lda-maxIter20.csv).

Many topics make sense:

    2, dam, reservoir, currency, canyon, water
    6, release, album, ucl, song, band
    8, route, expressway, bridge, highway, parkway
    16, nba, basketball, season, team, coach
    20, drug, heroin, addiction, housemate, opioid

while other do not:

    0, pune, spence, grafton, bale, pollard
    5, stan, capitol, kenton, melrose, shearer
    864, jung, korean, kim, korea, meta
    865, turtle, denton, hartley, butte, window


#### Random queries 

Top documents for topic 119 `password, security, guess, attacker, authentication`:

    4279490 - Enpass,0.9416792976995423
    3102960 - Intuitive Password,0.9316564369480546
    916615 - Munged password,0.9273983641659067
    927308 - Password policy,0.9238324774965654
    2083888 - KYPS,0.9213816659468554
    2131919 - Password management,0.9150316995419442
    1694732 - Password psychology,0.9105991312670398
    1234181 - Password fatigue,0.8949505437194555
    927710 - RainbowCrack,0.8811882695987457
    1317043 - Crack (password software),0.874134809930893

top topics for term "mickey":

    949- disney, walt, edgar, allan, jungle, 52166.45979201152
    290- mickey, kaye, episode, hollis, series, 42522.10445176097
    782- norris, ness, douglass, cantonment, tenement, 6735.903447694659
    890- dolly, crouch, parton, mays, horizons, 6692.934610955127
    317- lowell, jackal, sprout, neville, bevan, 4774.749101984056
    374- hardy, bunny, looney, minnie, kabir, 2630.832433260876
    269- zulu, sargent, firefly, goliath, colchester, 1543.0724606917881
    358- baseball, league, game, yes, pitch, 1366.6868230685839
    396- episode, rover, mars, finn, series, 1097.7335044525305
    219- weaver, pony, weave, calvin, badger, 843.6324184337855
    504- championship, tournament, tour, win, open, 450.9374796177704
    957- plato, pluto, curtiss, raman, whitaker, 422.1355742816467

Top topics for term "Batman":

    460 - batman, woodward, général, comics, joker,155246.80856591873
    79 - suit, batman, anime, gundam, cyclone,123800.0027488167
    308 - superman, chinese, qing, lois, ethnic,4644.167085636017
    161 - rowing, lego, julien, cox, judy,4210.495372757982
    247 - cassie, walsall, joker, episode, gay,1140.2446390329778
    436 - württemberg, castle, lex, luthor, century,470.9644377379244


## Results with maxIter = 50
