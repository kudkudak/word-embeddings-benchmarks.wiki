## Functionalities

Package is really a set of scripts

Idea: all files work either as function or script

Basic (`data`)

* load_embedding(file, format)

* get_<nazwa>() # will download

Evaluation (`evaluate`)

* evaluate_all(embedding) # Can take long, list of pandas dataframes

* get_all_results(embedding) # Will just fetch pandas dataframe + extras

* get_results(embedding, task_name)

* evaluate(embedding, task_name)

Piece your own evaluation (`evaluate`)

* MostSimilarWordPredictor
* AnalogySolver
* SimilarityScorer

Contribute:

* Easy add embedding via PR

Extrinsic evaluation (`sentiment`, but first `evaluate`): 

* Extrinstic from: http://www.cs.cmu.edu/~ytsvetko/papers/qvec.pdf

* Sentiment evaluation (Stanford Treebank + IMDB review dataset). 
    * logreg
    * CNN


Knowledge:

* Utilities for working with knowledge, not sure here


## Representation comparison package:

- Word analogies:
    - WordRep - supersets Mikolov (wordrep paper)
    - Mikolov subset
        - ansyn
        - ansem
        - an
- Word similarity in general (both Evaluation methods and Don’t count have this categorization of tasks)
    - relatedness
        - ws WordSim353 Finkelstein (Baroni)
        - wss WordSim353-Similarity
        - wsr Human rate similarity. WordSim353-Relatedness subsetted  Agirre (Levy, Baroni).
        - men: 1000 word pairs by Bruni et al. (2014)  (Baroni, Levy improving)
    - similarity:
        - Mechanical Turk dataset;* Luong (Levy improving)
        - Hill et al.’s (2014) SimLex-999 dataset (Levy improving)
        - Rare Words dataset;* Luong (Levy imporving)
    - synonyms
        - toefl: 80 multiple-choice questions with 4 synonym candidates (Landauer & Dumais, 1997).
    - categorization
        - ap: 402 concepts in 21 categories (Almuhareb, 2006)
        - esslli: 44 concepts in 6 categories (Baroni et al., 2008)
        - battig: 83 concepts in 10 categories (Baroni et al., 2010)
    - selectional preferences: Using some examples, the system needs to decide how likely a noun is to be a subject or object for a specific verb.
        - up: 221 word pairs (Pado, 2007)
        - mcrae: 100 noun-verb pairs (McRae et al., 1998)
- Extrinstic (down the line performance)
    - Stanford Sentiment Treebank dataset (Mikolov Paragraph Vector, 2013 Socher). Can we add CNN?
    - IMDB Review Dataset (http://lebret.ch/wp-content/uploads/2013/12/nips2013.pdf, http://ai.stanford.edu/~amaas//papers/wvSent_acl2011.pdf)
    - Named Entity Recognition (NER) (http://lebret.ch/wp-content/uploads/2013/12/nips2013.pdf)

Suggested word embeddings:
Embeddings:

- Paragram-SL999 - not sure? - http://ttic.uchicago.edu/~wieting/
- CBOW/SG - simple paradygmatic https://code.google.com/p/word2vec/
- NNSE - simple paradygmatic (http://www.cs.cmu.edu/~bmurphy/NNSE/)
- GLoVe - simple paradygmatic http://nlp.stanford.edu/projects/glove/
- NDWV (non disttributional) http://arxiv.org/pdf/1506.05230.pdf, https://github.com/mfaruqui/non-distributional
- HDC/PDC (syn + par) - state of the art? http://ofey.me/projects/wordrep/
- NTM based (http://arxiv.org/pdf/1504.00548v3.pdf F.Hill https://www.cl.cam.ac.uk/~fh295/TEmbz.tar.gz