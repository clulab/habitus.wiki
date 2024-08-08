## Introduction

On the wiki pages documenting datasets ([Large Ghanaian Dataset](./Large-Ghanaian-Dataset#pipeline), [Larger Ghanaian Dataset](./Larger-Ghanaian-Dataset#pipeline), [Ugandan Dataset](./Ugandan-Dataset#pipeline)), a pipeline for turning a website or local document collection into a dataset is vaguely described.  Here that vagueness is supplemented with links to actual code for a more concrete explanation, perhaps enough so that others can run the pipeline.

Disclaimer: there are plenty of other programs that can be used to download and/or scrape websites and pages, which is how the pipeline starts.  The process described here is probably not the best way to go about collecting the initial texts.  Please explore your options first.

## Pipeline

One way organize the pipeline is to divide it into three parts.  It begins with tracking down texts, usually on the internet, downloading them, and extricating them from other information that accompanies them (e.g., HTML tags, advertising, PDF formatting), which will be called scraping.  After that, there is processing, particularly natural language processing (NLP).  The resulting "datasets" in the form of TSV (tab-separated values) files were at one time the final format, but recently we have been adding (uploading) them to an [Elasticsearch](https://www.elastic.co/elasticsearch) database running on a server so that they can be combined and queried from afar.

### Download

The download process has several variations and the most complicated, one based on site-specific searches, is described first, because the others are based on it.  There are three stages and each stage has both a download part and a scrape part.  The stages are

1. submitting the initial search query and downloading and scraping the preliminary result
2. generating queries to provoke return of multiple pages of search results and collecting article links
3. downloading the articles from their links and extracting text along with metadata

More concretely, these are the programs that are called for this variation of this portion of the pipeline.

1. Search
    1. [SearchDownloaderApp](https://github.com/clulab/habitus/blob/main/scraper/src/main/scala/org/clulab/habitus/scraper/apps/SearchDownloaderApp.scala) - This program processes the file `searchcorpus.txt` (or equivalent) and downloads the response to searches specified there to a `searches` directory, which is usually located strategically so that the region and search term are encoded in the path.  From the URLs in `searchcorpus.txt` (and similarly for `indexcorpus.txt` and `articlecorpus.txt`) and definitions of [domains](https://github.com/clulab/habitus/tree/main/scraper/src/main/scala/org/clulab/habitus/scraper/domains) in the code, [downloaders](https://github.com/clulab/habitus/tree/main/scraper/src/main/scala/org/clulab/habitus/scraper/downloaders) can be created.  They are responsible for the specifics of downloading from their sites.  The specification of the search in `searchcorpus.txt` can be as simple as `https://www.adomonline.com/?s=galamsey` with a `galamsey` hint, but more complicated scenarios are possible.
    2. [SearchScraperApp](https://github.com/clulab/habitus/blob/main/scraper/src/main/scala/org/clulab/habitus/scraper/apps/SearchScraperApp.scala) - After the initial response to the search query has been retrieved, it must be extracted from the web page, which is what this program does.  It uses the original `searchcorpus.txt` along with downloads in the `searches` directory to generate a list of "index" pages in `indexcorpus.txt` for the next stage.  In scraping, it is primarily trying to find out how many pages of results there are and then using knowledge about the site to generate the URLs to those result pages and record them.  Pages in all stages (search, index, and article) are processed using [scrapers](https://github.com/clulab/habitus/tree/main/scraper/src/main/scala/org/clulab/habitus/scraper/scrapers) based on [scala-scraper](https://github.com/ruippeixotog/scala-scraper) which uses the [jsoup](https://jsoup.org/) HTML parser.
2. Index
    1. [IndexDownloaderApp](https://github.com/clulab/habitus/blob/main/scraper/src/main/scala/org/clulab/habitus/scraper/apps/IndexDownloaderApp.scala) - Next, pages (indexes) of search results need to be downloaded.  This program takes the list of pages from `indexcorpus.txt` and writes them to an `indexes` directory, which is usually a sibling of the `searches` directory.  Lines of the index corpus are very straightforward and might be from `https://www.adomonline.com/page/1/?s=galamsey` to `https://www.adomonline.com/page/44/?s=galamsey`.
    2. [IndexScraperApp](https://github.com/clulab/habitus/blob/main/scraper/src/main/scala/org/clulab/habitus/scraper/apps/IndexScraperApp.scala) - Web pages in `indexes` need to be processed in order to find links to the individual articles.  The program takes information from file `indexcorpus.txt` and directory `indexes` and produces `articlecorpus.txt` with links to articles.  There are typically 10 to 20 articles listed in each index.
3. Article
    1. [ArticleDownloaderApp](https://github.com/clulab/habitus/blob/main/scraper/src/main/scala/org/clulab/habitus/scraper/apps/ArticleDownloaderApp.scala) - For the last download, the program gets the list of articles from `articlecorpus.txt` and writes downloaded articles to an `articles` directory, usually a sibling of the other two download directories.  Lines in the corpus file are usually very similar to what someone would type into the address bar of a browser, like `https://www.adomonline.com/galamsey-cocobod-loses-¢4-8-billion-in-western-region/`.
    2. [ArticleScraperApp](https://github.com/clulab/habitus/blob/main/scraper/src/main/scala/org/clulab/habitus/scraper/apps/ArticleScraperApp.scala) - The final scraper is the most complex and is responsible for extracting text as well as metadata from article pages.  It can usually only be programmed after observing around 10 articles and figuring out how an article's text is recorded.  Afterwards, the processing of around 100 articles is usually observed carefully for signs of deviation from the expected format.  The article scrapers also extract metadata like the title, byline, and dateline of the article.  Text is almost always embedded in the HTML and not necessarily easy to distinguish from advertisements, links and summaries of related articles, boilerplate page elements, etc.  Metadata is often contained in scripts of type `application/ld+json` which necessitates an additional `json` parser.  The primary output of this stage is a `.json` file for each article describing the text and metadata.  It is often written right beside the HTML file for the article.

### Processing

* one
* two
* three
* four

### Upload

