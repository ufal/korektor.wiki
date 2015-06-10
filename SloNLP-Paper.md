##Paper for the SloNLP workshop at ITAT 2015
https://ufal.mff.cuni.cz/events/slonlp-2015

### !!! Full paper deadline !!!
**15.6.2015 -** (at the latest, around noon, on 16.6.2015, from Prague)
http://www.timeanddate.com/time/zones/aoe 

### Agenda 
* Introduction
    * Problems in error correction
* Error distribution for native Vs non-native Czech
    * from Richter thesis (existing table)
    * CzesL error distributions (wa level and wb level)
* State-of-the-art in automatic error correction
    * Korektor 
    * Previous work on correction systems for non-native texts
* Current improvments for native Czech spelling correction
    * Improvements at the LM level 
* Work in progress for improving spelling correction of non-native Czech
    * desc CzeSL and details on errors 
    * experiments at error models : Richter Vs CzeSL
        * at a-level and b-level
        * the results are shown for the errors the Korektor spell checker can correct !!!
* Discussion
    * What can be corrected
    * What actually we corrected
    * Limitations of what can be corrected Vs Errors in the native and non-native data
    * limitation due to heterogeneous character of CzeSL
* Conclusions
    * State-of-the-art for native Czech is when using the Czesl error model 
       * explanation: small and not very variable error data for native Czech
       * Combined error model has to be tried
       * Future work: Improvements to error correction types based on the data.
            * Also needed for new languages
    * More CzeSL SGT data possible to get corrected in future

### Title

**Improvements to Korektor: A case study with native and non-native Czech**
     
### Abstract

We present recent developments of Korektor, a statistical spell checking system. In addition to a lexicon, Korektor uses language models to find real-word errors, detectable only in context. The models and error probabilities, learned from error corpora, are also used to suggest the most likely corrections.
Korektor was originally trained on a small error corpus compiled by its author and used language models extracted from an in-house corpus WebColl. We show two recent improvements:
  1. We built new language models from freely available (shuffled) versions of the Czech National Corpus and show that these perform consistently better on texts produced by native speakers and non-native learners of Czech.
  2. We trained a new error model on a manually annotated learner corpus and show that it performs better than the standard error model not only for the learners' texts, but also for our standard evaluation data of native Czech.

We discuss the reason for this not-quite-intuitive improvement. Based on these findings and on an analysis of errors in both native and learners' Czech we propose directions for further improvements of Korektor and show how it can be applied to other languages.

`(This is 189 words. Saša)`

---

Language model and error model are the two components that invariably influence the outcome of spell checking in noisy-channel based approach. Of these two components, the error model needs to be learned from examples of spelling errors and their correct equivalents. More often, the error model is trained from the error data obtained from native speakers, but obtaining this data is a challenging task. In this paper, we propose to apply error model obtained from other sources such as learner corpus by non-native speakers on both general as well as learner texts.  We apply these models to Czech, and show that, for native texts, the error models from non-native learner corpus is indeed useful and improves on the state-of-the-art results. In the case of non-native learner texts, the results are preliminary, however, we provide error analysis that can be used in order to improve the accuracy in future error correction systems.....