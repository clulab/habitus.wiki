Datasets are slowly being made available via an [Elasticsearch](https://elasticsearch.habitus.clulab.org) instance.  People needing access can be provided with credentials and API tokens.  The name of the main index has been incremented from habitus to habitus5 as datasets have been added, in case people need to have repeatable results.  The alias, habitus, has recently been added to point to the most recent and/or correct version of the data.

* ~habitus = an initial version containing only uganda-mining.tsv~
* habitus2 = uganda-mining.tsv only
* habitus3 = habitus2 + uganda-pdfs-karamoja.tsv + uganda-pdfs.tsv + uganda.tsv
* ~habitus4 = habitus3 + dataset44k.tsv, which was found to have errors~
* habitus5 = habitus3 + dataset44k.tsv, corrected
* habitus = now an alias for habitus5

So far the schema/mapping has not changed, so each index is defined like this:

```json
{
  "properties": {
    "dataset": {
      "type": "keyword"
    },
    "region": {
      "type": "keyword"
    },
    "url": {
      "type": "wildcard"
    },
    "title": {
      "type": "text"
    },
    "terms": {
      "type": "keyword"
    },
    "dateline": {
      "type": "wildcard"
    },
    "date": {
      "type": "date"
    },
    "byline": {
      "type": "wildcard"
    },
    "sentenceIndex": {
      "type": "integer"
    },
    "sentence": {
      "type": "text"
    },
    "chatVector": {
      "type": "dense_vector",
      "dims": 384,
      "similarity": "dot_product"
    },
    "causalRelations": {
      "type": "nested",
      "properties": {
        "index": {
          "type": "integer"
        },
        "negationCount": {
          "type": "integer"
        },
        "cause": {
          "type": "nested",
          "properties": {
            "text": {
              "type": "text"
            },
            "incCount": {
              "type": "integer"
            },
            "decCount": {
              "type": "integer"
            },
            "posCount": {
              "type": "integer"
            },
            "negCount": {
              "type": "integer"
            }
          }
        },
        "effect": {
          "type": "nested",
          "properties": {
            "text": {
              "type": "text"
            },
            "incCount": {
              "type": "integer"
            },
            "decCount": {
              "type": "integer"
            },
            "posCount": {
              "type": "integer"
            },
            "negCount": {
              "type": "integer"
            }
          }
        }
      }
    },
    "isBelief": {
      "type": "boolean"
    },
    "sentiment": {
      "type": "float"
    },
    "sentenceLocations": {
      "type": "nested",
      "properties": {
        "name": {
          "type": "wildcard"
        },
        "location": {
          "type": "geo_point"
        }
      }
    },
    "contextBefore": {
      "type": "text",
      "index": false
    },
    "contextAfter": {
      "type": "text",
      "index": false
    },
    "contextLocations": {
      "type": "nested",
      "properties": {
        "name": {
          "type": "wildcard"
        },
        "location": {
          "type": "geo_point"
        }
      }
    },
    "prevLocations": {
      "type": "nested",
      "properties": {
        "name": {
          "type": "wildcard"
        },
        "location": {
          "type": "geo_point"
        }
      }
    },
    "prevDistance": {
      "type": "integer"
    },
    "nextLocations": {
      "type": "nested",
      "properties": {
        "name": {
          "type": "wildcard"
        },
        "location": {
          "type": "geo_point"
        }
      }
    },
    "nextDistance": {
      "type": "integer"
    }
  }
}
```