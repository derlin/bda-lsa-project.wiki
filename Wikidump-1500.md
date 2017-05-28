# Preprocessing

To process our wikidump, we first have to (a) convert the xml into plain text, (b) tokenize, remove stopwords and lemmatize the content of each article, (c) run the TF-IDF algorithm to get the relative frequency of each word.

To convert the XML into text, we ran our `XmlToParquetWriter`. Part b uses the Stanford NLP utilities, more specifically the _spark-nlp_ library.

The creation of the TF-IDF (part c) if more tricky, since it assumes we know how many words we want in our dictionary (see `CountVectorizer.setVocabSize(numTerms)` method). So we first ran some analysis on our dataset.

# Terms analysis

The scala script `spark-shell-scripts/preprocessing-analysis.scala` contains the code we used to grasp the content of our articles. The README in `src/main/scala/bda/lsa/preprocessing` explains some of the results.

After tokenisation/lemmatisation/filtering, the whole corpus contains __70'638__ unique words. Some are redundants, for example `route` and `routes`, other are chinese or non-english words. The most frequent ones are:

    use	8092
    woman	7834
    also	7352
    one	6610
    people	4942

Most words are not frequent at all. The median is 2:

| stat   | value       |
|--------|-------------|
| count  | 70638       |
| min    | 1           |
| max    | 8092        |
| avg    | 20.64172259 |
| median | 2           |

The next table is more expressive, showing that about half of the terms appear only once:

|          | count  | percent |
|----------|--------|---------|
| equals 1 | 34'584 | 49%     |
| > 10     | 11'141 | 16%     |
| > 50     | 4'106  | 6%      |
| > 100    | 2'476  | 4%      |
| > 1000   | 221    | 0%      |

