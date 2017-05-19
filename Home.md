Results of different publicly available embeddings calculated using this [script](https://github.com/kudkudak/word-embeddings-benchmarks/blob/dev/scripts/evaluate_embeddings.py). 

* Rows are sorted by summed ranking for each benchmark.

* In case word is missing from embedding random vector is used. More principled way would be calculating intersection of vocabularies beforehand

* Embeddings were trained on different corpuses (however most of them on some version of wikipedia dump with various preprocessing), this page doesn't claim to be any sort of serious benchmark of word embeddings. Please see for instance this [paper](https://levyomer.files.wordpress.com/2015/03/improving-distributional-similarity-tacl-2015.pdf) by O. Levy et al. for a thorough exploratory analysis.

* There are no good skip-gram or CBOW embeddings available online. I will include results once I train them myself.

Sources of embeddings:
* [GloVe](http://nlp.stanford.edu/projects/glove/)
* [HDC & PDC](http://ofey.me/projects/wordrep/)
* [NMT](https://www.cl.cam.ac.uk/~fh295/)
* [SG Google News](https://code.google.com/p/word2vec/)
* [LexVec](https://github.com/alexandres/lexvec)

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>MEN</th>
      <th>MTurk</th>
      <th>RG65</th>
      <th>RW</th>
      <th>SimLex999</th>
      <th>WS353</th>
      <th>WS353R</th>
      <th>WS353S</th>
      <th>Google</th>
      <th>MSR</th>
      <th>SemEval2012_2</th>
      <th>AP</th>
      <th>BLESS</th>
      <th>Battig</th>
      <th>ESSLI_1a</th>
      <th>ESSLI_2b</th>
      <th>ESSLI_2c</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>PDC dim=300</th>
      <td><b> 0.773 </b></td>
      <td><b> 0.672 </b></td>
      <td><b> 0.790 </b></td>
      <td><b> 0.455 </b></td>
      <td><b> 0.427 </b></td>
      <td><b> 0.721 </b></td>
      <td><b> 0.641 </b></td>
      <td><b> 0.789 </b></td>
      <td><b> 0.748 </b></td>
      <td><b> 0.596 </b></td>
      <td><b> 0.290 </b></td>
      <td><b> 0.639 </b></td>
      <td><b> 0.805 </b></td>
      <td><b> 0.431 </b></td>
      <td><b> 0.773 </b></td>
      <td><b> 0.725 </b></td>
      <td><b> 0.644 </b></td>
    </tr>
    <tr>
      <th>HDC dim=300</th>
      <td>0.760</td>
      <td>0.655</td>
      <td>0.806</td>
      <td>0.438</td>
      <td>0.407</td>
      <td>0.677</td>
      <td>0.581</td>
      <td>0.787</td>
      <td>0.731</td>
      <td>0.564</td>
      <td>0.293</td>
      <td>0.632</td>
      <td>0.815</td>
      <td>0.432</td>
      <td><b> 0.773 </b></td>
      <td>0.750</td>
      <td><b> 0.644 </b></td>
    </tr>
    <tr>
      <th>SG GoogleNews (word2vec)</th>
      <td>0.741</td>
      <td>0.670</td>
      <td>0.761</td>
      <td>0.471</td>
      <td>0.442</td>
      <td>0.700</td>
      <td>0.635</td>
      <td>0.772</td>
      <td>0.402</td>
      <td>0.712</td>
      <td>0.335</td>
      <td>0.649</td>
      <td>0.795</td>
      <td>0.406</td>
      <td>0.750</td>
      <td>0.800</td>
      <td><b> 0.644 </b></td>
    </tr>
    <tr>
      <th>PDC dim=100</th>
      <td>0.755</td>
      <td>0.710</td>
      <td>0.774</td>
      <td>0.421</td>
      <td>0.361</td>
      <td>0.690</td>
      <td>0.606</td>
      <td>0.779</td>
      <td>0.704</td>
      <td>0.543</td>
      <td>0.280</td>
      <td>0.632</td>
      <td>0.760</td>
      <td>0.431</td>
      <td>0.727</td>
      <td>0.750</td>
      <td>0.622</td>
    </tr>
    <tr>
      <th>GloVe dim=300 corpus=common-crawl-42B</th>
      <td>0.736</td>
      <td>0.645</td>
      <td>0.817</td>
      <td>0.376</td>
      <td>0.374</td>
      <td>0.553</td>
      <td>0.473</td>
      <td>0.669</td>
      <td>0.750</td>
      <td>0.702</td>
      <td>0.306</td>
      <td>0.622</td>
      <td>0.785</td>
      <td>0.451</td>
      <td>0.795</td>
      <td>0.750</td>
      <td>0.578</td>
    </tr>
    <tr>
      <th>GloVe dim=300 corpus=wiki-6B</th>
      <td>0.737</td>
      <td>0.633</td>
      <td>0.770</td>
      <td>0.359</td>
      <td>0.371</td>
      <td>0.522</td>
      <td>0.446</td>
      <td>0.653</td>
      <td>0.718</td>
      <td>0.616</td>
      <td>0.280</td>
      <td>0.637</td>
      <td>0.820</td>
      <td>0.410</td>
      <td><b> 0.773 </b></td>
      <td>0.825</td>
      <td><b> 0.644 </b></td>
    </tr>
    <tr>
      <th>HDC dim=100</th>
      <td>0.738</td>
      <td>0.648</td>
      <td>0.804</td>
      <td>0.388</td>
      <td>0.324</td>
      <td>0.617</td>
      <td>0.523</td>
      <td>0.753</td>
      <td>0.667</td>
      <td>0.497</td>
      <td>0.260</td>
      <td>0.619</td>
      <td>0.825</td>
      <td>0.432</td>
      <td><b> 0.773 </b></td>
      <td>0.750</td>
      <td>0.622</td>
    </tr>
    <tr>
      <th>GloVe dim=200 corpus=wiki-6B</th>
      <td>0.710</td>
      <td>0.620</td>
      <td>0.713</td>
      <td>0.331</td>
      <td>0.340</td>
      <td>0.489</td>
      <td>0.418</td>
      <td>0.615</td>
      <td>0.698</td>
      <td>0.596</td>
      <td>0.274</td>
      <td>0.634</td>
      <td>0.810</td>
      <td>0.423</td>
      <td><b> 0.773 </b></td>
      <td><b> 0.725 </b></td>
      <td>0.622</td>
    </tr>
    <tr>
      <th>PDC dim=50</th>
      <td>0.720</td>
      <td>0.700</td>
      <td>0.763</td>
      <td>0.390</td>
      <td>0.309</td>
      <td>0.637</td>
      <td>0.543</td>
      <td>0.741</td>
      <td>0.579</td>
      <td>0.369</td>
      <td>0.241</td>
      <td>0.617</td>
      <td>0.760</td>
      <td>0.426</td>
      <td>0.682</td>
      <td>0.750</td>
      <td>0.556</td>
    </tr>
    <tr>
      <th>GloVe dim=100 corpus=wiki-6B</th>
      <td>0.681</td>
      <td>0.619</td>
      <td>0.676</td>
      <td>0.310</td>
      <td>0.298</td>
      <td>0.451</td>
      <td>0.380</td>
      <td>0.587</td>
      <td>0.632</td>
      <td>0.551</td>
      <td>0.279</td>
      <td>0.644</td>
      <td>0.780</td>
      <td>0.435</td>
      <td>0.705</td>
      <td>0.750</td>
      <td><b> 0.644 </b></td>
    </tr>
    <tr>
      <th>HDC dim=50</th>
      <td>0.708</td>
      <td>0.649</td>
      <td>0.723</td>
      <td>0.361</td>
      <td>0.281</td>
      <td>0.575</td>
      <td>0.472</td>
      <td>0.713</td>
      <td>0.534</td>
      <td>0.347</td>
      <td>0.243</td>
      <td>0.555</td>
      <td>0.730</td>
      <td>0.429</td>
      <td>0.705</td>
      <td>0.775</td>
      <td>0.578</td>
    </tr>
    <tr>
      <th>GloVe dim=50 corpus=wiki-6B</th>
      <td>0.652</td>
      <td>0.619</td>
      <td>0.595</td>
      <td>0.285</td>
      <td>0.265</td>
      <td>0.419</td>
      <td>0.348</td>
      <td>0.554</td>
      <td>0.462</td>
      <td>0.356</td>
      <td>0.251</td>
      <td>0.634</td>
      <td>0.725</td>
      <td>0.391</td>
      <td><b> 0.773 </b></td>
      <td>0.750</td>
      <td>0.600</td>
    </tr>
    <tr>
      <th>GloVe dim=200 corpus=twitter-27B</th>
      <td>0.594</td>
      <td>0.555</td>
      <td>0.698</td>
      <td>0.197</td>
      <td>0.130</td>
      <td>0.451</td>
      <td>0.373</td>
      <td>0.590</td>
      <td>0.534</td>
      <td>0.503</td>
      <td>0.246</td>
      <td>0.515</td>
      <td>0.690</td>
      <td>0.326</td>
      <td><b> 0.773 </b></td>
      <td>0.700</td>
      <td>0.578</td>
    </tr>
    <tr>
      <th>NMT which=FR</th>
      <td>0.492</td>
      <td>0.464</td>
      <td>0.590</td>
      <td>0.301</td>
      <td>0.460</td>
      <td>0.488</td>
      <td>0.444</td>
      <td>0.572</td>
      <td>0.212</td>
      <td>0.434</td>
      <td>0.251</td>
      <td>0.420</td>
      <td>0.445</td>
      <td>0.165</td>
      <td>0.568</td>
      <td>0.700</td>
      <td><b> 0.644 </b></td>
    </tr>
    <tr>
      <th>GloVe dim=100 corpus=twitter-27B</th>
      <td>0.577</td>
      <td>0.559</td>
      <td>0.677</td>
      <td>0.210</td>
      <td>0.122</td>
      <td>0.442</td>
      <td>0.364</td>
      <td>0.592</td>
      <td>0.429</td>
      <td>0.428</td>
      <td>0.250</td>
      <td>0.500</td>
      <td>0.675</td>
      <td>0.315</td>
      <td>0.727</td>
      <td>0.675</td>
      <td>0.600</td>
    </tr>
    <tr>
      <th>NMT which=DE</th>
      <td>0.492</td>
      <td>0.464</td>
      <td>0.590</td>
      <td>0.301</td>
      <td>0.460</td>
      <td>0.488</td>
      <td>0.444</td>
      <td>0.572</td>
      <td>0.212</td>
      <td>0.434</td>
      <td>0.251</td>
      <td>0.415</td>
      <td>0.445</td>
      <td>0.165</td>
      <td>0.568</td>
      <td>0.700</td>
      <td>0.622</td>
    </tr>
    <tr>
      <th>GloVe dim=50 corpus=twitter-27B</th>
      <td>0.531</td>
      <td>0.515</td>
      <td>0.574</td>
      <td>0.196</td>
      <td>0.098</td>
      <td>0.392</td>
      <td>0.325</td>
      <td>0.540</td>
      <td>0.260</td>
      <td>0.271</td>
      <td>0.223</td>
      <td>0.458</td>
      <td>0.665</td>
      <td>0.308</td>
      <td>0.705</td>
      <td>0.675</td>
      <td>0.511</td>
    </tr>
    <tr>
      <th>GloVe dim=25 corpus=twitter-27B</th>
      <td>0.444</td>
      <td>0.481</td>
      <td>0.503</td>
      <td>0.173</td>
      <td>0.073</td>
      <td>0.307</td>
      <td>0.235</td>
      <td>0.458</td>
      <td>0.111</td>
      <td>0.116</td>
      <td>0.209</td>
      <td>0.453</td>
      <td>0.545</td>
      <td>0.267</td>
      <td>0.659</td>
      <td>0.700</td>
      <td>0.489</td>
    </tr>
    <tr>
      <th>GloVe dim=300 corpus=common-crawl-840B</th>
      <td>0.017</td>
      <td>0.129</td>
      <td>-0.105</td>
      <td>0.078</td>
      <td>-0.067</td>
      <td>-0.022</td>
      <td>-0.064</td>
      <td>0.043</td>
      <td>0.001</td>
      <td>0.008</td>
      <td>0.042</td>
      <td>0.192</td>
      <td>0.225</td>
      <td>0.103</td>
      <td>0.409</td>
      <td>0.525</td>
      <td>0.400</td>
    </tr>
    <tr>
      <th>LexVec which="commoncrawl-W+C"</th>
      <td>0.809</td>
      <td>0.712</td>
      <td>0.765</td>
      <td>0.478</td>
      <td>0.419</td>
      <td>0.647</td>
      <td>0.571</td>
      <td>0.756</td>
      <td>0.710</td>
      <td>0.601</td>
      <td>0.187</td>
      <td>0.612</td>
      <td>0.795</td>
      <td>0.438</td>
      <td>0.818</td>
      <td>0.750</td>
      <td>0.667</td>
    </tr>
  </tbody>
</table>
