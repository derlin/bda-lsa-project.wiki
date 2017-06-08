## Creating the model

We used the whole wikipedia dataset (57.5 GB, see [datasets](datasets)). The model creation and parameters are the same as described [here](lda-results-with-k=200-(mllib)), except that this time, _we used ml instead of mllib_. In summary:

_Parameters_:

- number of documents: 4'703'192
- vocabulary size: 20'000
- number of topics: k = 200
- maxIter = ~~10~~, 50, 80 !

With 50 iterations, it took _1h27_ with ml and more than _5h_ with mllib.

__==> ml is much faster than its old counterpart !!__ 

## MaxIters

In a first run, we made a mistake and ran it with maximum 10 iterations. It was very quick (about 1h), but the results where really bad :(. Here is an extract of the topics found:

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

We then rerun it, this time with `maxIter=80` (it took _2h13_ to finish) and with `maxIter=50` (it took _1h27_). 

## Results

#### The topics with maxIters 80

With 80 iterations, the results seem interesting. Indeed, most of them make sense:


    0, animal, bird, wild, male, egg
    1, dance, earth, universe, ballet, robot
    2, street, store, avenue, shop, location
    3, smith, martin, page, wilson, allen
    4, theatre, festival, opera, perform, performance
    5, theory, idea, concept, philosophy, argue
    6, manchester, birmingham, cap, yorkshire, leeds
    7, god, spirit, religion, soul, buddhist
    8, london, england, royal, memorial, cemetery
    9, book, isbn, novel, write, story
    10, brazil, brazilian, metropolitan, designer, barbara
    11, engine, arm, use, design, type
    12, space, sun, edge, star, graph
    13, experience, suggest, human, finnish, relationship
    14, edition, volume, print, copy, manuscript
    15, york, new, columbia, frank, miller

The whole list is available in [`other/topics-200-mllda-maxIter80.csv`](../blob/master/other/topics-200-mllda-maxIter80.csv).

#### The topics with maxIters 50

At first sight, the topics don't seem to match the ones found with mllib and the same parameters. Giving them a closer look, some topics might seem really close:

"software": 

    mllib: 91, datum, software, user, code, use
    ml:    36, user, online, web, software, internet

"music": 

    mllib: 94,  music, producer, top, song, hot
    mllib: 157, music, guitar, vocal, bass, piano
    ml:    76,  music, orchestra, opera, piano, jazz
    ml:    124, album, song, release, chart, music

In all those examples, the ml topics seem better at describing the underlying topic with words.

The whole list is available in [`other/topics-200-mllda-maxIter50.csv`](../blob/master/other/topics-200-mllda-maxIter50.csv).

#### Some queries

As with mllib, let's get the top topics for term "batman": 

    159 - network, launch, service, mobile, limited, 286735.949804223
    115 - vol, row, comics, marvel, comic, 4410.9926879093655
    73 - episode, series, character, voice, show, 0.17015225638865533
    8 - kill, death, find, escape, dead, 0.11629134029379477

Here, results are strange. The most pertinent topic is related to computer and technologies, while the "superhero" topic comes second... This is worse than the mllib result !

top topics for term "computer":

    151, card, scout, memory, computer, device, 302303.8753921035
    72, system, information, datum, access, tool, 244062.2388044791
    47, college, university, science, engineering, student, 165123.57174622754
    36, user, online, web, software, internet, 158034.63035305514
    166, space, set, element, ring, function, 13466.06624337648
    189, game, player, release, character, version, 11495.376558072285
    46, school, student, education, grade, teacher, 8989.334098034138
    13, signal, edge, frequency, use, graph, 8467.577648244318
    74, reference, source, object, google, traditional, 1041.674809011646
    58, earth, moon, mass, space, planet, 141.7113848250631
    93, claim, action, case, robot, copyright, 52.013918326916766
    96, program, child, education, basic, skill, 3.1691860441246806

Here, results are more coherent. We also see that many topics concern computer science and technologies. 

top documents for topic `189, game, player, release, character, version`:

