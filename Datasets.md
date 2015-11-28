Next: 
 * http://www.ims.uni-stuttgart.de/forschung/ressourcen/lexika/analogies_ims/analogies.en.html
 * Sentence embedding tasks (quite interesting for word embeddings), for instance Microsoft Paragraph dataset
 * SemEval 2010-2015 tasks


# WORD ANALOGY

## EN-WORDREP

 * Description: This dataset can be thought to be just an enlarged version of the Google dataset with around 260 mln of pairs.
 * Language: English
 * Url: http://research.microsoft.com/en-us/um/beijing/events/kpdltm2014/Program.htm
 * BibTex: @article{gao2014wordrep,
      title={Wordrep: A benchmark for research on learning word representations},
      author={Gao, Bin and Bian, Jiang and Liu, Tie-Yan},
      journal={arXiv preprint arXiv:1407.1640},
      year={2014}
    }


## EN-AN-MSR

* Type: analogy, analogy syntactic
* Language: english
* File: myz_naacl13_test_set.tgz
* Url: http://research.microsoft.com/en-us/projects/rnn/
* Description: 8000 analogy question testing. Authors description: "more precisely, we
    tagged 267M words of newspaper text with Treebank POS tags (Marcus et al., 1993). We then
    selected 100 of the most frequent comparative adjectives
    (words labeled JJR); 100 of the most frequent
    plural nouns (NNS); 100 of the most frequent possessive
    nouns (NN POS); and 100 of the most frequent
    base form verbs (VB). We then systematically
    generated analogy questions by randomly matching
    each of the 100 words with 5 other words from the
    same category, and creating variants."

    
## EN-AN-GOOGLE

* Type: analogy semantic, analogy syntactic
* Language: english
* File: questions-words.txt
* Url: https://code.google.com/p/word2vec/source/browse/
* Description: 19,544 analogy questions, divided into approximately 9000 semantic and 10500 syntactic analogy questions.
* BibTex: @inproceedings{mikolov2013distributed,
  title={Distributed representations of words and phrases and their compositionality},
  author={Mikolov, Tomas and Sutskever, Ilya and Chen, Kai and Corrado, Greg S and Dean, Jeff},
  booktitle={Advances in neural information processing systems},
  pages={3111--3119},
  year={2013}
}

    
    
## EN-AN-SEMEVAL-2

* Type: analogy semantic, analogy
* Language: english
* Url: https://sites.google.com/site/semeval2012task2/home
* Citation: Measuring degrees of relational similarity. In *SEM 2012: The First Joint Conference on Lexical and Computational Semantics (SemEval 2012)
* File: SemEval2012.zip
* Description: The task is, given two pairs of words, A:B and C:D, determine the degree to which the semantic relations between A and B are similar to those between C and D. Unlike the more familiar task of semantic relation identification, which assigns each word pair to a discrete semantic relation class, this task recognizes the continuous range of degrees of relational similarity. The challenge is to determine the degrees of relational similarity between a given reference word pair and a variety of other pairs, mostly in the same general semantic relation class as the reference pair.
    
Several open questions regarding predict vectors remain. In this paper, we focus on two shortcomings
of previous analyses. First, the analogies in the “syntactic” and “semantic” benchmark datasets by
Mikolov et al. (2013) in fact cover mostly morpho-syntactic relations – even in the semantic category.
Consequently, it is still unknown to what extent predict vector spaces encode deep semantic relatedness,
such as paradigmatic relations

# WORD CATEGORIZATION

## EN-ESSLI-1a
  * Type: categorization
  * Language: english
  * File: concnouns.categorization.dataset.txt
  * Url: http://wordspace.collocations.de/doku.php/data:esslli2008:concrete_nouns_categorization
  * Description: he goal of the sub-task is to group concrete nouns into semantic categories.

The data set consists of 44 concrete nouns, belonging to 6 semantic categories (four animates and two inanimates). The nouns are included in the feature norms described in McRae et al. (2005) (cf. Task3).

## EN-ESSLI-2b
  * Type: categorization
  * Language: english
  * File: concabst.dataset.txt.gz
  * Url: http://wordspace.collocations.de/doku.php/data:esslli2008:abstract_concrete_nouns_discrimination
  * Description: The data set consists of 40 nouns extracted from the MRC Psycholinguistic Database, with ratings by human subjects on the concreteness scale. The nouns have been classified into three classes: HI, LO and ME being highly, low and medium abstract nouns.
  
## EN-ESSLI-2c
  * Type: categorization
  * Language: english
  * File: verb.categorization.dataset.txt.gz
  * Url: http://wordspace.collocations.de/doku.php/data:esslli2008:verb_categorization
  * Descirption: The goal of the sub-task is to group verbs into semantic categories.
The data set consists of 45 verbs, belonging to 9 semantic classes. The classification scheme is inspired by P. Vinson & G. Vigliocco (2007), “Semantic Feature Production Norms for a Large Set of Objects and Events”, Behavior Research Methods, which in turn closely follows the classification proposed in Levin (1993).
The data set consists of 44 concrete nouns, belonging to 6 semantic categories (four animates and two inanimates). The nouns are included in the feature norms described in McRae et al. (2005) 

##  EN-BATTIG
  * Type: categorization
  * Language: english
  * File: en-batting.txt (TODO: construct from arcive)
  * Url: http://clic.cimec.unitn.it/strudel/
  * BibTex: Strudel: A corpus-based semantic model based on properties and types
  * Description: We constructed a test set of 10 common concrete categories extracted from the norms of
        Van Overschelde, Rawson, and Dunlosky (2004). For each superordinate category, we
        selected up to 10 concepts, as ordered by typicality rating according to the norms, and that
        were also attested in our concept list and in the McRae norms. The resulting test set contains
        the following 83 concepts
        (land) mammals: dog, elephant, cat, cow, lion, pig, horse, bear, tiger, deer
        birds: robin, sparrow, pigeon, chicken, eagle, duck, owl, penguin, hawk, crow
        fish: cod, goldfish, minnow, salmon, trout, tuna
        vegetables: broccoli, spinach, lettuce, potato, onion, carrot, cucumber, peas, celery, beans
        fruit: apple, orange, grape, peach, strawberry, plum, grapefruit
        trees: oak, pine, birch, cedar
        vehicles: boat, car, ship, truck, motorcycle, helicopter, bus, aeroplane, train, bicycle
        clothes: shirt, pants, socks, jacket, sweater, bra, skirt, coat, dress, blouse
        tools: screwdriver, hammer, chisel, wrench, sandpaper, pliers
        kitchenware: cup, bowl, spoon, pan, pot, blender, ladle, strainer, colander

## EN-BLESS
    * Type: categorization
    * Url: https://sites.google.com/site/geometricalmodels/shared-evaluation and https://github.com/spyysalo/wvlib/tree/master/word-classes/BLESS-classes
    * Description: Data set includes 200 concrete nouns (100 animate and 100 inanimate nouns) from different classes (e.g., tools, clothing, vehicles, animals, etc.). 
    * File: EN-BLESS.txt (TODO: construct)
    * BibTex: @inproceedings{baroni2011we,
      title={How we BLESSed distributional semantic evaluation},
      author={Baroni, Marco and Lenci, Alessandro},
      booktitle={Proceedings of the GEMS 2011 Workshop on GEometrical Models of Natural Language Semantics},
      pages={1--10},
      year={2011},
      organization={Association for Computational Linguistics}
    }
    * Language: english


## EN-AP
    * Type: categorization
    * Language: english
    * File: EN-AP.txt (TODO: construct)
    * URL: http://csjarchive.cogsci.rpi.edu/Proceedings/2005/docs/p103.pdf
    * Description: Our goal was to create a dataset balanced with respect to
        three factors: class type, frequency, and ambiguity.
        First of all, we aimed to include one class of nouns for
        each of the 21 unique beginners of the WordNet noun
        hierarchy4
        . We chose subclasses for each of these 21
        beginners that would represent a reasonably natural cluster:
        e.g., the hyponym social occasion for the unique beginner
        event. From each such class, we selected between 13 and 21
        nouns to be representative concepts for the class (e.g.,
        ceremony, feast, and graduation for the class social
        occasion).
        Secondly, we aimed to include about 1/3 high frequency
        nouns, 1/3 medium frequency, and 1/3 low frequency. Noun
        frequencies where estimated using the British National
        Corpus. We considered as highly frequent those nouns with
        frequency 1,000 or more; as medium frequent the nouns
        with between 1,000 and 100 occurrences; and those between
        100 and 5 as low frequent.
        Thirdly, we wanted the dataset to be balanced as to
        ambiguity, estimated on the basis of the number of senses in
        WordNet. Nouns with 4 or more senses were considered
        highly ambiguous; nouns with 2 or 3 senses medium
        ambiguous; and nouns with a single sense as not ambiguous. 
    * BibTex: @inproceedings{almuhareb2005concept,
          title={Concept learning and categorization from the web},
          author={Almuhareb, Abdulrahman and Poesio, Massimo},
          booktitle={Proc. of CogSci},
          year={2005}
        }

# WORD SIMILARITY

Both attributional similarity and relatedness

Datasets: http://www.aclweb.org/aclwiki/index.php?title=Similarity_(State_of_the_art)

## EN-MEN:
 * Type: attributional similarity, relatedness
 * Language: english
 * Data: http://clic.cimec.unitn.it/~elia.bruni/MEN.html
 * BibTex: """
 @inproceedings{Finkelstein:2001:PSC:371920.372094,
 author = {Finkelstein, Lev and Gabrilovich, Evgeniy and Matias, Yossi and Rivlin, Ehud and Solan, Zach and Wolfman, Gadi and Ruppin, Eytan},
 title = {Placing Search in Context: The Concept Revisited},
 booktitle = {Proceedings of the 10th International Conference on World Wide Web},
 series = {WWW '01},
 year = {2001},
 isbn = {1-58113-348-0},
 location = {Hong Kong, Hong Kong},
 pages = {406--414},
 numpages = {9},
 url = {http://doi.acm.org/10.1145/371920.372094},
 doi = {10.1145/371920.372094},
 acmid = {372094},
 publisher = {ACM},
 address = {New York, NY, USA},
 keywords = {context, invisible web, search, semantic processing, statistical natural language processing},
} 
"""
 * Description: The MEN Test Collection contains two sets of English word pairs (one for training and one for testing) together with human-assigned similarity judgments, obtained by crowdsourcing using Amazon Mechanical Turk via the CrowdFlower interface. The collection can be used to train and/or test computer algorithms implementing semantic similarity and relatedness measures. 
 
