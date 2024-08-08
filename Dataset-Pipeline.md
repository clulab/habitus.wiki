## Introduction

On the wiki pages documenting datasets ([Large Ghanaian Dataset](./Large-Ghanaian-Dataset#pipeline), [Larger Ghanaian Dataset](./Larger-Ghanaian-Dataset#pipeline), [Ugandan Dataset](./Ugandan-Dataset#pipeline)), a pipeline for turning a website or local document collection into a dataset is vaguely described.  Here that vagueness is supplemented with links to actual code for a more concrete explanation, perhaps enough so that others can run the pipeline.

Disclaimer: there are plenty of other programs that can be used to download and/or scrape websites and pages, which is how the pipeline starts.  The process described here is probably not the best way to go about collecting the initial texts.  Please explore your options first.

## Pipeline

One way organize the pipeline is to divide it into three parts.  It begins with tracking down texts, usually on the internet, downloading them, and extricating them from other information that accompanies them (e.g., HTML tags, advertising, PDF formatting), which will be called scraping.  After that, there is processing, particularly natural language processing (NLP).  The resulting "datasets" in the form of TSV (tab-separated values) files were at one time the final format, but recently we have been adding (uploading) them to an [Elasticsearch](https://www.elastic.co/elasticsearch) database running on a server so that then can be combined and queried from afar.

### Download

The download process has several variations and the most complicated, one based on site-specific searches, is described first, because the others are based on it.  There are three stages and each stage has both a download part and a scrape part.  The stages are

1. submitting the initial search query and downloading and scraping the preliminary result
2. generating queries to provoke return of multiple pages of search results and collecting article links
3. downloading the articles from their links and extracting text along with metadata




### Processing

* one
* two
* three
* four

### Upload

