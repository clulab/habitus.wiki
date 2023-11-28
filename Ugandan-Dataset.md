## Introduction

A [Ugandan dataset](https://arizona.box.com/s/0cebpgo4y2zs8xmi7kz2nargcoodqr68) has been prepared.  It is comparable to the [larger Ghanaian dataset](https://github.com/clulab/habitus/wiki/Larger-Ghanaian-Dataset) which was itself based on the [large Ghanaian dataset](https://github.com/clulab/habitus/wiki/Large-Ghanaian-Dataset).  The Ugandan version has the four extra columns from the larger dataset that describe lexically nearest locations.  The dataset and eventually other files are stored in a [folder](https://arizona.box.com/s/wmc8pd0p1811zy7vd1vxmoiljj2rqmay) at Box.com.

## Pipeline

No change from the larger dataset.

## Sources

| Category | Source |
| --- | --- |
| Press | [The Independent](https://www.independent.co.ug/) |
| Press | [The Observer](http://www.observer.ug/) |
| Press | [UG Standard](https://www.ugstandard.com/) |
| Radio | [Capital Radio](https://capitalradio.co.ug/) |
| Radio | [Delta Radio](https://delta.ssoccom.ug/) |
| Radio | [KFM](http://www.kfm.co.ug/) |
| Television | [NBS Television](http://nbs.ug/)* |
| Website | [The Ankole Times](https://ankoletimes.co.ug/) |

*Documents from NBS Television included 10 in Lugandan regarding Karamoja and 15 matching the "uganda china" search terms.  They were converted to English with Google Translate before NLP (natural language processing) stages of the pipeline.

## Search Terms

* karamoja
* transhumance
* uganda china
* uganda farming
* uganda mining

## Counts

Documents were downloaded, scraped, and then read for causal and belief sentences.  9563 documents made it through the entire pipeline.  They vary widely in length, so the counts below are all for sentences rather than documents.

The processed sentences are distributed across search terms as such:

| Search Term | Sentence Count |
| --- | --: |
| karamoja | 1844 |

The processed files are distributed across sources like this:

| Source | Count |
| --- | --: |
| The Independent | 1320 |
| The Observer | 524 |

Finally, sentences are spread out across article publication date like this:

| Year | Sentence Count |
| --: | --: |
| 2008 | 1066 |
| 2009 | 6123 |
| 2010 | 5678 |
| 2011 | 3671 |
| 2012 | 6568 |
| 2013 | 8061 |
| 2014 | 7180 |
| 2015 | 6358 |
| 2016 | 11074 |
| 2017 | 35321 |
| 2018 | 21369 |
| 2019 | 27429 |
| 2020 | 37522 |
| 2021 | 37718 |
| 2022 | 43110 |
| 2023 | 46791 |
| total | 305039|


## Columns

No change from the larger dataset.

## Materials

* [belief model](https://huggingface.co/maxaalexeeva/belief-classifier_mturk_unmarked-trigger_bert-base-cased_2023-4-26-0-34) - Same
* [locations file](https://github.com/clulab/habitus/blob/kwalcock/uganda/belief_pipeline/UG.tsv)
