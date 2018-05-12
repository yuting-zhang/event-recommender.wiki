## Overview
For each event, our recommending system uses BM25 for comparing the similarity between user's profile vector and the event to determine whether to recommend it. We also use Rocchio algorithm for updating user's profile vector.
## User's profile vector
For each user, we maintain a vector of weight corresponding to each word in the vocabulary. This vector can be considered as the score the user has for each word and serves similarly to word count in a document.
## BM25
Since the user profile vector is considered as a vector of word count, we apply BM25 to get the similarity between user profile vector and events. This score serves as a measure for us to determine whether the user would like the event.
## Rocchio
For each set of responses from the user, we use Rocchio algorithm to update the user profile vector. The specific values for $\alpha$, $\beta$, $\gamma$ and the implementation can be found in `recommender.py`.
