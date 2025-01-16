## Introduction

In addition to the software contained in this repo, there is another repo, [heuristics](https://github.com/clulab/heuristics), containing a lot more.  It is intended to implement a product based on the ideas that are explored in this habitus repo.  Because the heuristics repo is presently private, some documentation lives here where it can reach a wider audience.  Habitus software primarily addresses the acquisition of documents and their preparation for further investigation.  It includes code to aid in the process of acquisition and preparation, but does not include "finished" programs or anything approaching a product.  Heuristics software continues the development of document preparation past a program level to a product level and additionally implements a tool for investigation, a GUI frontend, that is similarly advanced.  This overview describes the document preparation (middleend) and investigation (frontend) components.

## Components

The software for heuristics can be organized into four different deployable artifacts.  Three are included in the repo and a fourth, [Elasticsearch](https://www.elastic.co/), is provided by a third party.  Here are some of the details:

| Name | Interface | Packaging | Database Role | Process Role |
|---- | ---- | ---- | ---- | ---- |
| Elasticsearch | REST | Docker image | editor & viewer | preparer & investigator |
| Backend-NLP | REST | Docker image | viewer| investigator |
| Middleend | CLI | Docker image | editor | preparer |
| Frontend | GUI | jar/zip file | viewer | investigator |

## Roles


