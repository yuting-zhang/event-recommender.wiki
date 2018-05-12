## Overview
We used metapy to preprocess the data. This choice is because metapy is very easy to used with python 3.
## Dictionary
The dictionary is formed by adding words from the training events (both LAS and CS events) to the default dictionary found in Mac OS. We then remove all the stopwords by using metapy with Lemur word list. We also ignored the case of words (treat lowercase and uppercase equally). The final step is to stem all the words in the dictionary. The result can be found in `stemmed_dictionary.txt` with all words sorted alphabetically.
## Usage
The preprocessed dictionary is used as vocabulary for all algorithm used in our program. The words not contained in the dictionary will be marked as Unknown.