## EN-WS353:
 * Type: similarity
 * Language: english
 * BibTex: """
 @inproceedings{Finkelstein:2001:PSC:371920.372094,
 author = {Finkelstein, Lev and Gabrilovich, Evgeniy and Matias, Yossi and Rivlin, Ehud and Solan, Zach and Wolfman, Gadi and Ruppin, Eytan},
 title = {Placing Search in Context: The Concept Revisited},
 booktitle = {Proceedings of the 10th International Conference on World Wide Web},
 series = {WWW '01},
 year = {2001},
 isbn = {1-58113-348-0},
 location = {Hong Kong, Hong Kong},
 pages = {406--414},
 numpages = {9},
 url = {http://doi.acm.org/10.1145/371920.372094},
 doi = {10.1145/371920.372094},
 acmid = {372094},
 publisher = {ACM},
 address = {New York, NY, USA},
 keywords = {context, invisible web, search, semantic processing, statistical natural language processing},
} 

## EN-WSR-353
* Language: English
* File: ws353simrel.tar.gz
* Type: relatedness
* Url: http://alfonseca.org/eng/research/wordsim353.html
* Bibtex: @inproceedings{Agirre:2009:SSR:1620754.1620758,
 author = {Agirre, Eneko and Alfonseca, Enrique and Hall, Keith and Kravalova, Jana and Pa\c{s}ca, Marius and Soroa, Aitor},
 title = {A Study on Similarity and Relatedness Using Distributional and WordNet-based Approaches},
 booktitle = {Proceedings of Human Language Technologies: The 2009 Annual Conference of the North American Chapter of the Association for Computational Linguistics},
 series = {NAACL '09},
 year = {2009},
 isbn = {978-1-932432-41-1},
 location = {Boulder, Colorado},
 pages = {19--27},
 numpages = {9},
 url = {http://dl.acm.org/citation.cfm?id=1620754.1620758},
 acmid = {1620758},
 publisher = {Association for Computational Linguistics},
 address = {Stroudsburg, PA, USA},
} 

## EN-WSS-353
* Language: English
* File: ws353simrel.tar.gz
* Type: attributional similarity
* Url: http://alfonseca.org/eng/research/wordsim353.html
* Bibtex: @inproceedings{Agirre:2009:SSR:1620754.1620758,
 author = {Agirre, Eneko and Alfonseca, Enrique and Hall, Keith and Kravalova, Jana and Pa\c{s}ca, Marius and Soroa, Aitor},
 title = {A Study on Similarity and Relatedness Using Distributional and WordNet-based Approaches},
 booktitle = {Proceedings of Human Language Technologies: The 2009 Annual Conference of the North American Chapter of the Association for Computational Linguistics},
 series = {NAACL '09},
 year = {2009},
 isbn = {978-1-932432-41-1},
 location = {Boulder, Colorado},
 pages = {19--27},
 numpages = {9},
 url = {http://dl.acm.org/citation.cfm?id=1620754.1620758},
 acmid = {1620758},
 publisher = {Association for Computational Linguistics},
 address = {Stroudsburg, PA, USA},
} 

## EN-MTURK
 * Type: attributional similarity, relatedness
 * Bibtex: @inproceedings{Radinsky:2011:WTC:1963405.1963455,
 author = {Radinsky, Kira and Agichtein, Eugene and Gabrilovich, Evgeniy and Markovitch, Shaul},
 title = {A Word at a Time: Computing Word Relatedness Using Temporal Semantic Analysis},
 booktitle = {Proceedings of the 20th International Conference on World Wide Web},
 series = {WWW '11},
 year = {2011},
 isbn = {978-1-4503-0632-4},
 location = {Hyderabad, India},
 pages = {337--346},
 numpages = {10},
 url = {http://doi.acm.org/10.1145/1963405.1963455},
 doi = {10.1145/1963405.1963455},
 acmid = {1963455},
 publisher = {ACM},
 address = {New York, NY, USA},
 keywords = {semantic analysis, semantic similarity, temporal dynamics, temporal semantics, word relatedness},
} 

 * Description: Human labeled examples of word semantic relatedness. The data pairs were generated using an algorithm as described in the paper by [K. Radinsky, E. Agichtein, E. Gabrilovich, S. Markovitch.]. Each pair of words was evaluated by 10 people on a scale of 1-5. 
 * Url: http://tx.technion.ac.il/~kirar/Datasets.html
 * File: Mtruk.csv
 * Language: English
 
## EN-RW
 * Type: attributional similarity
 * Bibtex: @MISC{Luong_betterword,
    author = {Minh-thang Luong and Richard Socher and Christopher D. Manning},
    title = {Better Word Representations with Recursive Neural Networks for Morphology},
    year = {}
}
 * Description: 2034 word pairs that are relatively rare with human similarity scores. Rare word selection: our choices of rare words
(word1) are based on their frequencies – based on
five bins (5, 10], (10, 100], (100, 1000], (1000,
10000], and the affixes they possess. To create a
diverse set of candidates, we randomly select 15
words for each configuration (a frequency bin, an
affix). At the scale of Wikipedia, a word with
frequency of 1-5 is most likely a junk word, and
even restricted to words with frequencies above
five, there are still many non-English words. To
counter such problems, each word selected is required
to have a non-zero number of synsets in
WordNet(Miller, 1995).
 * Url: http://www-nlp.stanford.edu/~lmthang/morphoNLM/
 * File: rw.txt
 * Language: English

## Simlext999
 * Type: attributional similarity
 * File: EN-SIM999.txt
 * Url: http://www.cl.cam.ac.uk/~fh295/simlex.html
 * Description: SimLex-999 is a gold standard resource for the evaluation of models that learn the meaning of words and concepts. SimLex-999 provides a way of measuring how well models capture similarity, rather than relatedness or association. The scores in SimLex-999 therefore differ from other well-known evaluation datasets such as WordSim-353 (Finkelstein et al. 2002). The following two example pairs illustrate the difference - note that clothes are not similar to closets (different materials, function etc.), even though they are very much related:
 * BibTex: @article{hill2014simlex,
  title={Simlex-999: Evaluating semantic models with (genuine) similarity estimation},
  author={Hill, Felix and Reichart, Roi and Korhonen, Anna},
  journal={arXiv preprint arXiv:1408.3456},
  year={2014}
}

## Multi-Simlex999
 * Type: attributional similarity, multilingual
 * File: MultilingualSimLex999Data.zip
 * Url: http://technion.ac.il/~ira.leviant/MultilingualVSMdata.html
 * Multilingual SimLex999 resource consists of translations of the SimLex999 word similarity data set to three languages: German, Italian and Russian. Each of the translated datasets is scored by 13 human judges (crowdworkers) - all fluent speakers of its language. For consistency, we also collected human judgments for the original English corpus according to the same protocol applied to the other languages.
This dataset allows to explore the impact of the "judgement language" (the language in which word pairs are presented to the human judges) on the resulted similarity scores and to evaluate vector space models on a truly multilingual setup (i.e. when both the training and the test data are multilingual). 

