### !!! Abstract Deadline !!!
http://www.timeanddate.com/time/zones/aoe 
(at the latest, around noon on Tuesday from Prague)


### Agenda 
* Problems in error correction
    * Error distribution for native Vs non-native Czech
* State-of-the-art in automatic error correction
    * Korektor 
    * Previous work on correction systems for non-native texts
* Current improvments for native Czech spelling correction
    * Improvements at the LM level 
* Work in progress for improving spelling correction of non-native Czech
    * desc CzeSL
    * experiments at error models : Richter Vs CzeSL
        * at a-level and b-level
* State-of-the-art for native Czech 
    * Czesl error model 
    * explanation: small and not very variable error data for native Czech

     
### Abstract

In this paper we will present recent developments of Korektor: a statictical spellchecking system. Korektor uses language models in addition to a dictionary to find errors that are also in dictionary and it uses error probabilities (learned from error corpora) together with the language models to offer the most probable corrections.

Originally Korektor was trained on a small error corpus created by its author and used language models extracted from an in-house corpus WebColl. We will show 2 recent improvements:
  1. We created new language models from freely available (shuffled) versions of Czech National Corpus and we will show that these perform consistently better on both native and non-native Czech errors.
  2. We trained new error model specific for non-native Czech (learner corpus) and we show that it performs better than the standard error model not only for the learners' texts, but also for our standard evaluation data of native Czech.

We will discuss the reason for this not-quite-intuitive improvement and based on this and on analysis of errors in both native and learners' Czech we will propose future directions of Korektor improvements and show how it can be applied to other languages.

`(This is 193 words. Pavel)`

---

Language model and error model are the two components that invariably influence the outcome of spell checking in noisy-channel based approach. Of these two components, the error model needs to be learned from examples of spelling errors and their correct equivalents. More often, the error model is trained from the error data obtained from native speakers, but obtaining this data is a challenging task. In this paper, we propose to apply error model obtained from other sources such as learner corpus by non-native speakers on both general as well as learner texts.  We apply these models to Czech, and show that, for native texts, the error models from non-native learner corpus is indeed useful and improves on the state-of-the-art results. In the case of non-native learner texts, the results are preliminary, however, we provide error analysis that can be used in order to improve the accuracy in future error correction systems.....
