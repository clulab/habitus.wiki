As described in the [official documentation](https://github.com/Allegra-Cohen/grid/blob/main/README.md), there are two sets of files found in the Grid's `process_files` directory.  One set has to do with the corpus as a whole, containing all the texts, vectors, distances, etc.  The other set relates to each specific grid and includes column names, cell locations, and the like.  This page explains in detail how to create the files and what is in them.  The process actually begins outside of the `process_files` directory with what we'll call "input files" containing the texts that should appear in the Grid, so we'll start there first.

## Input Files

The Grid takes as raw materials a collection of (text or convertible to text) files (documents) within a single directory (folder) which can be processed by the Grid's backend when it is provided with the path to that directory.  This documentation will use an example the directory `Expert Interviews` located somewhere outside the location of existing Grid files.

![image](https://github.com/clulab/habitus/assets/8679738/e4910ddf-ef06-484e-8fec-04ae6ce3a0f9)

In the directory there are three documents, Expert A.txt, Expert B.txt, and Expert C.txt, with contents as follows:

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

Input files are converted into per corpus files by a process that begins with the Grid's Gallery view which displays the collection of known grids and links to "Create new Grid!" and "Upload or update corpus".  The Gallery is the first thing you should see when starting up the Grid.

![image](https://github.com/clulab/habitus/assets/8679738/f99eaa8c-65df-4362-b209-625a6c00befc)

Click on "Upload or update corpus" and enter the path to your collection of input files.  Include a trailing slash on the path.  It may be easiest to use an absolute path, but it is not required.  Click the "Ready!" button.  If the operation is successful, positive messages should appear below the button. 

![image](https://github.com/clulab/habitus/assets/8679738/cfeb5c68-62ad-44a2-b282-cd9cfa860cf9)

The process should result in five files having been added to the `process_files` directory.  Their names are built from `[your_corpus_name]` which in this case is "Expert Interviews".

![image](https://github.com/clulab/habitus/assets/8679738/a63dd148-24a0-405d-a624-54685de67688)

[Expert Interviews.csv](https://github.com/clulab/habitus/files/11500425/Expert.Interviews.csv) contains all the parsed sentences from the input files.
```
,sentence
0,"Sentence 1 from Expert B is about livestock.
"
1,"Sentence 2 from Expert B is about irrigation.
"
2,"Sentence 3 from Expert B is about finance.
"
3,"Sentence 1 from Expert C is about galamsey.
"
4,"Sentence 2 from Expert C is about machinery.
"
5,"Sentence 3 from Expert C is about transportation.
"
6,"Sentence 1 from Expert A is about grain.
"
7,"Sentence 2 from Expert A is about rainfall.
"
8,"Sentence 3 from Expert A is about economy.
"
```

[Expert Interviews_row_labels.csv](https://github.com/clulab/habitus/files/11500453/Expert.Interviews_row_labels.csv) includes the row labels for each sentence.  They are derived from the filenames used for input.  Also included is a stripped version of each sentence which contains only those words which will be used in calculating vectors and distances.
```
,Unnamed: 0,readable,Expert A,Expert B,Expert C,all,stripped
0,0,"Sentence 1 from Expert B is about livestock.
",0,1,0,1,sentence expert b livestock
1,1,"Sentence 2 from Expert B is about irrigation.
",0,1,0,1,sentence expert b irrigation
2,2,"Sentence 3 from Expert B is about finance.
",0,1,0,1,sentence expert b finance
3,3,"Sentence 1 from Expert C is about galamsey.
",0,0,1,1,sentence expert c galamsey
4,4,"Sentence 2 from Expert C is about machinery.
",0,0,1,1,sentence expert c machinery
5,5,"Sentence 3 from Expert C is about transportation.
",0,0,1,1,sentence expert c transportation
6,6,"Sentence 1 from Expert A is about grain.
",1,0,0,1,sentence expert grain
7,7,"Sentence 2 from Expert A is about rainfall.
",1,0,0,1,sentence expert rainfall
8,8,"Sentence 3 from Expert A is about economy.
",1,0,0,1,sentence expert economy
```

[cleaned_Expert Interviews.csv](https://github.com/clulab/habitus/files/11500510/cleaned_Expert.Interviews.csv) contains similar information.
```
,stripped,readable
0,sentence expert b livestock,Sentence 1 from Expert B is about livestock.
1,sentence expert b irrigation,Sentence 2 from Expert B is about irrigation.
2,sentence expert b finance,Sentence 3 from Expert B is about finance.
3,sentence expert c galamsey,Sentence 1 from Expert C is about galamsey.
4,sentence expert c machinery,Sentence 2 from Expert C is about machinery.
5,sentence expert c transportation,Sentence 3 from Expert C is about transportation.
6,sentence expert grain,Sentence 1 from Expert A is about grain.
7,sentence expert rainfall,Sentence 2 from Expert A is about rainfall.
8,sentence expert economy,Sentence 3 from Expert A is about economy.
```

[cleaned_Expert Interviews_doc_distances_lem.npy](https://github.com/clulab/habitus/files/11500534/cleaned_Expert.Interviews_doc_distances_lem.npy.txt) is a binary, numpy file containing distances used for clustering.

Finally, [cleaned_Expert Interviews_doc_vecs_lem.json](https://github.com/clulab/habitus/files/11500556/cleaned_Expert.Interviews_doc_vecs_lem.json.txt) contains all the vectors in json format.  Although the file contains text, even for this small corpus it is too long to reproduce here.



## Per Grid Files