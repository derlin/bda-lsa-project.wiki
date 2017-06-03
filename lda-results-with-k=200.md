## Creating the model

We used the whole wikipedia dataset (57.5 GB, see [datasets](datasets)). The model creation and parameters are the same as described [here](lda-results) with `maxIter=50`, except for the parameter `k`. The number of topics is here `200`. In summary:

_Parameters_:

- number of documents: 4'703'192
- vocabulary size: 20'000
- number of topics: k = 200
- maxIter = 50

It took _2h12_ to execute (against more than _5h_ with `k=1'000`).

## Results

#### The topics

All the topics, described with 5 terms, is available in csv format in [`other/topics-200-lda-maxIter50.csv`](/derlin/bda-lsa-project/blob/master/other/topics-200-lda-maxIter20.csv).

At first sight, most of them make perfect sense.

### Some queries

top topics for term "Batman": 

    q.topTopicsForTerm(data.termIds.indexOf("batman")).
       map(t => s"${t._2} - ${topics(t._2)}, ${t._1}").mkString("\n")

This gives:

    140 - green, big, clark, baker, wayne, 291147.93959903804
    130 - episode, series, voice, television, show, 0.04391746100853449
    176 - dublin, irish, marvel, hero, cork, 0.03481843129685808
    136 - comic, dead, moon, hope, adventure, 0.02365134447826069
    73 - dark, magic, eye, dragon, ghost, 0.02253632359989645
    29 - game, character, player, release, version, 0.022398469953310376

Here, we see that only the first topic makes sense for LDA, while other have a very small score. The term has been attributed to one topic only. Also, we don't see exactly what `green` has to do with batman, but remember that we have only 200 topics. So it is possible that the cluster 140 is all about super heroes, with green being for Hulk and green lantern.

To validate this assumption, let's see the 100 top terms for topic 140:

    green, big, clark, baker, wayne, batman, kent, lock, guy, superman, bennett, flash, giant, wonder, blake, martha, quinn, lantern, slalom, hal, lois, pipe, comics, brave, justice, joker, atkinson, save, gotham, titans, wally, metropolis, lex, alec, watt, liz, lindsey, mitch, robin, shelton, bruce, unlimited, freeze, infinite, appear, granville, luthor, arkham, red, housemate, jeremiah, maguire, lana, cyborg, villain, guardians, pryor, dyson, crossover, heard, new, chill, evict, ucl, rouse, lobo, vol, toro, crisis, doomsday, finest, teen, barefoot, city, issue, adventures, eviction, comic, files, dent, feature, power, super, combo, shrink, returns, superhero, arrow, evanston, phantom, world, conduit, league, version, bane, scarecrow, later, amp, dick, ring

Here, many words are linked to the super heroes universe: `comics, superman, flash, gotham, titans, luthor, superhero`, etc. ==> topic 140 is better described as _the superhero universe_ !

