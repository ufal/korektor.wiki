### Datasets 
***

Dataset name          | Source 
------------          | -------
korektor-czech-130202 | The current Korektor model
syn2005               | Czech National Corpus (CNC) - http://hdl.handle.net/11858/00-097C-0000-0023-119E-8
syn2010               | Czech National Corpus (CNC) - http://hdl.handle.net/11858/00-097C-0000-0023-119F-6

### Evaluation
_____________________________________________________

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
_____________________________________________________

#### Error detection based on varying edit distances

Dataset	|	Max edit distance	|	Precision	|	Recall	|	F1-score
----------	|	----------	|	----------	|	----------	|	----------
kor-cz-130202	|	1-edit	|	94.7	|	90.8	|	92.7
syn2005	|	“	|	95.7	|	90.8	|	93.2
syn2010	|	“	|	94.7	|	89.9	|	92.2
kor-cz-130202	|	2-edit	|	94.1	|	95.4	|	94.8
syn2005	|	“	|	95.0	|	95.9	|	95.4
syn2010	|	“	|	94.1	|	95.0	|	94.5
kor-cz-130202	|	3edit	|	94.1	|	95.4	|	94.8
syn2005	|	“	|	95.0	|	95.9	|	95.4
syn2010	|	“	|	94.1	|	95.0	|	94.5
kor-cz-130202	|	4-edit	|	94.1	|	95.4	|	94.8
syn2005	|	“	|	95.0	|	95.9	|	95.4
syn2010	|	“	|	94.1	|	95.0	|	94.5
kor-cz-130202	|	5-edit	|	94.1	|	95.4	|	94.8
syn2005	|	“	|	95.0	|	95.9	|	95.4
syn2010	|	“	|	94.1	|	95.0	|	94.5


> Note that the results are same for edit distances 2,3,4,5. This maybe due to the edit distance parameter does not really influence the error detection much.



#### Error correction results for varying edit distances


#	|	top-1	|	top-1	|	top-1	|	top-2	|	top-2	|	top-2	|	top-3	|	top-3	|	top-3
------	|	------	|	------	|	------	|	------	|	------	|	------	|	------	|	------	|	------	|	------
dataset	|	precision	|	recall	|	F1-score	|	precision	|	recall	|	F1-score	|	precision	|	recall	|	F1-score
kor-cz-130202-1-ed	|	85.2	|	89.9	|	87.5	|	90.9	|	90.5	|	90.7	|	93.3	|	90.7	|	92.0