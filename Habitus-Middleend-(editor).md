## Introduction

This package includes the tools a preparer of data needs to convert documents to database records stored in Elasticsearch in the format expected by the frontend so that an investigator can work with it.  It is implemented as a multi-threaded pipeline, passing data through stages that include NLP operations, causal analysis, belief extraction, sentiment analysis, location extraction, and vectorization.  The process is initiated from the command line inside a running docker container.  Docker is used to ease installation, which would otherwise include Scala, Java, and Python language tools and multiple language models.

## Installation

Given that Docker is pre-installed, a `docker-compose.yml` file with the contents below should be enough to get the software installed.  Rather than using the `up` command with `docker compose`, it works better to type `docker compose run middleend` to get a command line from which to work.

```
services:
  middleend:
    image: clulab/habitus_middleend:latest
    container_name: habitus_middleend_container
    volumes:
      - ./locations:/home/habitus/locations
      - ./corpora:/home/habitus/corpora
      - ./credentials:/home/habitus/credentials
    network_mode: host
    tty: true
    stdin_open: true
    entrypoint: /bin/bash
    environment:
      - _JAVA_OPTIONS=-Xmx10g -Djdk.module.illegalAccess=deny
      - HABITUS_CREDENTIALS=./credentials
      - ELASTICSEARCH_PROTOCOL=http
      - ELASTICSEARCH_HOST=localhost
      - ELASTICSEARCH_PORT=9200

volumes:
  locations:
  corpora:
  credentials:
```

## Configuration

Several volumes are defined in the file and you will have to configure the credentials at the very least:

* locations - This directory is intended for storage of files containing names and coordinates of locations in a region of interest.  Examples include [GH.tsv](https://github.com/clulab/habitus/blob/main/belief_pipeline/GH.tsv), [SN.tsv](https://github.com/clulab/habitus/blob/main/belief_pipeline/SN.tsv), and [UG.tsv](https://github.com/clulab/habitus/blob/main/belief_pipeline/UG.tsv).  The files come from from [geonames.org](https://download.geonames.org/export/dump/).
* corpora - Here is where the documents that need to be processed can be accessed from both within and without the running container.  On the host computer, copy or move your files to this directory so that they can be accessed from the running container.
* credentials - You will be writing records to the database, so credentials are required.  The `apikey` of an Elasticsearch user with the role `habitus_editor` should be placed in the file `elasticsearch-editor-credentials.properties`.  That user might be the `habitus_editor_user` as arranged when Elasticsearch was installed and [configured](https://github.com/clulab/habitus/wiki/Habitus-Backend-%E2%80%90-Elasticsearch#configuration).  You want the encoded version so that the contents of the file looks similar to `apikey = UGlXWlRaUUJ6aWxNWmJsdGRNRnE6bkQ5emFOOEZUT2l6eGI3WWZIakZqZw==`.

It is possible to change these directories, but it involves coordination with the environment variables and command line arguments used in operation.

## Operation

After Docker has started the container, you will be at the command line as user `habitus` in that user's home directory.  Both Java and Python should be in the path and directly usable.  It is intended that you use `habitus-pipeline.jar` to process a corpus of documents.  Type `java -jar habitus-pipeline.jar --help` for usage details:
```
habitus@docker-desktop:~$ java -jar habitus-pipeline.jar --help
Picked up _JAVA_OPTIONS: -Xmx10g -Djdk.module.illegalAccess=deny
PipelineApp 0.1
Usage: org.clulab.heuristics.middleend.pipeline.apps.PipelineApp [options]

  -h, --help               prints this usage text
  -c, --corpus <value>     directory containing corpus of documents, defaulting to "."
  -e, --extension <value>  extension of the files to process, defaulting to ".json"
  -r, --recursive <value>  recursively look into subdirectories, defaulting to "true"
  -n, --number <value>     number of threads, defaulting to 5
  -l, --locations <value>  optional file containing location information, defaulting to none
  -d, --dataset <value>    name of the dataset, defaulting to none
  -g, --region <value>     name of the region, defaulting to none
  -t, --terms <value>      comma-separated list of terms, defaulting to none
```

A typical command line might be `java -jar habitus-pipeline.jar -c ./corpora/interviews -e .docx -r true -d test -n 2 -l ./locations/GH.tsv`.  Currently documents in PDF (.pdf), Word (.doc, .docx), and JSON (.json) format are accepted.  JSON format is expected to look like this:
```json
{
  "url" : "Where the document was found, required",
  "title" : "Title of document, optional",
  "dateline" : "Date and possibly time as recorded in the document in any string format, optional",
  "date" : "Date and possibly time in ISO 8601 format, optional",
  "byline" : "Name of author, optional",
  "text" : "Test of the document, required"
}
```
Enter `exit` to leave the container.