### Datasets

Dataset name          | Source 
------------          | -------
korektor-czech-130202 | The current Korektor model
syn2005               | Czech National Corpus (CNC) - http://hdl.handle.net/11858/00-097C-0000-0023-119E-8
syn2010               | Czech National Corpus (CNC) - http://hdl.handle.net/11858/00-097C-0000-0023-119F-6

### Evaluation

precision = TP / (TP + FP)

recall = TP / (TP + FN)

F1-score = 2 * (precision * recall) / (precision + recall)

#### Error detection

Measure     | Description 
-------     | -----------
TP          | Number of words with spelling errors that the spell checker detected correctly
FP          | Number of words identified as spelling errors that are not actually spelling errors
TN          | Number of correct words that the spell checker did not flag as having spelling errors
FN          | Number of words with spelling errors that the spell checker did not flag as having spelling errors


#### Error correction

Measure     | Description 
-------     | -----------
TP          | Number of words with spelling errors for which the spell checker gave the correct suggestion
FP          | Number of words (with/without spelling errors) for which the spell checker made suggestions, and for  those, either the suggestion is not needed (in the case of non-existing errors) or the suggestion is incorrect if indeed there was an error in the original word.
TN          | Number of correct words that the spell checker did not flag as having spelling errors and no suggestions were made.
FN          | Number of words with spelling errors that the spell checker did not flag as having spelling errors or did not provide any suggestions



### Results

[[images/figure_1.png]]


