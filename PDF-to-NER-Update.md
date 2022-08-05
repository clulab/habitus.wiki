These are the steps needed to update the Named Entity Recognition (NER) based on new data from an updated collection of PDFs or updated procedures for extracting named entities:

1. Collect the [PDFs](https://drive.google.com/drive/folders/1B3XakBVaqtQHXteitINZIYeZ5dWhAPtZ?usp=sharing) and place them in `../corpora/SAED100/pdf`, for example.
1. Convert them to text with [ScienceParseApp](https://github.com/clulab/pdf2txt/blob/main/src/main/scala/org/clulab/pdf2txt/apps/ScienceParseApp.scala) from the [pdf2txt](https://github.com/clulab/pdf2txt) project.  The most recent update was performed using code from commit [70e559](https://github.com/clulab/pdf2txt/tree/70e559eb46e4540ab0e35e740ee50085b7946f44).  Arguments used were `org.clulab.pdf2txt.apps.ScienceParseApp -in ../corpora/SAED100/pdf -out ../corpora/SAED100/txt -case`.  Case is not corrected here.
1. On the text files, run [ConditionalCaseMultipleFileApp](https://github.com/clulab/habitus/blob/main/src/main/scala/org/clulab/habitus/apps/ConditionalCaseMultipleFileApp.scala) from this [habitus](https://github.com/clulab/habitus) project, possibly from commit [5b843b](https://github.com/clulab/habitus/tree/5b843b9bff90316b8d1c7378b75c2c2da5389c26): `org.clulab.habitus.apps.ConditionalCaseMultipleFileApp ../corpora/SAED100/txt`   This converts each text file to two files, one with name ending in `.txt.preserved` and another in `.txt.restored`.  We're interested in the latter.  So far these are all still text files.
1. From this same project, run [LexiconNerMultipleFile](https://github.com/clulab/habitus/blob/main/src/main/scala/org/clulab/habitus/entitynetworks/LexiconNerMultipleFile.scala) `org.clulab.habitus.entitynetworks.LexiconNerMultipleFile ../corpora/SAED100/txt`.  This annotates all the sentences from the case-corrected text files and outputs them in tab-separated files containing the words and entities (in BIO notation).  Sentences are separated by blank lines in files with the extension `.txt.restored.out`.
1. The next steps use code from the [Habitus-SRE](https://github.com/picsolab/Habitus-SRE/) project which can be downloaded with `git clone github.com/picsolab/Habitus-SRE`.  Move or copy the folder `../corpora/SAED100/txt` to `./report_v5` because the programs expect files to be in a subdirectory of the project and some names in scripts are hard-coded.  The project includes some files that will be regenerated with these instructions, so it is best to either move or remove them so that you know they have been reproduced by the end of the procedure.
    * `rm data/*_report_v5.csv`
    * `rm -r metrics_graph_json_report_v5`
    * `rm error_analysis/*.csv`
    * `rm coranking/*.csv`
1. You will probably need to install an executable program called mallet plus a few Python packages with `pip` as well as R libraries with `RStudio` when they are found to be missing.  Note that Python maybe installed as `python3` on your system.
    * mallet
        * [Download](http://mallet.cs.umass.edu/dist/mallet-2.0.8.zip) and unzip.  These instructions assume that the executables are available at `./mallet-2.0.8/bin`.
        * You may need to set the environment variable `MALLET_HOME`.
    * python using `pip install`
        * networkx
        * nltk
        * pyvis
        * spacy
        * gensim (use `pip install gensim==3.8.3`)
        * matplotlib
        <!--* spylon-kernel-->
        <!--* ruamel.yaml-->    
    * from within python
        * `import nltk; nltk.download('popular')`; exit()
    * from command line
        * `python -m spacy download en_core_web_lg`
    * RStudio
1. Run [get_sent_ner.py](https://github.com/picsolab/Habitus-SRE/blob/main/get_sent_ner.py): `python get_sent_ner.py --folder report_v5`.  It converts the individual `.txt.restored.out` files to a single file, `data/sent_ner_report_v5.csv`, with these changes: a header line is added; the tabs are converted to commas appropriate for a csv file; sentences are not separated by blank lines; specific named entity labels PER, ORG, and ACRONYM are replaced with a generic ANIMATE.
1. The next step involves [get_graph.py](https://github.com/picsolab/Habitus-SRE/blob/main/get_graph.py).  Run `python get_graph.py --file data/sent_ner_report_v5.csv`.  This will produce files `data/entityID_text_report_v5.csv` and `data/sentID_text_report_v5.csv` as well as directories `graph_json_report_v5` and `graph_viz_report_v5` containing 12 files each.
1. A model is trained with `python topic_model.py --file data/sentID_text_report_v5.csv --mallet ./mallet-2.0.8/bin/mallet`.  This step may not work under Windows.  The file `data/topic_model_report_v5.csv` is produced as well as the directory `conll_data/report_v5` with 100 files and the image `elbow_chart.png`.
1. Run the Jupyter notebook [coranking/hetero-network-embedding.ipynb](https://github.com/picsolab/Habitus-SRE/blob/main/coranking/hetero-network-embedding.ipynb) from its directory in order to produce the files `coranking/weight-Wvs.csv` and `coranking/Wvs.csv`, which are needed for the next step.  Some of the last cells may fail, but that's OK.  The command is usually `jupyter notebook`.
1. Run the program [get_coranking_graph.py](https://github.com/picsolab/Habitus-SRE/blob/main/get_coranking_graph.py) with the command `python get_coranking_graph.py --file data/topic_model_report_v5.csv` to produce four reports in the directory `graph_json_report_v5` with the `.json` extension and and four more in directory `graph_viz_report_v5` with the `.html` extension: `lda_ordered_top10_all`, `lda_ordered_top1_all`. `lda_top10_all`, and `lda_top1_all`.  **This program is dependent on `data/topic_model_report_v5.csv` but it is unclear how that is produced.**
1. Metrics are calculated with [get_metrics.py](https://github.com/picsolab/Habitus-SRE/blob/main/get_metrics.py).  The command is `python get_metrics.py --folder graph_json_report_v5` and it results in a new directory `metrics_graph_json_report_v5`.  This creates a large number of files (96) in the directory `metrics_graph_json_report_v5`.
1. In `RStudio` open [animate_importance.Rmd](https://github.com/picsolab/Habitus-SRE/blob/main/animate_importance.Rmd) and run all cells.  An error analysis should be produced in files `error_analysis/baseline_non_entities.csv`, `error_analysis/baseline_pred_all.csv`, `error_analysis/coranking_non_entities.csv`, and `error_analysis/coranking_pred_all.csv`.  For us, the first is the pertinent one.
