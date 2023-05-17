## Introduction

As described in the [official documentation](https://github.com/Allegra-Cohen/grid/blob/main/README.md), there are two sets of files found in the Grid's `process_files` directory.  One set has to do with the corpus as a whole, containing all the texts, vectors, distances, etc.  The other set relates to each specific grid and includes column names, cell locations, and the like.  This page explains in detail how to create the files and what is in them.  The process actually begins outside of the `process_files` directory with what we'll call "input files" containing the texts that should appear in the Grid, so we'll start there first.

## Input Files

The Grid takes as raw materials a collection of (text or convertible to text) files (documents) within a single directory (folder) which can be processed by the Grid's backend when it is provided with the path to that directory.  This documentation will use as an example the directory `corpora/Expert Interviews` located somewhere outside the location of existing Grid files.  In this example there are three documents, Expert A.txt, Expert B.txt, and Expert C.txt, with contents as follows:

[Expert A.txt](https://github.com/clulab/habitus/files/11500081/Expert.A.txt)

```
Sentence 1 from Expert A is about grain. Sentence 2 from Expert A is about rainfall. Sentence 3 from Expert A is about economy.
```

[Expert B.txt](https://github.com/clulab/habitus/files/11500091/Expert.B.txt)

```
Sentence 1 from Expert B is about livestock. Sentence 2 from Expert B is about irrigation. Sentence 3 from Expert B is about finance.
```

[Expert C.txt](https://github.com/clulab/habitus/files/11500097/Expert.C.txt)

```
Sentence 1 from Expert C is about galamsey. Sentence 2 from Expert C is about machinery. Sentence 3 from Expert C is about transportation.
```

## Per Corpus Files

The process begins with the Grid's Gallery view which displays the collection of known grids and 



## Per Grid Files