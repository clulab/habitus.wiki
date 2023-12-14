## Introduction

A [Ugandan dataset](https://arizona.box.com/s/hwcr0y5j9aagn6rk766up2ckeb9dweda) (uganda.tsv) has been prepared which builds upon the [sneak peek](https://arizona.box.com/s/0cebpgo4y2zs8xmi7kz2nargcoodqr68) (uganda-sneakpeek.tsv) version previously distributed.  It is comparable to the [larger Ghanaian dataset](https://github.com/clulab/habitus/wiki/Larger-Ghanaian-Dataset) which was itself based on the [large Ghanaian dataset](https://github.com/clulab/habitus/wiki/Large-Ghanaian-Dataset).  Reference will be made to documentation for those other datasets to avoid repetition.  The Ugandan version has the four extra columns from the larger dataset that describe lexically nearest locations.  The dataset and eventually other files are stored in a [folder](https://arizona.box.com/s/wmc8pd0p1811zy7vd1vxmoiljj2rqmay) at Box.com.

Recently, several more datasets have been produced which do not yet have their own documentation pages.  Here is the briefest of summaries of their contents:

* [uganda-mining.tsv](https://arizona.box.com/s/0f353l7wyi9bv265ud3vf3utwmsk15ji) - Articles in this dataset come from the sites [mining.com](https://www.mining.com/) and [miningreview.com](https://www.miningreview.com/).
* [uganda-pdfs.tsv](https://arizona.box.com/s/7739gi2briug5fawqjhmornnlrtomu0j) - This dataset was extracted from PDFs found via the [Google custom search API](https://developers.google.com/custom-search/).  Around 500 documents are included, but some don't have anything to do with Uganda.
* [uganda-pdfs-karamoja.tsv](https://arizona.box.com/s/l56jz1u38yuepptcxwf0vdddtwd2dgdt) - A curated collection of seven PDF documents related to Karamoja went into this dataset.


## Pipeline

One extra stage was added to be pipeline of the larger Ghanaian dataset.  Documents from NBS Television included 10 in Lugandan regarding Karamoja and 15 matching the "uganda china" search terms.  They were converted to English with [Google Translate](https://translate.google.com/) before NLP (natural language processing) stages of the pipeline.  A scraper for PDF documents from the wider internet has been implemented and executed, but the PDF documents are not yet included in the dataset.

## Sources

| Category | Source |
| --- | --- |
| Press | [The Independent](https://www.independent.co.ug/) |
| Press | [The Observer](http://www.observer.ug/) |
| Press | [UG Standard](https://www.ugstandard.com/) |
| Radio | [Capital Radio](https://capitalradio.co.ug/) |
| Radio | [Delta Radio](https://delta.ssoccom.ug/) |
| Radio | [KFM](http://www.kfm.co.ug/) |
| Television | [NBS Television](http://nbs.ug/) |
| Website | [The Ankole Times](https://ankoletimes.co.ug/) |

## Search Terms

* karamoja
* transhumance
* uganda china
* uganda farming
* uganda mining

## Counts

Documents were downloaded, scraped, and then read for causal and belief sentences.  9563 documents made it through the entire pipeline, but documents could be duplicated across search terms.  8819 remain after deduplication.  They vary widely in length, so the counts below are all for sentences rather than documents.

The processed sentences are distributed across sources like this:

| Source | Sentence Count |
| --- | --: |
| The Independent | 170423 |
| The Observer | 109346 |
| UG Standard | 17659 |
| The Ankole Times | 5736 |
| KFM | 4794 |
| Capital Radio | 2046 |
| NBS Television | 644 |
| Delta Radio | 170 |
| total | 310818

Sentences are spread out across article publication date like this:

| Year | Sentence Count |
| --: | --: |
| 2008 | 1083 |
| 2009 | 6218 |
| 2010 | 5757 |
| 2011 | 3728 |
| 2012 | 6649 |
| 2013 | 8224 |
| 2014 | 7287 |
| 2015 | 6448 |
| 2016 | 11223 |
| 2017 | 35741 |
| 2018 | 21651 |
| 2019 | 27887 |
| 2020 | 38237 |
| 2021 | 38483 |
| 2022 | 44140 |
| 2023 | 48062 |
| total | 310818 |

Finally, the processed sentences are distributed across search terms as below.  Sentences can match multiple search terms, so the total is higher than the actual number of sentences.

| Search Term | Sentence Count |
| --- | --: |
| uganda china | 118793 |
| uganda mining | 85684 |
| karamoja | 72805 |
| uganda farming | 72522 |
| transhumance | 123 |
| total | 349927 |

## Columns

There was no change from the larger Ghanaian dataset.

## Materials

* [belief model](https://huggingface.co/maxaalexeeva/belief-classifier_mturk_unmarked-trigger_bert-base-cased_2023-4-26-0-34) - Same as other datasets
* [locations file](https://github.com/clulab/habitus/blob/kwalcock/uganda/belief_pipeline/UG.tsv) - Specifically for Uganda
